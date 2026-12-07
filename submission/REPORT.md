# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Nguyễn Đình Vũ Hải · MSSV: 2A202603820 · Mã học viên (`--team`): 2A202603820

Máy đo: CPU Intel(R) Core(TM) i5-14400F, số lõi 16 luồng, RAM: 15.8 GB, hệ điều hành Windows 11, compose dùng (`compose.yaml` hay thêm `compose.small.yaml`): `compose.yaml`

Quy ước: mọi con số phải có trong `results/`. Ghi đường dẫn tệp và dòng (hoặc tham số) sau mỗi số. 3–5 trang, memo Phần E tối đa 1 trang.

## Phần A: ngân sách SLO

### **A1.** Bảng chia ngân sách 100 ms

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
| --- | --- | --- |
| Mạng, API Gateway & xác thực | 10 | Truyền tải mạng, bắt tay TLS, kiểm tra token và giới hạn lưu lượng đầu vào. |
| Đọc đặc trưng trực tuyến (Redis / Feature Store) | 15 | Lấy lịch sử giao dịch gần nhất và tần suất hoạt động của thẻ để chuẩn bị đầu vào. |
| Tạo embedding & suy luận mô hình | 15 | Biến đổi dữ liệu giao dịch thành vector và chấm điểm rủi ro bằng mô hình ML. |
| **Tra vector** | **≤ 25 (p99)** | Tìm top-$k$ giao dịch tương đồng để đối chiếu mẫu gian lận; chiếm phần lớn ngân sách nhưng vẫn chừa biên an toàn cho các bước còn lại. |
| Luật nghiệp vụ & tổng hợp quyết định | 10 | Kết hợp điểm ML, kết quả tra vector, kiểm tra danh sách chặn và hạn mức thẻ. |
| Kiểm tra số dư & ghi nhận trạng thái | 15 | Khóa hạn mức tạm thời và ghi nhận trạng thái giao dịch vào hệ thống lưu trữ. |
| Dự phòng mạng nội bộ & đóng gói dữ liệu | 10 | Hấp thụ biến động mạng nội bộ, serialize payload và các khoảng dừng GC. |
| **Tổng cộng** | **100** | Đảm bảo toàn bộ luồng phê duyệt đạt SLO 100 ms ở phân vị p99. |

**Vì sao SLO đặt trên p99 chứ không phải trung bình:**

* Độ trễ thực tế của hệ thống phân tán luôn có đuôi lệch phải thay vì phân phối chuẩn; giá trị trung bình dễ che khuất các điểm nghẽn cục bộ do GC pause, tranh chấp khóa, hàng đợi tích tụ hoặc cache miss.
* Ở mức tải 2 000 TPS, 1% giao dịch chậm nhất (vượt ngưỡng p99) tương ứng 20 giao dịch mỗi giây bị trễ hoặc timeout, làm giảm trực tiếp tỷ lệ duyệt giao dịch thành công.
* Khi luồng xử lý gọi qua nhiều dịch vụ con liên tiếp, xác suất một giao dịch dính đuôi chậm tăng lên theo số bước gọi, nên từng thành phần đều phải kiểm soát chặt ở phân vị p99.

---

### **A2.** Exact search trên PaySim (`results/fraud.csv`, dòng `index=none`)

* **Kết quả đo:** `p50 = 10,466 ms`, `p99 = 14,457 ms` (`k = 10`, `recall = 1,0`, `roc_auc = 0,9796`, `uses_index = False`, `build_s = 0`, `index_mb = 0`).
* **Có cần ANN ở quy mô này không?** Chưa bắt buộc nếu chỉ xét độ trễ đơn lẻ, vì exact search đạt `p99 = 14,457 ms` (nằm dưới mức `25 ms`), đạt `recall = 1,0` tuyệt đối và không tốn chi phí dựng hay lưu chỉ mục. Tuy nhiên, nếu phải gánh nhiều truy vấn đồng thời ở lưu lượng cao, việc quét tuyến tính sẽ nhanh chóng làm nghẽn CPU và băng thông bộ nhớ, khi đó vẫn cần ANN để giữ thông lượng.
* **Từ quy mô nào thì bắt buộc dùng ANN?** Exact search có độ phức tạp tuyến tính $O(N \cdot d)$ theo số lượng vector $N$ và số chiều $d$. Với mốc hiện tại đã tiêu tốn khoảng 14,5 ms ở p99, chỉ cần tập dữ liệu tăng khoảng gấp đôi (hoặc chạm ngưỡng vài trăm nghìn đến 1 triệu vector tùy số chiều), độ trễ đơn lẻ sẽ vượt ngân sách `25 ms (p99)`. Khi kết hợp với yêu cầu chịu tải hàng trăm đến hàng nghìn QPS, ANN (như HNSW hoặc IVF) trở thành yêu cầu bắt buộc.

---

### **A3.** Phân tích `results/ramp.csv` và tính số replica

* **Đầu gối (Knee) trong `results/ramp.csv` và `results/ramp.png`:**
  * Nằm tại **`conc = 8`** (dòng `pg-hnsw, ef_search=40, conc=8`), nơi thông lượng đạt đỉnh **`1 872,3 QPS`**, độ trễ vẫn thấp (`mean = 4,27 ms`, `p99 = 9,92 ms ≤ 25 ms`), `errors = 0`, và CPU máy chủ tiến sát ngưỡng bão hòa (`srvCPU = 3,78` trên 4 lõi, khoảng 94,5%).
  * Từ `conc = 16` trở đi, CPU chạm trần (`3,93` lõi), thông lượng không tăng mà giảm ngược (`1 736,6` → `1 702,0` → `1 544,3 QPS`), trong khi `p99` tăng vọt (`23,81 ms` sát ngưỡng SLO tại `conc = 16`, rồi phá vỡ SLO lên `49,74 ms` và `138,97 ms` ở `conc = 32, 64`) kèm số lỗi tăng mạnh (`4` → `32` → `48 errors`).
