# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

**Họ tên:** Đỗ Quốc Khánh · **MSSV / mã học viên:** `2A202603823`.

**Máy đo:** 11th Gen Intel(R) Core(TM) i7-11600H @ 2.90GHz, 12 lõi CPU, Windows, dùng `compose.yaml`. Môi trường gồm PostgreSQL 18, pgvector 0.8.2, VectorChord 1.1.1 và Qdrant 1.20.3.

Tôi dùng PaySim để đo exact search và khả năng bắt gian lận, Cohere 768 chiều để so sánh index và chạy tải, bộ sinh chi nhánh để kiểm tra lọc dữ liệu và RLS. Số liệu của từng phần được lấy từ các tệp trong `results/`.

## Phần A: ngân sách SLO

**A1. Phân bổ ngân sách độ trễ.** Với tổng thời gian phê duyệt 100 ms, tôi phân bổ cho các bước như sau:

| Bước | Ngân sách (ms) | Lý do |
|---|---:|---|
| Mạng và gateway | 20 | Nhận yêu cầu, định tuyến, trả kết quả |
| Xác thực, rule và lấy feature | 20 | Hoàn thành đầu vào trước khi tìm hàng xóm |
| Tra vector | 25 | Giữ giới hạn p99 của thành phần theo đề |
| Chấm điểm, ra quyết định | 15 | Tính điểm từ hàng xóm và áp ngưỡng |
| Ghi audit | 10 | Ghi nhận quyết định và dữ liệu truy vết |
| Dự phòng | 10 | Dành khoảng trống cho biến động |
| **Tổng** | **100** | |

Tôi đặt SLO trên p99 vì độ trễ trung bình không thể hiện được những giao dịch phải chờ lâu. Bước tra vector được dành 25 ms để các bước còn lại có đủ thời gian xử lý. Đây là ngân sách thiết kế; p99 toàn luồng phải được đo riêng vì không bằng tổng p99 của từng bước.

**A2. Exact search.** [fraud.csv](../results/fraud.csv), `index=none`, `setting=exact`:

| Thời điểm | p50 (ms) | p99 (ms) | Recall / fill | Catch@1% | AUC |
|---|---:|---:|---|---:|---:|
| 19:47:26 | 14.970 | 71.188 | 1 / 1 | 0.8915 | 0.9796 |
| 20:22:22 | 11.567 | 14.328 | 1 / 1 | 0.8915 | 0.9796 |

Ở lần đo 20:22:22, exact search có p99 14.328 ms, nằm trong ngân sách 25 ms. Vì vậy, ở quy mô PaySim hiện tại, exact vẫn là một lựa chọn phù hợp. Tuy nhiên, lần đo trước có p99 71.188 ms cho thấy độ trễ còn biến động. Nếu thời gian tăng tuyến tính theo số dòng, giới hạn 25 ms sẽ tương ứng khoảng `25/14.328 ≈ 1.745` lần quy mô hiện tại, tức khoảng 122 nghìn dòng với bộ nhớ khoảng 70 nghìn dòng của đề. Đây là ước lượng để xác định thời điểm cần đánh giá ANN, không phải kết quả đo ở quy mô đó.

**A3. Đầu gối, định luật Little và số replica.** Tôi sử dụng lượt `pg-hnsw`, `ef_search=40`, bắt đầu **21:36:58**, có `errors=0` trong [ramp.csv](../results/ramp.csv). Đường cong tương ứng nằm trong [ramp.png](../results/ramp.png).

| Client | QPS | Mean (ms) | p99 (ms) | L tính từ phép đo |
|---:|---:|---:|---:|---:|
| 1 | 368.5 | 2.71 | 16.19 | 1.00 |
| 2 | 1049.3 | 1.91 | 3.71 | 2.00 |
| 4 | 1960.4 | 2.04 | 3.40 | 4.00 |
| 8 | 2476.8 | 3.23 | 6.95 | 8.00 |
| 16 | 2265.1 | 7.06 | 19.53 | 15.99 |
| 32 | 2335.9 | 13.72 | 36.12 | 32.05 |
| 64 | 2183.9 | 29.38 | 76.81 | 64.16 |