* **Kiểm chứng `L = X * R` (Định luật Little) so với `conc`:**
  * Ở toàn bộ các mức tải hợp lệ (`conc = 1` đến `64`), tích `L = QPS × (mean_ms / 1000)` khớp gần như tuyệt đối với `conc` (sai lệch dưới 1%): `conc = 1` cho `1,00`; `conc = 2` cho `2,00`; `conc = 4` cho `3,99`; `conc = 8` cho `7,99`; `conc = 16` cho `15,99`; `conc = 32` cho `31,69` (lệch 0,97%); `conc = 64` cho `63,55` (lệch 0,70%).
  * Kết quả này xác nhận hệ thống đo vòng kín hoạt động chính xác và không bị nghẽn phía client. Độ hụt nhỏ dưới 1% ở `conc = 32, 64` xuất phát từ chi phí vòng lặp client và thời gian xử lý lỗi khi máy chủ quá tải.
* **Số replica cho 2 000 TPS giờ cao điểm, kèm cách tính:**
  * Thông lượng đỉnh an toàn tại đầu gối (`conc = 8`, `p99 = 9,92 ms ≤ 25 ms`): $X_{\text{knee}} = 1\,872{,}3\text{ QPS/replica}$.
  * Mức tối thiểu theo lý thuyết (chưa tính biên dự phòng):
    $$\left\lceil \frac{2\,000}{1\,872{,}3} \right\rceil = \lceil 1{,}07 \rceil = 2\text{ replica}$$
  * Mức vận hành an toàn với biên dự phòng 70% công suất (tránh chạy sát ngưỡng bão hòa CPU 94,5% tại `conc = 8`): công suất an toàn mỗi replica là $1\,872{,}3 \times 0{,}70 \approx 1\,310{,}6\text{ QPS}$ (tương ứng vùng `conc` từ 2 đến 4, giữ `p99 ≈ 5 ms`, CPU khoảng 60–65%), nên số replica gánh tải là $\lceil 2\,000 / 1\,310{,}6 \rceil = \lceil 1{,}53 \rceil = \mathbf{2\text{ replica}}$.
  * **Khuyến nghị triển khai thực tế (dự phòng chịu lỗi $N + 1$):** **3 replica** ($2 + 1$). Khi 1 replica gặp sự cố hoặc bảo trì đúng giờ cao điểm, 2 replica còn lại vẫn gánh trọn 2 000 TPS (khoảng 1 000 TPS/replica) với `p99 < 6 ms`, đảm bảo không vi phạm ngân sách SLO 25 ms.

## Phần B: index và đánh đổi

**B1.** Bảng cấu hình (`results/sweep.csv`, kèm `results/pareto.png`):

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `pg-hnsw` | mặc định (`m=16, ef_construction=64`) | 77,9 | 371,1 | 892,1 | `ef_search=20` | 0,9066 | 3227,5 |
| `pg-vchordrq` | mặc định | 11,9 | 394,5 | 878,8 | `probes=10` | 0,9077 | 1287,6 |
| `qd-int8` | mặc định (nén int8) | 8,1 | 755,0 | 861,2 | `ef=32` | 0,9013 | 1976,9 |

VectorChord so với HNSW (thời gian build và cái giá phải trả): `pg-vchordrq` dựng chỉ mục nhanh hơn `pg-hnsw` khoảng **6,5 lần** (11,9 s so với 77,9 s cùng đợt chạy `sweep.csv`), rất thuận lợi khi cần nạp lại hoặc mở rộng dữ liệu lớn. Cái giá phải trả là hiệu năng truy vấn thấp hơn ở cùng ngưỡng `recall ≥ 0,90`: tại `probes=10`, QPS chỉ đạt **1287,6** (chưa bằng một nửa `pg-hnsw` ở mức 3227,5 QPS), `p99(c=8)` cao hơn rõ rệt (**15,97 ms** so với **6,38 ms**), và khi tăng `probes` lên 40–80 để kéo recall cao hơn thì QPS giảm nhanh (855,2 → 508,8 QPS) còn `p99` tăng lên 25,52–45,61 ms; ngoài ra dung lượng index cũng lớn hơn nhẹ (394,5 MB so với 371,1 MB). `halfvec` giảm dung lượng bao nhiêu, và vì sao QPS có thể tăng: `halfvec` (float16, 2 byte/chiều) giảm khoảng **50%** dung lượng lưu trữ vector và chỉ mục so với `vector` (float32, 4 byte/chiều). QPS có thể tăng vì chỉ mục nhỏ gọn hơn dễ nằm trọn trong RAM và `shared_buffers` (tăng tỷ lệ cache hit, giảm đọc đĩa), đồng thời giảm một nửa lượng dữ liệu phải truyền qua băng thông bộ nhớ khi duyệt đồ thị và tính khoảng cách.

**B2.** Ba lần chạy lại cùng một điểm (`results/sweep.csv`, các dòng `pg-hnsw, ef_search=40, conc=8` cuối tệp): QPS **1689,2 – 2324,4 – 2004,4** (trung bình **2006,0**, khoảng min–max **635,2 QPS ≈ 31,7%**, độ lệch chuẩn **317,6 QPS ≈ 15,8%**), recall **0,9535 – 0,9535 – 0,9535** (dao động bằng 0). Khác biệt tối thiểu đáng tin giữa hai cấu hình: Với **QPS**, do nhiễu đo lường trên cùng một cấu hình đã dao động tới khoảng 32% (khoảng $2\sigma \approx 635\text{ QPS}$), hai cấu hình chỉ đáng tin là khác biệt khi QPS chênh lệch **trên 30–35%** (hoặc phải chạy lặp nhiều lần hơn để lấy trung vị); còn với **recall@10**, kết quả hoàn toàn tất định trên cùng một index nên chỉ cần chênh lệch vài phần nghìn là đã phản ánh khác biệt thực sự.