Đầu gối nằm quanh **8 client**. Khi tăng lên 16 client, QPS giảm trong khi p99 tăng; đến 32 client, p99 đã vượt 25 ms. Kiểm tra định luật Little bằng độ trễ trung bình: `2476.8 × 0.00323 ≈ 8.00` và `2265.1 × 0.00706 ≈ 15.99`, gần với số client tương ứng. Server sử dụng gần 4 lõi CPU ở vùng bão hoà và không ghi nhận throttling.

Với công suất 2476.8 QPS ở 8 client, số replica tối thiểu để phục vụ 2.000 TPS là `ceil(2000/2476.8)=1`, giả sử tải được phân phối đều. Kết quả này áp dụng cho tải đọc Cohere; tải vừa đọc, vừa ghi và xoá được đánh giá ở phần D. Bảy dòng ramp bị lỗi trước đó có QPS bằng 0 và latency `nan` nên không được dùng để xác định đầu gối.

## Phần B: index và đánh đổi

**B1. Đường cong recall–QPS.** Tôi so sánh ba engine ở 8 client, dùng tham số build mặc định `opt=""`. Với mỗi engine, bảng ghi mức search nhỏ nhất trong các điểm đã đo đạt recall ≥ 0.90. Nguồn: [sweep.csv](../results/sweep.csv) và [pareto.png](../results/pareto.png).

| Engine · thời điểm | Build (s) | Dung lượng (MB) | RAM container (MB) | Search | Recall | QPS | p99 tải (ms) |
|---|---:|---:|---:|---|---:|---:|---:|
| pg-hnsw · 21:47:23 | 65.2 | 371.1 | 883.8 | ef_search=40 | 0.9552 | 2494.1 | 6.57 |
| pg-vchordrq · 22:04:51 | 11.5 | 394.3 | 876.9 | probes=10 | 0.9067 | 2168.2 | 8.52 |
| qd-int8 · 22:06:56 | 40.8 | 755.0 | 794.3 | ef=32 | 0.9071 | 3531.0 | 3.90 |

HNSW ở `ef_search=20` đạt recall **0.8997**, thấp hơn ngưỡng 0.90, nên tôi lấy `ef_search=40`. VectorChord build nhanh khoảng `65.2/11.5=5.67` lần so với HNSW. Khi so gần cùng recall 0.95, VectorChord `probes=20` đạt 0.9578 và 1528.8 QPS lúc 22:05:05; HNSW `ef_search=40` đạt 0.9552 và 2494.1 QPS. Như vậy, VectorChord có lợi về thời gian build, còn HNSW có QPS cao hơn ở hai điểm này. Tăng số cụm quét giúp VectorChord tăng recall nhưng cũng tăng chi phí tính toán.

Dung lượng trong bảng là kích thước index đối với PostgreSQL và collection trên đĩa đối với Qdrant; RAM là bộ nhớ của container. Thời gian build của hai hệ cũng được tính ở các công đoạn khác nhau. Tôi không chạy halfvec trong phần này. Về cơ chế, float16 giảm số byte của vector và có thể giảm lượng dữ liệu phải đọc từ bộ nhớ, nhưng mức giảm dung lượng và thay đổi QPS cần được đo thực tế.

**B2. Dao động cùng một điểm.** `pg-hnsw`, build mặc định, `ef_search=40`, 8 client, ba lượt lặp trong `sweep.csv`:

| Thời điểm | QPS | Recall | p99 tải (ms) |
|---|---:|---:|---:|
| 21:48:25 | 2445.8 | 0.9552 | 6.53 |
| 21:48:39 | 2437.1 | 0.9552 | 6.78 |
| 21:48:53 | 2422.0 | 0.9552 | 6.95 |

Ba lượt có QPS trung bình **2434.97**, chênh lệch giữa giá trị lớn nhất và nhỏ nhất **23.8 QPS**, tương đương **0.98%** trung bình; độ lệch chuẩn mẫu khoảng 12.04 QPS. Vì vậy, với điểm đo này, chênh lệch QPS dưới khoảng 1% có thể nằm trong dao động giữa các lần chạy. Recall giữ nguyên do cùng đồ thị và tập query. Mức dao động của engine khác cần được đánh giá bằng các lượt lặp riêng.