**B3.** Bảng PaySim (`results/fraud.csv`):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
| --- | --- | --- | --- | --- | --- | --- |
| `none` | `exact` | 1,0000 | 1,00 | 0,8915 | 0,9796 | 14,46 |
| `hnsw` (`m=16, efc=64`) | `ef_search=5` | 0,4551 | 0,50 | 0,8540 | 0,9448 | 1,61 |
| `hnsw` (`m=16, efc=64`) | `ef_search=10` | 0,8960 | 1,00 | 0,8615 | 0,9609 | 2,06 |
| `hnsw` (`m=16, efc=64`) | `ef_search=20` | 0,9054 | 1,00 | 0,8699 | 0,9649 | 2,21 |
| `hnsw` (`m=16, efc=64`) | `ef_search=40` | 0,9172 | 1,00 | 0,8747 | 0,9710 | 1,82 |
| `hnsw` (`m=16, efc=64`) | `ef_search=100` | 0,9285 | 1,00 | 0,8822 | 0,9744 | 2,01 |
| `hnsw` (`m=4, efc=16`) | `ef_search=5` | 0,4624 | 0,50 | 0,8749 | 0,9677 | 1,36 |
| `hnsw` (`m=4, efc=16`) | `ef_search=10` | 0,8785 | 1,00 | 0,8836 | 0,9783 | 1,55 |
| `hnsw` (`m=4, efc=16`) | `ef_search=20` | 0,8917 | 1,00 | 0,8851 | 0,9792 | 2,09 |
| `hnsw` (`m=4, efc=16`) | `ef_search=40` | 0,9014 | 1,00 | 0,8904 | 0,9795 | 1,57 |
| `ivfflat` (`lists=265`) | `probes=1` | 0,8778 | 1,00 | 0,8884 | 0,9775 | 1,36 |
| `ivfflat` (`lists=265`) | `probes=2` | 0,9768 | 1,00 | 0,8893 | 0,9794 | 1,48 |
| `ivfflat` (`lists=265`) | `probes=4` | 0,9984 | 1,00 | 0,8909 | 0,9795 | 1,77 |
| `ivfflat` (`lists=265`) | `probes=8` | 0,9999 | 1,00 | 0,8915 | 0,9796 | 2,59 |
| `ivfflat` (`lists=265`) | `probes=32` | 1,0000 | 1,00 | 0,8915 | 0,9796 | 7,09 |

* **B3a.** Cấu hình có `fill` < 1, vì sao, có exception không, metric production nào phát hiện: Cả hai cấu hình HNSW (`m=16, efc=64` và `m=4, efc=16`) tại **`hnsw.ef_search=5`** đều có `fill = 0,50`. Nguyên nhân là `ef_search = 5 < k = 10`: HNSW giới hạn kích thước danh sách ứng viên động bằng `ef_search`, nên truy vấn chỉ trả về tối đa 5 trên 10 hàng xóm. Hệ thống không ném ra exception nào (cắt cụt kết quả im lặng). Trong production, cần theo dõi metric **tỷ lệ điền đủ (`fill_rate = returned_rows / k`)**, **tỷ lệ truy vấn trả thiếu (`underfill_rate`: phần trăm truy vấn có `returned_rows < k`)** và đặt cảnh báo khi `fill_rate < 1,0` hoặc `min(returned_rows) < k`.
* **B3b.** Mức giảm recall so với mức giảm catch@1% ở (i) `ef_search` nhỏ nhất và (ii) m=4, và cơ chế: So với `exact` (`recall = 1,0000`, `catch@1% = 0,8915`):
  * **(i) `ef_search=5`**: `recall@10` tụt mạnh **54,49 điểm %** (về 0,4551 ở `m=16`) và **53,76 điểm %** (về 0,4624 ở `m=4`), nhưng `catch@1%` chỉ giảm nhẹ **3,75 điểm %** (0,8540) và **1,66 điểm %** (0,8749).
  * **(ii) `m=4, efc=16`** (xét `ef_search=10..40` khi `fill=1,0`): `recall@10` giảm **9,86–12,15 điểm %** (0,9014–0,8785), trong khi `catch@1%` gần như giữ nguyên, chỉ giảm **0,11–0,79 điểm %** (0,8904–0,8836).
  * **Cơ chế:** Mô hình chấm điểm gian lận dựa trên tỷ lệ nhãn gian lận trong vùng lân cận chứ không phụ thuộc vào việc tìm đúng tuyệt đối từng ID hàng xóm gần nhất. Các giao dịch gian lận thường tụ thành cụm dày đặc trong không gian vector, nên dù ANN bỏ sót một số hàng xóm gần nhất thực sự (làm giảm `recall@k`), các hàng xóm thay thế vẫn nằm trong cùng cụm có nhãn tương tự, khiến điểm rủi ro và `catch@1%` ít bị ảnh hưởng.
* **B3c.** Exact so với ANN, và lập luận ở quy mô 100 triệu giao dịch: Ở quy mô hiện tại (khoảng 70 nghìn dòng), `exact` đạt `p99 = 14,46 ms` (vẫn dưới SLO 25 ms), còn ANN (`ivfflat` `probes=4..8` hoặc `hnsw` `ef_search=20..40`) giảm `p99` xuống còn **1,77–2,59 ms** (nhanh hơn khoảng 6–8 lần) mà `catch@1%` và `AUC` gần như tương đương (`0,8909–0,8915` và `0,9795–0,9796`). Ở quy mô **100 triệu giao dịch** (tăng khoảng 1 400 lần), `exact` quét tuyến tính $O(N)$ sẽ đội `p99` lên hàng chục giây và làm cạn kiệt CPU cùng băng thông bộ nhớ, hoàn toàn bất khả thi với SLO 25 ms và 2 000 TPS. Khi đó **ANN là bắt buộc** vì độ phức tạp tìm kiếm gần như logarit $O(\log N)$ (HNSW) hoặc chỉ quét một phần nhỏ danh sách đảo (IVF/VectorChord), kết hợp với nén vector (`halfvec`/`int8`) và phân mảnh dữ liệu để giữ độ trễ trong ngân sách.
* **B3d.** Độ trôi theo tuần và liên hệ với luật độ tươi: Trong bài toán chống gian lận, hành vi kẻ gian thay đổi liên tục theo thời gian, khiến các mẫu gian lận mới dần khác với bộ nhớ lịch sử tĩnh (như tập `step <= 327`), làm `catch@1%` và `AUC` suy giảm dần qua từng tuần nếu bộ nhớ vector không được cập nhật. Do đó, hệ thống cần áp dụng **luật độ tươi**: liên tục nạp và cập nhật các giao dịch mới đã xác nhận nhãn vào bộ nhớ vector theo cửa sổ trượt (ví dụ giữ 30–90 ngày gần nhất) để giữ chất lượng phát hiện gian lận, đồng thời khống chế dung lượng chỉ mục không phình to vô hạn và lên lịch bảo trì/nén định kỳ để tránh phân mảnh đồ thị.

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
| --- | --- | --- | --- | --- | --- | --- |
| 1 (9,781%) | `post-filter` | 0,397 | 0,3793 | 2,09 | 0 | HNSW index scan |
| 1 (9,781%) | `iterative-strict` | 1,000 | 0,9267 | 3,27 | 0 | HNSW index scan |
| 1 (9,781%) | `iterative-relaxed` | 1,000 | 0,9310 | 2,57 | 0 | HNSW index scan |
| 1 (9,781%) | `exact-btree` | 1,000 | 1,0000 | 10,85 | 0 | btree bitmap + sort |
| 1 (9,781%) | `rls` | 0,397 | 0,3793 | 5,75 | 0 | HNSW index scan |
| 1 (9,781%) | `rls-iterative` | 1,000 | 0,9267 | 5,43 | 0 | HNSW index scan |
| 1 (9,781%) | `qdrant` | 1,000 | 0,9967 | 9,61 | 0 | qdrant filtered HNSW: 17605 points match, full_scan_threshold ~2560 vectors |
| 18 (1,036%) | `post-filter` | 0,045 | 0,0440 | 2,58 | 0 | HNSW index scan |
| 18 (1,036%) | `iterative-strict` | 1,000 | 0,8923 | 13,31 | 0 | HNSW index scan |
| 18 (1,036%) | `iterative-relaxed` | 1,000 | 0,9393 | 9,55 | 0 | HNSW index scan |
| 18 (1,036%) | `exact-btree` | 1,000 | 1,0000 | 4,43 | 0 | btree bitmap + sort |
| 18 (1,036%) | `rls` | 0,045 | 0,0440 | 5,97 | 0 | HNSW index scan |
| 18 (1,036%) | `rls-iterative` | 1,000 | 0,8923 | 13,28 | 0 | HNSW index scan |
| 18 (1,036%) | `qdrant` | 1,000 | 1,0000 | 5,31 | 0 | qdrant payload-index scan (exact): 1864 points match, full_scan_threshold ~2560 vectors |
| 95 (0,199%) | `post-filter` | 1,000 | 1,0000 | 2,14 | 0 | btree bitmap + sort |
| 95 (0,199%) | `iterative-strict` | 1,000 | 1,0000 | 1,69 | 0 | btree bitmap + sort |
| 95 (0,199%) | `iterative-relaxed` | 1,000 | 1,0000 | 1,82 | 0 | btree bitmap + sort |
| 95 (0,199%) | `exact-btree` | 1,000 | 1,0000 | 2,04 | 0 | btree bitmap + sort |
| 95 (0,199%) | `rls` | 1,000 | 1,0000 | 7,48 | 0 | btree bitmap + sort |
| 95 (0,199%) | `rls-iterative` | 1,000 | 1,0000 | 13,36 | 0 | btree bitmap + sort |
| 95 (0,199%) | `qdrant` | 1,000 | 1,0000 | 3,40 | 0 | qdrant payload-index scan (exact): 358 points match, full_scan_threshold ~2560 vectors |

* **C1.** Fill kỳ vọng tính tay (`ef_search` × tỉ lệ chi nhánh) so với số đo, và vì sao kiểm thử "0 dòng lạ" chưa đủ: Với `ef_search = 40` và `k = 10`:
  * Chi nhánh 1 (9,781%): số dòng kỳ vọng là $40 \times 0{,}09781 \approx 3{,}91$ dòng, tương ứng `fill` kỳ vọng $\approx 0{,}391$, khớp sát với số đo **`0,397`** ở cả `post-filter` và `rls`.
  * Chi nhánh 18 (1,036%): số dòng kỳ vọng là $40 \times 0{,}01036 \approx 0{,}41$ dòng, tương ứng `fill` kỳ vọng $\approx 0{,}041$, khớp sát với số đo **`0,045`**.
  * Chi nhánh 95 (0,199%): nếu chạy HNSW post-filter, số dòng kỳ vọng chỉ là $40 \times 0{,}00199 \approx 0{,}08$ (`fill` $\approx 0{,}008$), nhưng thực tế đo được **`1,000`** vì planner đã tự chuyển sang `btree bitmap + sort` để quét chính xác toàn bộ 358 dòng.
  * **Vì sao kiểm thử "0 dòng lạ" chưa đủ:** Ở `post-filter` và `rls` (chi nhánh 1 và 18), `foreign_rows = 0` nên vẫn vượt qua bài kiểm tra cách ly dữ liệu, nhưng truy vấn bị trả thiếu nghiêm trọng (`fill = 0,397` và `0,045`, `recall` tụt xuống `0,3793` và `0,0440`) mà không phát sinh lỗi. Vì vậy, kiểm thử chất lượng bắt buộc phải kiểm tra đồng thời cả `foreign_rows = 0` (bảo mật) lẫn `fill = 1,0` và `recall` (độ đầy đủ và chính xác).