**B3. Recall và khả năng bắt gian lận.** Bảng tổng hợp từ [fraud.csv](../results/fraud.csv). `ef` là `ef_search`; HNSW m16 dùng `ef_construction=64`, m4 dùng 16. Recall, fill, catch và AUC của HNSW được lấy **trung bình qua ba lần build**; cột p99 ghi giá trị nhỏ nhất và lớn nhất giữa các lần chạy.

| Index / search | Recall | Fill | Catch@1% | AUC | p99 (ms) |
|---|---:|---:|---:|---:|---|
| Exact · 20:22:22 | 1.0000 | 1.0000 | 0.8915 | 0.9796 | 14.328 |
| HNSW m16, ef=5 | 0.4810 | 0.5006 | 0.8588 | 0.9620 | 0.751–0.966 |
| HNSW m16, ef=40 | 0.9704 | 1.0000 | 0.8794 | 0.9771 | 0.965–1.038 |
| HNSW m16, ef=100 | 0.9760 | 1.0000 | 0.8867 | 0.9785 | 1.160–1.250 |
| HNSW m4, ef=40 | 0.8351 | 1.0000 | 0.8787 | 0.9780 | 1.055–1.133 |
| IVF lists=265, probes=1 | 0.8803 | 0.9996 | 0.8889 | 0.9783 | 0.845 |
| IVF lists=265, probes=2 | 0.9784 | 0.9998 | 0.8917 | 0.9799 | 1.245 |
| IVF lists=265, probes=32 | 1.0000 | 1.0000 | 0.8915 | 0.9796 | 4.683 |

Ba lần build m16 bắt đầu lúc 22:08:39, 22:09:31, 22:10:23; m4 bắt đầu lúc 22:11:09, 22:11:45, 22:12:23; IVF chạy từ 22:12:59–22:13:49. Các cột catch và AUC tương ứng với `catch_at_fpr` và `roc_auc`. Precision được lấy từ `precision_true_rate`, có trọng số để phản ánh tỉ lệ gian lận thực tế.

- **B3a:** Với `ef=5 < k=10`, HNSW trả trung bình khoảng nửa số hàng cần, `fill≈0.5006`, dù `uses_index=True`. Lệnh truy vấn không phát sinh exception mà chỉ trả thiếu dòng; đây là lỗi im lặng về số lượng kết quả. Vì vậy, ngoài lỗi truy vấn, cần theo dõi số kết quả, tỉ lệ query thiếu k, fill và recall.
- **B3b:** So với exact, m16/ef5 giảm recall khoảng **51.90 điểm %**, còn catch giảm **3.27 điểm %**; m4/ef40 giảm lần lượt **16.49** và **1.28 điểm %**. Hai cấu hình m16/ef40 và m4/ef40 chênh recall 13.53 điểm % nhưng catch trung bình chỉ chênh 0.073 điểm %. Điểm gian lận dùng trọng số `1/(distance+0.001)`, nên ảnh hưởng của mỗi hàng xóm phụ thuộc khoảng cách và nhãn của nó. Khoảng catch của hai cấu hình ef40 chồng lấn (0.8663–0.8869 và 0.8654–0.8860), cho thấy khác biệt catch nhỏ hơn biến động giữa các lần build. Do đó, tôi đánh giá chất lượng bằng cả recall và catch@FPR.
- **B3c:** M16/ef100 có p99 1.160–1.250 ms, thấp hơn exact 14.328 ms ở lần đo sau. ANN giúp giảm độ trễ nhưng chấp nhận sai khác hàng xóm. Nếu ngoại suy tuyến tính từ khoảng 70 nghìn lên 100 triệu dòng, thời gian exact sẽ vào khoảng **20.5 giây/query**. Ước lượng này chưa tính thay đổi về cache, I/O và phần cứng.
- **B3d:** Khi phân phối gian lận thay đổi theo tuần, bộ nhớ cũ có thể không chứa các mẫu mới và làm giảm catch. Giới hạn insert lag giúp cập nhật sớm những ca đã được xác nhận, nhưng vẫn cần theo dõi drift và độ trễ có nhãn. Phần thực nghiệm này không đo catch theo từng tuần.