* **C2.** Đường planner chọn ở chi nhánh nhỏ nhất, chi phí exact-btree ở chi nhánh 10%, luật chọn đường theo kích thước chi nhánh:
  * Ở chi nhánh nhỏ nhất (chi nhánh 95, chiếm 0,199%, khoảng 358 dòng), planner của Postgres tự động chọn **`btree bitmap + sort`** cho mọi chế độ (kể cả `post-filter` và `rls`), đạt `fill = 1,000`, `recall = 1,0000` với `p99 = 1,69–2,14 ms` (riêng các chế độ bật `rls` là 7,48–13,36 ms). Tương tự, Qdrant cũng chuyển sang `payload-index scan (exact)` cho cả chi nhánh 18 (1 864 điểm) và chi nhánh 95 (358 điểm) do nhỏ hơn ngưỡng `full_scan_threshold ~2560 vectors`.
  * Ở chi nhánh lớn khoảng 10% (chi nhánh 1, 17 605 dòng), `exact-btree` phải quét và sắp xếp toàn bộ khoảng 17,6 nghìn vector nên `p99` tăng lên **`10,85 ms`**, chậm hơn gấp 3–4 lần so với `iterative-relaxed` (`2,57 ms`) và `iterative-strict` (`3,27 ms`).
  * **Luật chọn đường theo kích thước chi nhánh:** Với chi nhánh nhỏ (tỉ lệ $\le$ 1–2%, dưới ngưỡng khoảng 2 000–3 000 dòng), dùng `exact-btree` hoặc payload-index scan trên Qdrant để đạt `recall = 1,0` tuyệt đối với độ trễ thấp (`p99` khoảng 2–5 ms). Với chi nhánh vừa và lớn (tỉ lệ $>$ 2–5%, hàng chục nghìn dòng), dùng HNSW iterative scan (`iterative-relaxed` hoặc `rls-iterative`, hoặc Qdrant filtered HNSW) để giữ `fill = 1,0`, `recall > 0,92` và `p99` ổn định dưới ngưỡng SLO.
* **C3.** `iterative-strict` so với `iterative-relaxed`, và vì sao phải sắp xếp lại bên ngoài:
  * **`iterative-strict`** đảm bảo các ứng viên trả ra theo đúng thứ tự khoảng cách tăng dần nhưng phải duyệt đồ thị thận trọng hơn và tốn nhiều bước mở rộng hơn khi lọc chặt (ở chi nhánh 18: `p99 = 13,31 ms`, `recall = 0,8923`).
  * **`iterative-relaxed`** cho phép trả ứng viên theo thứ tự gần đúng để mở rộng đồ thị nhanh và thoáng hơn, giúp giảm độ trễ đáng kể đồng thời tăng recall (chi nhánh 1: `p99` giảm từ 3,27 xuống **2,57 ms**, `recall` tăng từ 0,9267 lên **0,9310**; chi nhánh 18: `p99` giảm từ 13,31 xuống **9,55 ms**, `recall` tăng từ 0,8923 lên **0,9393**).
  * **Vì sao phải sắp xếp lại bên ngoài (outer `ORDER BY`):** Vì ở chế độ `relaxed_order`, danh sách top-$k$ trả về từ bước quét chỉ mục có thể hơi lệch thứ tự khoảng cách tăng dần tuyệt đối. Bọc truy vấn bằng một lớp `ORDER BY distance LIMIT k` bên ngoài (sắp xếp lại trên tập nhỏ các ứng viên đã lấy ra) vừa giữ được tốc độ và recall cao của `iterative-relaxed`, vừa đảm bảo kết quả cuối cùng trả về ứng dụng luôn đúng thứ tự khoảng cách chính xác.
* **C4.** Kết quả `leak` (`results/leak-*.json`):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
| --- | --- | --- | --- |
| `analyst + SET LOCAL branch` | 1864 | 0 | Đường an toàn: ngữ cảnh chi nhánh chỉ tồn tại trong transaction hiện tại, RLS lọc chính xác. |
| `analyst, quên đặt branch` | 0 | 0 | Fail-closed: không có ngữ cảnh chi nhánh nên trả về 0 dòng thay vì lộ toàn bộ dữ liệu. |
| `pool: request trước SET (session), request sau quên` | 17605 | 17605 | Rò chéo chi nhánh: `SET` cấp session bám lại trên connection trong pool, khiến request sau đọc nhầm dữ liệu chi nhánh trước. |
| `view của superuser (security_invoker=false)` | 180000 | 178136 | View mặc định chạy bằng quyền owner (superuser) nên bỏ qua hoàn toàn RLS. |
| `view security_invoker=true` | 1864 | 0 | Bản sửa: view chạy bằng quyền người gọi (`analyst`), RLS được thực thi đầy đủ. |
| `hàm SECURITY DEFINER (top-k)` | 10 | 8 | Hàm chạy bằng quyền owner nên truy vấn top-$k$ trên toàn ngân hàng, làm lộ 8/10 dòng chi nhánh khác. |
| `hàm SECURITY INVOKER (top-k)` | 2 | 0 | Bản sửa: dùng mặc định `SECURITY INVOKER` để hàm chịu sự chi phối của RLS theo role người gọi. |
| `role BYPASSRLS (etl_job)` | 180000 | 178136 | Đúng thiết kế cho tiến trình ETL nội bộ, nhưng là quyền nhạy cảm bắt buộc phải kiểm soát chặt và audit. |

  Cách sửa và kiểm thử CI cho bốn đường lách ở `docs/GUIDE.md` mục 2.4:
  1. **Rò chéo qua connection pool (`SET` cấp session):** Luôn dùng `SET LOCAL` bên trong transaction để biến ngữ cảnh tự hủy khi kết thúc giao dịch, cấu hình `DISCARD ALL` hoặc `RESET ALL` khi trả kết nối về pool, và viết policy theo hướng fail-closed (`current_setting(..., true)` rỗng thì trả 0 dòng). Trên CI, chạy mô phỏng hai request liên tiếp trên cùng một connection pool (request đầu đặt chi nhánh A, request sau cố tình bỏ qua) và kiểm tra request sau phải trả về `0` dòng (`foreign_rows == 0`).
  2. **View bỏ qua RLS (`security_invoker = false`):** Bắt buộc khai báo `WITH (security_invoker = true)` cho mọi view truy vấn bảng có bật RLS. Trên CI, quét catalog `pg_class` để chặn mọi view thiếu cờ `security_invoker=true` trên các bảng nhạy cảm, kèm test chạy `SELECT` bằng role `analyst` để xác nhận `foreign_rows == 0`.
  3. **Hàm `SECURITY DEFINER` vượt RLS:** Ưu tiên dùng mặc định `SECURITY INVOKER`; trường hợp đặc biệt bắt buộc dùng `SECURITY DEFINER` thì phải khóa `search_path` và tự kiểm tra điều kiện `branch_id` tường minh bên trong thân hàm. Trên CI, truy vấn `pg_proc` để từ chối mọi hàm có `prosecdef = true` ngoài danh sách cho phép, đồng thời gọi thử hàm top-$k$ bằng role `analyst` để đảm bảo `foreign_rows == 0`.
  4. **Role có quyền `BYPASSRLS` hoặc `SUPERUSER`:** Tách biệt hoàn toàn role ứng dụng (`NOBYPASSRLS`, không phải chủ sở hữu bảng) khỏi role ETL (`etl_job`) và giới hạn danh sách role đặc quyền. Trên CI, đối chiếu danh sách role có `rolbypassrls = true` hoặc `rolsuper = true` trong `pg_roles` với tệp cấu hình audit đã duyệt trong repo, chặn build ngay nếu xuất hiện role lạ.