## Phần C: lọc theo chi nhánh và RLS

Tôi so sánh bảy chế độ trên ba chi nhánh với `k=10`, `ef=40`. Kết quả gồm 21 dòng từ **22:15:04–22:15:22** trong [branch.csv](../results/branch.csv). Mỗi ô là **fill / recall / p99 ms**; cả 21 dòng đều có `foreign_rows=0`.

| Chế độ | Nhánh 1 · 9.78% | Nhánh 18 · 1.04% | Nhánh 95 · 0.20% |
|---|---|---|---|
| post-filter | 0.388 / 0.3683 / 1.447 | 0.043 / 0.0430 / 2.411 | 1 / 1 / 1.266 |
| iterative-strict | 1 / 0.9200 / 2.033 | 1 / 0.9007 / 15.827 | 1 / 1 / 1.171 |
| iterative-relaxed | 1 / 0.9340 / 1.480 | 1 / 0.9457 / 6.106 | 1 / 1 / 1.047 |
| exact-btree | 1 / 1 / 15.079 | 1 / 1 / 3.509 | 1 / 1 / 1.311 |
| rls | 0.388 / 0.3683 / 5.107 | 0.043 / 0.0430 / 3.587 | 1 / 1 / 4.963 |
| rls-iterative | 1 / 0.9200 / 5.702 | 1 / 0.9007 / 18.326 | 1 / 1 / 4.245 |
| qdrant | 1 / 1 / 4.646 | 1 / 1 / 2.690 | 1 / 1 / 2.569 |

**C1. Fill kỳ vọng.** Với HNSW quét ứng viên rồi lọc theo chi nhánh, số hàng phù hợp kỳ vọng `ef×share` lần lượt là **3.912; 0.416; 0.080**, tương ứng fill khoảng **0.3912; 0.0416; 0.0080**. Hai chi nhánh đầu có fill thực tế 0.388 và 0.043, gần với tính toán. Riêng nhánh 95 đạt fill 1 vì planner chọn exact qua btree. Ở nhánh 18, mode `rls` chỉ trả trung bình 0.43 hàng/query: dữ liệu đúng chi nhánh nhưng quá ít để tìm đủ hàng xóm. Trên màn hình, giao dịch viên ở chi nhánh khoảng 1% có thể không thấy kết quả nào hoặc chỉ thấy 1–2 giao dịch tương tự thay vì đủ 10. Vì vậy, kiểm tra không có dòng lạ vẫn phải đi kèm fill và recall.

**C2. Planner và cách chọn đường truy vấn.** Nhánh 95 dùng `btree bitmap + sort` ở tất cả chế độ PostgreSQL và đạt recall 1. Nhánh 1 và 18 dùng HNSW, trừ chế độ exact-btree. Exact ở nhánh 9.78% có p99 **15.079 ms**, trong khi nhánh 1.04% chỉ mất **3.509 ms**. Từ kết quả này, tôi chọn exact cho tập lọc nhỏ; với nhánh lớn, dùng ANN kết hợp iterative scan để lấy đủ hàng xóm. Ngưỡng chuyển đổi phụ thuộc số hàng khớp và chi phí truy vấn trên từng hệ thống.

**C3. Strict và relaxed.** Ở nhánh 18, strict có p99 **15.827 ms**, recall **0.9007**; relaxed đạt **6.106 ms** và **0.9457**. Trong lần đo này, relaxed vừa nhanh hơn vừa có recall cao hơn. Do cho phép trả ứng viên lệch thứ tự, relaxed phải dùng CTE `MATERIALIZED` rồi `ORDER BY d + 0` để sắp xếp lại theo khoảng cách. Nếu quên sắp xếp lại ở truy vấn ngoài, thứ tự top-k trả về có thể bị lệch so với khoảng cách thực. Ở nhánh 95, planner đều dùng exact nên khác biệt giữa các mode không phản ánh riêng cơ chế iterative scan.

**C4. Tám phép thử.** [leak-20261207-221524.json](../results/leak-20261207-221524.json):

| Probe | Dòng thấy | Dòng khác nhánh | Ý nghĩa |
|---|---:|---:|---|
| Analyst + SET LOCAL | 1864 | 0 | Context trong transaction, đúng chi nhánh |
| Analyst quên branch | 0 | 0 | Fail-closed |
| Pool còn context session | 17605 | 17605 | Request sau kế thừa nhánh trước |
| View owner superuser | 180000 | 178136 | Quyền owner vượt RLS |
| View security_invoker | 1864 | 0 | Áp quyền người gọi |
| SECURITY DEFINER top-k | 10 | 8 | Top-k vượt phạm vi chi nhánh |
| SECURITY INVOKER top-k | 2 | 0 | Đúng phạm vi nhưng vẫn thiếu k |
| ETL BYPASSRLS | 180000 | 178136 | Quyền đặc biệt cần cô lập/audit |

Tám phép thử đều `pass=true` vì hành vi khớp với kỳ vọng của bài kiểm tra, bao gồm cả các trường hợp cố ý làm lộ dữ liệu. Với bốn đường lách trong [GUIDE mục 2.4](../docs/GUIDE.md), tôi đưa ra cách sửa và kiểm thử CI như sau:

| Đường lách | Sửa thiết kế | Kiểm thử CI |
|---|---|---|
| Pool session | Transaction riêng, SET LOCAL từ identity đã xác thực, không tin branch do client tự khai | Dùng lại cùng connection cho A rồi B/thiếu context; B không thấy A, thiếu context trả 0 |
| View owner | Dùng `security_invoker=true`, giới hạn owner và grants | Truy vấn qua view bằng role analyst, đếm foreign rows bằng 0 |
| SECURITY DEFINER | Dùng INVOKER khi đủ; thu hồi quyền execute không cần thiết | Gọi top-k bằng role ứng dụng/nhánh thực; kiểm branch và số kết quả |
| BYPASSRLS | Tách tài khoản ETL khỏi ứng dụng, quyền tối thiểu và audit | Kiểm app role không superuser/BYPASSRLS, không kế thừa role đặc quyền |

`FORCE ROW LEVEL SECURITY` không chặn superuser/BYPASSRLS. Role thường và context được gắn đúng là điều kiện của đường ứng dụng an toàn.

**C5. Qdrant.** Nhánh 1 có **17605** điểm khớp và dùng filtered HNSW. Nhánh 18 có **1864** điểm, nhánh 95 có **358** điểm, dưới ngưỡng khoảng **2560 vector** nên được gắn nhãn payload-index exact. Lab xác định các nhãn này bằng `_qd_plan` trong `vlab/txstore.py`, dựa trên ngưỡng 100 KB và vector 10 chiều float32. Recall bằng 1 ở nhánh 1 là kết quả của lần đo, dù đường tìm kiếm vẫn là ANN. Để bắt buộc filter, tôi đặt việc gắn `branch_id` tại service tra cứu: lấy chi nhánh từ danh tính đã xác thực và chặn client truy cập trực tiếp Qdrant. Cách này đòi hỏi quản lý thêm service, thông tin xác thực, phân quyền và log truy cập.

## Phần D: cuộc đua giờ cao điểm

Tôi chọn `qd-int8` với tham số build mặc định và `ef=64`. Cấu hình được lưu trong [race-config.json](race-config.json) với mã `2A202603823`. Tôi đã chạy **1 lượt race**, hoàn tất lúc **2026-12-07 22:40:18**. Kết quả nằm trong [leaderboard.csv](../results/leaderboard.csv) và [race JSON](../results/race-2A202603823-qd-int8-20261207-224018.json).

| Check | Kết quả race | Ngưỡng | Kết luận |
|---|---:|---|---|
| Recall trên tập sống | 0.9551 | ≥ 0.90 | Đạt |
| p99 | 11.05 ms | ≤ 25 ms | Đạt |
| Insert lag p99 | 0.099 s | ≤ 2 s | Đạt |
| Ghost hit | 0 | 0 | Đạt |
| Lỗi | 0 | 0 | Đạt |
| Write ratio | 0.996 | ≥ 0.95 | Đạt |