* **C5.** Cơ chế bắt buộc filter `branch_id` cho Qdrant và cái giá của nó:
  * **Cơ chế bắt buộc:** Qdrant không có RLS gốc gắn với role hay transaction ở tầng database như Postgres, nên phải ép buộc lọc ở tầng API Gateway hoặc Backend Service (hoặc dùng JWT RBAC của Qdrant): trích xuất `branch_id` từ JWT đã xác thực của người dùng và tiêm cứng điều kiện `must: [branch_id == <tenant>]` vào mọi truy vấn (không nhận `branch_id` từ tham số client gửi lên), đồng thời tạo payload index trên trường `branch_id` để Qdrant chạy filtered HNSW hoặc payload-index scan hiệu quả.
  * **Cái giá phải trả:** Thứ nhất, trách nhiệm bảo mật chuyển từ tầng cơ sở dữ liệu lên tầng ứng dụng/gateway, nên chỉ cần một truy vấn mới quên chèn bộ lọc là có thể rò rỉ dữ liệu chéo chi nhánh. Thứ hai, hệ thống phải duy trì pipeline đồng bộ hai nơi giữa Postgres và Qdrant, tốn thêm dung lượng lưu trữ cho payload index và chi phí quản lý xác thực riêng cho Qdrant. Thứ ba, khi số điểm khớp vượt `full_scan_threshold` (như chi nhánh 1 với 17 605 điểm), filtered HNSW trên Qdrant có `p99 = 9,61 ms`, chậm hơn so với `iterative-relaxed` trên Postgres (`2,57 ms`), dù đạt `recall` cao hơn (`0,9967`).

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất (`results/leaderboard.csv`) và `results/race-*.json` tương ứng: `team=2A202603820`, `engine=qd-int8`, `params=ef=48` (`conc=16`, `ts=2026-12-07 20:40:02`), đạt **`qps = 2313,7`**, **`p99_ms = 16,73`**, **`recall = 0,9403`**, **`ghosts = 0`**, `mem_mb = 439,8`, `size_mb = 755,0`, `slo_met = true`, `failed = ""`, **`score = 2313,7`**.

`insert_lag_p99_s`: **0,116** · `erasure_lag_p99_s`: **0,127** · `write_ratio`: **0,996**

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:

1. **Chọn `qd-int8` dựa trên đánh đổi hiệu năng ở Phần B1:** `qd-int8` có thời gian build nhanh nhất (8,1 s so với 77,9 s của `pg-hnsw`), giữ `p99(c=8)` ổn định quanh 7,02–9,46 ms ngay cả khi tăng `ef` lên 256, trong khi `pg-vchordrq` chỉ đạt 1287,6 QPS tại `probes=10` còn `pg-hnsw` bị tăng vọt `p99` lên 23,35–44,34 ms khi đẩy recall cao.
2. **Tinh chỉnh `ef=48` và `conc=16` dựa trên đường cong tải Phần A3 & B1:** Khác với `pg-hnsw` chạm đầu gối CPU tại `conc=8` (1872,3 QPS, 3,78/4 lõi ở Phần A3) và tụt QPS ở `conc=16`, `qd-int8` ở `conc=8` mới tiêu thụ 1,71–2,23 lõi nên còn dư địa mở rộng lên `conc=16`; chọn `ef=48` (nằm giữa mốc `ef=32` recall 0,9013 và `ef=64` recall 0,9500 ở Phần B1) giúp loại bỏ lỗi RPC gặp phải ở `ef=64`, đạt **2313,7 QPS** với **`p99 = 16,73 ms`**, nằm gọn trong ngân sách `≤ 25 ms` (Phần A1).
3. **Mức `recall = 0,9403` đủ bảo toàn chất lượng chống gian lận (Phần B3):** Kết quả trên PaySim ở Phần B3 cho thấy khi đảm bảo `fill = 1,0` và `recall ≥ 0,90`, chỉ số nghiệp vụ `catch@1%` và `AUC` đã tiệm cận `exact` (chênh lệch dưới 0,8 điểm %), nên không cần hy sinh thông lượng để đẩy `ef` lên cao hơn.
4. **Đảm bảo độ tươi và tuân thủ xóa dưới tải ghi đồng thời (Phần B3d):** Dưới tải ghi +50 insert/s và xóa 4 khách hàng/s, hệ thống duy trì `write_ratio = 0,996`, độ trễ đồng bộ thấp (`insert_lag_p99_s = 0,116 s`, `erasure_lag_p99_s = 0,127 s`) và **`ghosts = 0`**, vừa giải quyết bài toán độ trôi theo tuần bằng cập nhật liên tục (Phần B3d) vừa đảm bảo dữ liệu đã xóa không còn xuất hiện trong kết quả tra cứu.
5. **Cách ly chi nhánh và quy hoạch năng lực (Phần A3 & C):** Trên thực nghiệm lọc chi nhánh ở Phần C, Qdrant đạt `fill = 1,000`, `recall = 0,9967–1,0000` và `p99 = 3,40–9,61 ms` với `foreign_rows = 0`; khi đưa lên production cần ép cứng filter `branch_id` tại tầng API Gateway/JWT (như đã phân tích ở Phần C5), và vì 1 replica `qd-int8` đã vượt mục tiêu 2 000 TPS (2313,7 QPS), chỉ cần triển khai **2 replica** theo nguyên tắc dự phòng $N+1$ là đáp ứng an toàn giờ cao điểm.

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