**QPS và điểm đua đạt 2947.1; erasure lag p99 là 0.081 s.** Lượt chạy dùng 16 client trong 60 giây, đồng thời insert 50 dòng/s và xoá 4 khách/s. Hệ thống thực hiện 2995/3000 insert, xoá 239/240 khách với 656 dòng. Write ratio bằng `min(2995/3000,239/240)=0.995833…`, làm tròn thành 0.996. Cả sáu điều kiện đều đạt; erasure lag được theo dõi riêng cùng kết quả xoá.

Tôi chọn cấu hình này vì năm lý do:

1. **Độ trễ:** Phần A3 cho thấy 16 client đã qua đầu gối HNSW. Qdrant vẫn giữ p99 11.05 ms khi chạy 16 client cùng luồng ghi và xoá, thấp hơn giới hạn 25 ms.
2. **Recall:** Ở phần B1, Qdrant ef32 đạt recall 0.9071; ef64 đạt **0.9547 và 3249.8 QPS** lúc 22:07:10. Tôi chọn ef64 để có khoảng cách lớn hơn với ngưỡng 0.90; recall sau race là 0.9551.
3. **Dao động giữa các lượt:** Phần B2 cho thấy QPS của cùng một cấu hình có thể chênh 0.98%. Vì vậy, tôi xét cả đường cong ở B1 và kết quả dượt trước khi chạy race, thay vì chỉ lấy điểm có QPS cao nhất.
4. **Chất lượng nghiệp vụ:** Phần B3 cho thấy m4/ef40 có recall 0.8351 nhưng catch vẫn đạt 0.8787, gần với m16/ef40. Khi vận hành, tôi theo dõi cả recall và catch@FPR; số catch trong B3 thuộc phép đo PaySim qua PostgreSQL.
5. **Lọc chi nhánh:** Ở phần C, Qdrant đạt fill và recall bằng 1 tại nhánh 1.04%, p99 2.690 ms; RLS không iterative chỉ có fill 0.043. Kết quả này phù hợp với yêu cầu lấy đủ hàng xóm theo chi nhánh, kết hợp cơ chế bắt buộc filter ở C5.

[Lượt dượt](../results/churn-qd-int8-20261207-223611.json) trước race đạt 2694.2 QPS, p99 12.87 ms, recall 0.9549, insert lag 0.148 s và erasure lag 0.150 s, không có lỗi hoặc ghost hit. Trong race, QPS giảm từ 3561.4 ở cửa sổ đầu xuống 2258.4 ở cửa sổ cuối dù p99 toàn lượt vẫn đạt. Điều này cho thấy cần theo dõi thêm khi chạy dài hơn. Thứ hạng cuối cùng được xác định từ lượt giảng viên chạy lại.

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

**Lựa chọn kiến trúc:** Tôi chọn Qdrant làm tầng tìm kiếm vector, còn PostgreSQL lưu hồ sơ giao dịch và lineage. Qdrant đạt 2947.1 QPS, recall 0.9551 và p99 11.05 ms trong race; tại chi nhánh 1.04%, fill đạt 1. Kết quả PaySim exact có catch@1% là 0.8915. Phép đo catch này được thực hiện qua PostgreSQL; phần Qdrant mới đánh giá recall và hiệu năng phục vụ.

**Cô lập chi nhánh:** Service tra cứu lấy chi nhánh từ danh tính đã xác thực, tự gắn filter và từ chối yêu cầu thiếu ngữ cảnh. Client không được truy cập trực tiếp Qdrant. Bốn đường rò từ pool, view owner, SECURITY DEFINER và BYPASSRLS ở C4 phải được đưa vào kiểm thử CI. PostgreSQL sử dụng RLS; Qdrant được kiểm soát qua service và quyền truy cập riêng.

**Dữ liệu và quyền xoá:** Theo [LEGAL_NOTES](../docs/LEGAL_NOTES.md), NĐ 356/2025 Điều 4 khoản 1 điểm k và khoản 2 yêu cầu bảo vệ dữ liệu nhạy cảm trong ngân hàng. Tôi dùng lineage `customer_id → tất cả id/vector` để xoá đồng bộ. Erasure lag p99 **0.081 s** rất nhỏ so với hạn **20 ngày** tại NĐ 356 Điều 5 khoản 4; trong thiết kế này, trọng tâm đáp ứng thời hạn nằm ở tiếp nhận, xác minh, phê duyệt, kiểm tra ngoại lệ và phối hợp backup/bên thứ ba. Số đo chỉ phản ánh bước ghi/xoá trong lab. VACUUM/optimizer thu hồi hoặc tái sử dụng trang/segment, không bảo đảm xoá sạch dấu vết trên đĩa, WAL hay backup; riêng thao tác này chưa đủ chứng minh đáp ứng yêu cầu xoá an toàn, ngăn khôi phục trái phép tại Luật 91 Điều 14 khoản 3. Với hồ sơ được xác định thuộc ngoại lệ Điều 14 khoản 2 dẫn Điều 19 khoản 1 điểm b về phòng, chống tội phạm và vi phạm pháp luật, tôi giữ hồ sơ trong kho cách ly có phân quyền và audit, đồng thời loại vector khỏi index online, chặn tái nạp. Quyết định áp dụng ngoại lệ phải có căn cứ cho từng hồ sơ, không áp dụng chung cho mọi giao dịch.

**Vận hành:** Với yêu cầu phê duyệt thẻ 24/7, không chấp nhận ngừng ngoài kế hoạch, tôi chọn **cấp độ 3** cho thiết kế theo TT 09/2020 Điều 5 khoản 4 điểm c. Nếu phục vụ từ 10 triệu khách trở lên, phải đánh giá cấp độ 4 theo khoản 5 điểm b; hệ thống nhiều thành phần lấy cấp độ cao nhất theo khoản 7. Vector còn gắn với khách hàng qua lineage nên tôi xem là **thông tin cá nhân** theo Điều 4 khoản 3, đồng thời chọn chính sách hạn chế tiếp cận và quản lý như **thông tin bí mật** theo khoản 4. Tôi áp dụng mã hoá khi lưu cho dữ liệu và backup theo biện pháp bảo vệ tại Điều 8 khoản 3, cùng phương án chống thất thoát dữ liệu theo khoản 4. Kế hoạch gồm backup/khôi phục (Điều 22), log (Điều 26), tài khoản và quyền tối thiểu (Điều 28, 30), kiểm thử và rollback thay đổi (Điều 37, 41, 42). Qdrant cũng phải được quản lý trong cùng phạm vi này. Đây là lựa chọn thiết kế theo ghi chú lab; các sửa đổi TT 09 sau năm 2020 chưa được kiểm tra trong tài liệu đó.

**Rollback:** Giữ phiên bản index và feature trước đó, đồng bộ cả dữ liệu mới lẫn trạng thái xoá. Khi catch giảm sau triển khai, chuyển truy vấn về phiên bản cũ đã kiểm tra, đồng thời giữ log để tìm nguyên nhân. Thời gian rollback cần được đo bằng diễn tập; thời gian build trong lab không đại diện cho thời gian khôi phục toàn hệ thống.

**Giới hạn của kết quả:** PaySim là dữ liệu mô phỏng, Cohere là vector Wikipedia dùng làm proxy độ khó, còn tập 100K nhỏ hơn quy mô ngân hàng thực tế. Tải closed loop có thể đánh giá thấp độ trễ đuôi. Race kéo dài 60 giây; độ tươi được đo từ lịch ghi đến khi lời gọi hoàn tất. Các phép đo chưa bao gồm luồng dữ liệu đầu cuối, drift dài hạn, dự phòng sự cố và xoá vật lý trên backup.

## Ghi chú dùng AI

Tôi sử dụng **Codex trong ứng dụng desktop của OpenAI** để hỗ trợ đọc tài liệu, hướng dẫn lệnh PowerShell, tổng hợp số liệu, soạn thảo và chỉnh sửa báo cáo. Các bảng được đối chiếu với CSV/JSON trong `results/`; cấu hình đua và kết quả SLO được kiểm tra bằng `python -m labkit`. Tôi cung cấp thông tin máy, chọn các lượt đo dùng trong báo cáo và góp ý bổ sung các phần B3a, C1, C3 cùng nội dung xoá dữ liệu, phân loại và vận hành ở phần E. Phần pháp lý tham khảo `docs/LEGAL_NOTES.md`.