Lựa chọn (pgvector trong Postgres sẵn có / Qdrant tách riêng / kết hợp): **pgvector (`pg-hnsw`) trong Postgres sẵn có** (kết hợp `hnsw.iterative_scan = relaxed_order` và RLS). Phương án này đáp ứng đầy đủ ngân sách độ trễ và thông lượng giờ cao điểm, đồng thời tận dụng trực tiếp hạ tầng lưu trữ lõi, cơ chế bảo mật tầng cơ sở dữ liệu (RLS) và quy trình tuân thủ hiện hữu của ngân hàng mà không phát sinh thêm hệ thống thứ hai cần thẩm định và đồng bộ.

1. **Số đo** (p99, QPS tại recall ≥ 0,90, catch@1% ở cấu hình chọn, fill ở chi nhánh 1%): Tại ngưỡng `recall ≥ 0,90`, cấu hình `pg-hnsw` (`m=16, ef_construction=64`, `ef_search=20` trong `results/sweep.csv`) đạt **`3227,5 QPS`** (`conc=8`) với **`p99 = 6,38 ms`** (`recall = 0,9066`); khi nâng lên `ef_search=40` đạt **`2193,5 QPS`**, **`p99 = 8,92 ms`** (`recall = 0,9549`), đều nằm gọn trong ngân sách `≤ 25 ms (p99)` (triển khai 3 replica theo chuẩn $N+1$ gánh dư 2 000 TPS giờ cao điểm). Trên tập gian lận PaySim (`results/fraud.csv`, `hnsw`, `ef_search=20..40`), chỉ số nghiệp vụ **`catch@1% = 0,8699–0,8747`** (tiệm cận mức `exact` `0,8915` với `AUC = 0,9649–0,9710`). Tại chi nhánh nhỏ khoảng 1% (`results/branch.csv`, chi nhánh 18, 1,036%), chế độ `iterative-relaxed` đạt **`fill = 1,000`**, `recall = 0,9393` và `p99 = 9,55 ms`, khắc phục hoàn toàn lỗi trả thiếu `fill = 0,045` của `post-filter` thường.
2. **Cô lập chi nhánh** (cơ chế, đường rò đã kiểm thử, rủi ro còn lại): Hệ thống dùng **Row-Level Security (RLS)** kết hợp **`SET LOCAL app.branch_id`** trong từng transaction, bật `iterative-relaxed` (kèm `ORDER BY` ngoài) cho chi nhánh vừa/lớn và tự động chuyển sang `btree bitmap + sort` cho chi nhánh siêu nhỏ (< 1%, đạt `fill = 1,000`, `recall = 1,0000`). Thực nghiệm `leak` đã kiểm chứng và khóa 4 đường rò: (i) rò chéo qua connection pool khi dùng `SET` cấp session (lộ 17 605 dòng lạ, sửa bằng `SET LOCAL` và cơ chế fail-closed trả 0 dòng khi thiếu ngữ cảnh); (ii) View mặc định chạy quyền owner (lộ 178 136 dòng, sửa bằng `security_invoker=true`); (iii) Hàm `SECURITY DEFINER` (lộ 8/10 dòng top-$k$, dùng `SECURITY INVOKER`); (iv) Role `BYPASSRLS` (tách riêng cho `etl_job`). Rủi ro còn lại là lỗi thao tác của DBA hoặc lập trình viên khi tạo view/hàm mới hoặc cấp nhầm quyền `BYPASSRLS`, cần kiểm soát bằng bài test CI tự động quét `pg_class`, `pg_proc` và `pg_roles`.
3. **Dữ liệu nhạy cảm và quyền xoá** (dẫn đúng điều, khoản; cơ chế xoá theo `customer_id`; `erasure_lag_p99_s` so với thời hạn; VACUUM và optimizer; khi nào được giữ lại hồ sơ và vector nằm ở đâu): Theo **Nghị định 356/2025/NĐ-CP, Điều 4 khoản 1 điểm k**, lịch sử giao dịch và thông tin tài chính tại tổ chức tín dụng là **dữ liệu cá nhân nhạy cảm**, bắt buộc phân quyền hạn chế truy cập và bảo mật (**Điều 4 khoản 2**); embedding giao dịch của khách hàng vẫn có khả năng liên kết định danh nên chưa được coi là dữ liệu đã khử nhận dạng (**Luật 91/2025/QH15, Điều 2 khoản 1**). Khi nhận yêu cầu xoá (**Luật 91, Điều 4 khoản 1 điểm d & Điều 14 khoản 1**), hệ thống thực hiện xoá cứng theo `customer_id` trong giao dịch ACID; thực nghiệm tải ghi/xoá đồng thời cho thấy **`erasure_lag_p99_s = 0,127 s`** (và `0,103–0,122 s` khi kiểm thử `churn`) với **`ghosts = 0`**, nhanh hơn nhiều so với hạn phản hồi 02 ngày làm việc và hoàn tất trong **20 ngày** tại **Nghị định 356, Điều 5 khoản 4**. Sau lệnh xoá, cần chạy **`VACUUM` / `AUTOVACUUM`** định kỳ (tương đương tác vụ hợp nhất của **optimizer** trên Qdrant) để xoá sạch bản ghi chết chống khôi phục trái phép (**Luật 91, Điều 14 khoản 3**) và chống phân mảnh chỉ mục. Trường hợp cần lưu trữ phục vụ phòng, chống tội phạm/gian lận hoặc theo luật chuyên ngành ngân hàng, ngân hàng được giữ lại dữ liệu và thông báo cho khách hàng (**Luật 91, Điều 14 khoản 2, khoản 5 & Điều 19 khoản 1 điểm b**); kiến trúc tách riêng **hồ sơ giao dịch gốc** lưu ở kho lưu trữ tuân thủ hạn chế truy cập, còn **bộ nhớ vector tra cứu trực tuyến** chỉ giữ cửa sổ trượt ngắn hạn và xoá ngay khi hết mục đích xử lý.
4. **Vận hành theo TT 09/2020** (cấp độ hệ thống, loại thông tin và mã hoá khi lưu, sao lưu và khôi phục, log, tài khoản dịch vụ; thêm một hệ thống thì phải làm thêm gì): Luồng phê duyệt giao dịch 24/7 thuộc hệ thống **Cấp độ 3** (**Thông tư 09/2020/TT-NHNN, Điều 5 khoản 4 điểm c**), hoặc **Cấp độ 4** nếu phục vụ từ 10 triệu khách hàng trở lên (**Điều 5 khoản 5 điểm b**). Vector giao dịch được phân loại là **Thông tin cá nhân** và **Thông tin bí mật** nội bộ (**Điều 4 khoản 3, 4**), bắt buộc mã hoá trên đường truyền và mã hoá khi lưu trữ (**Điều 8 khoản 3**, như TDE/mã hoá đĩa và bản sao lưu) kèm kiểm soát chống thất thoát dữ liệu (**Điều 8 khoản 4**). Hệ thống phải sao lưu tự động trong **24 giờ**, đưa bản sao lưu ra địa điểm dự phòng chậm nhất ngày làm việc kế tiếp, diễn tập khôi phục mỗi năm 1 lần (**Điều 22**) với RTO dự phòng thảm hoạ **≤ 4 giờ** (**Điều 49–52**); ghi log tập trung đồng bộ thời gian lưu trực tuyến **≥ 3 tháng** và sao lưu **≥ 1 năm**, cấm quản trị viên sửa/xoá log của chính mình (**Điều 26**); tách biệt môi trường production với dev/test (**Điều 20 khoản 3**) và quản lý tài khoản dịch vụ gắn cá nhân chịu trách nhiệm, phân quyền tối thiểu `NOBYPASSRLS` (**Điều 28, 30**). Nếu chọn Qdrant tách riêng, ngân hàng phải thẩm định thiết kế an toàn và kiểm thử bảo mật độc lập cho hệ thống mới (**Điều 37, 42**), dựng pipeline đồng bộ toàn vẹn hai nơi, tự xây cơ chế ép filter chi nhánh và bổ sung hạ tầng sao lưu, DR, SIEM log riêng.
5. **Rollback** (cách quay lại và thời gian): Áp dụng cơ chế chuyển mạch qua Feature Flag ở dịch vụ quyết định rủi ro: khi p99 vượt ngưỡng 25 ms hoặc phát sinh lỗi dữ liệu, tắt cờ `vector_lookup_enabled` để luồng phê duyệt quay ngay về bộ luật nghiệp vụ và mô hình chấm điểm giao dịch đơn lẻ sẵn có trong **< 1 phút**; nếu cần khôi phục cấu trúc chỉ mục hoặc schema cơ sở dữ liệu theo kế hoạch dự phòng thay đổi (**Thông tư 09/2020, Điều 41**), thời gian hoàn tất là **≤ 15–30 phút**.
6. **Giới hạn của bằng chứng**: Số đo thực nghiệm mới thực hiện trên quy mô **70 119–180 000 dòng** (chưa kiểm chứng tải ghi/xoá và chi phí `VACUUM` ở quy mô 10–100 triệu giao dịch), tập PaySim mang tính tĩnh chưa phản ánh đầy đủ độ trôi hành vi gian lận theo tuần trong thực tế, chưa kiểm thử kịch bản sự cố mất node giữa giờ cao điểm, và cần rà soát hiệu lực các văn bản sửa đổi sau năm 2020 của Thông tư 09/2020/TT-NHNN trước khi phê duyệt triển khai chính thức.

## Ghi chú dùng AI

Công cụ đã dùng, dùng vào việc gì, phần nào bạn tự kiểm lại bằng số đo: Đã sử dụng trợ lý AI (Gemini) để tổng hợp log thực nghiệm từ các tệp CSV/JSON, tính toán đối chiếu định luật Little ($L = X \cdot R$), độ lệch chuẩn QPS lặp lại, tỷ lệ `fill` kỳ vọng, cũng như rà soát điều khoản pháp lý từ `docs/LEGAL_NOTES.md` để cấu trúc nội dung các phần báo cáo và memo. Toàn bộ lệnh benchmark (`ramp`, `sweep`, `fraud`, `branch`, `leak`, `churn`, `race`) đều do tôi trực tiếp chạy trên môi trường thực nghiệm và tự đối chiếu lại từng con số (`QPS`, `p50`/`p99`, `recall`, `catch@1%`, `fill`, `foreign_rows`, `erasure_lag_p99_s`, `ghosts`) với kết quả xuất ra trong thư mục `results/` và văn bản gốc `docs/LEGAL_NOTES.md`.