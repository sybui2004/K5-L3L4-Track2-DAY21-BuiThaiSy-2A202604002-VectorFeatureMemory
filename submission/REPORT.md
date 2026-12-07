# Báo cáo Lab 21 · Tra giao dịch tương tự trong luồng phê duyệt thẻ

Bùi Thái Sỹ · MSSV 2A202604002 · Mã học viên `hv2A202604002`

Máy đo chạy Ubuntu 24.04 trên Intel Xeon E5-2680 v4 @ 2.40GHz, với 8 CPU và RAM 15 GiB theo `free -g`. Bài đo dùng `compose.yaml`, cấp 4 CPU cho mỗi engine. [Cấu hình Compose](../compose.yaml)

## Phần A · Ngân sách SLO

**A1.** Phân bổ đề xuất cho một giao dịch, đơn vị ms. Đây là ngân sách thiết kế cho luồng 100 ms. [Đề bài A1](../docs/LAB.md)

| Bước | Ngân sách | Cơ sở phân bổ |
|---|---:|---|
| Nhận yêu cầu và trả kết quả qua mạng | 20 | Hai chiều truyền và hàng đợi ở cổng |
| Xác thực, lấy thuộc tính thẻ | 15 | Đọc trạng thái tài khoản trước khi chấm điểm |
| Tra vector | 25 | Giới hạn p99 cho bước tìm giao dịch tương tự |
| Chạy mô hình và luật phê duyệt | 25 | Tổng hợp đặc trưng, kiểm hạn mức và ra quyết định |
| Ghi quyết định và nhật ký | 10 | Lưu dấu vết trước khi trả lời |
| Dự phòng | 5 | Hấp thụ dao động giữa các bước |

Trung bình có thể che các lần chờ dài khi tải tăng. Ở 32 client, trung bình vẫn là 15,65 ms trong khi p99 đã lên 33,21 ms. Cần theo dõi cả p99 đầu cuối vì các bước có thể chậm ở những giao dịch khác nhau. [Ramp, conc=32](../results/ramp.csv)

**A2.** Exact trên PaySim ở một client có p50 **17,54 ms**, p99 **22,431 ms**, còn 2,569 ms trong ngân sách. Exact đạt SLO ở khoảng 70.000 dòng với một client. Khi nhiều client cùng quét, tranh CPU, băng thông bộ nhớ và thời gian xếp hàng có thể đẩy p99 vượt 25 ms. Chưa có ramp exact trên PaySim để xác định mức đồng thời còn đạt SLO. Ở một client, nếu thời gian quét tỉ lệ với số dòng trên cùng máy, điểm chạm ngân sách là 70.000 × 25 / 22,431 ≈ **78.000 dòng**. Đây là mốc để thử ANN hoặc thu hẹp tập quét. Ngưỡng thực tế phụ thuộc cache và tải đồng thời. [Fraud, index=none](../results/fraud.csv) · [Quy mô PaySim, mục A2](../docs/LAB.md)

**A3.** Đầu gối ở khoảng 4–8 client. Từ 4 lên 8, QPS tăng từ 1.868,1 lên 2.260,7 và CPU đạt 3,96 lõi. Lên 16, QPS giảm còn 2.230,3 trong khi p99 tăng từ 5,98 lên 17,35 ms. Định luật Little cho 2.260,7 × 0,00354 ≈ 8,00 yêu cầu đang xử lý. Cột L theo toàn dải là 1,00 / 2,00 / 4,00 / 8,00 / 16,01 / 32,02 / 64,07, sát số client tương ứng. Nếu mỗi giao dịch tra một lần, tải đọc như lab và chia đều, tối thiểu cần ⌈2.000 / 2.260,7⌉ = **1 replica**. Muốn chịu mất một replica ở giờ cao điểm thì cần **2**. [Ramp, ef_search=40](../results/ramp.csv) · [Đồ thị tải](../results/ramp.png)

## Phần B · Chỉ mục và đánh đổi

**B1.** Bảng lấy tham số tìm kiếm nhỏ nhất đã đo đạt recall ≥ 0,90 tại 8 client. Dung lượng Postgres là chỉ mục, Qdrant là dung lượng đĩa của engine. RAM là số đo ở lượt build tương ứng. Hai dòng pg-hnsw và qd-int8 lấy từ lượt sau khi tắt CloudBeaver, lần lượt lúc 09:05:01 và 09:07:02. [Sweep, tra theo engine, tham số và build_s](../results/sweep.csv) · [Trạng thái build cuối](../results/state.json)

| Engine | --opt | Build (s) | Dung lượng (MB) | RAM (MB) | --set | Recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| pg-hnsw | mặc định | 120,5 | 371,1 | 929,1 | ef_search=20 | 0,9035 | 3.379,0 |
| pg-vchordrq | mặc định | 18,1 | 394,4 | 894,8 | probes=10 | 0,9087 | 1.862,0 |
| pg-halfvec | mặc định | 107,6 | 185,6 | 965,6 | ef_search=20 | 0,9010 | 3.332,5 |
| qd-int8 | mặc định | 15,0 | 755,0 | 300,4 | ef=32 | 0,9048 | 3.542,4 |

Thời gian build HNSW gấp 6,66 lần VectorChord (120,5 / 18,1). VectorChord được đo ở lượt trước lúc 08:50:33, nên phép so sánh này còn chịu ảnh hưởng của khác biệt giữa các lượt. Để vượt ngưỡng recall, nó phải dò thêm cụm, khiến QPS tại điểm chọn thấp hơn khoảng 45%. Halfvec giảm 185,5 MB, gần 50% dung lượng chỉ mục. Vector ngắn hơn giúp cache chứa nhiều ứng viên hơn. Lợi ích phụ thuộc mức dò: ở ef_search=160, halfvec đạt 880,1 QPS so với 760,1 của float32, còn ở ef_search=20 float32 nhanh hơn. [Sweep, các dòng pg tương ứng](../results/sweep.csv)

![Đường đánh đổi giữa recall và QPS trên Cohere](../results/pareto.png)

**B2.** Trên cùng index pg-hnsw, ef_search=40, ba lượt đạt 2.257,9 / 2.293,5 / 2.248,8 QPS, recall cùng bằng 0,9544. Biên độ QPS bằng 1,97% trung bình. Qua hai build pg-hnsw, ef_search=20, QPS giảm từ 3.458,5 xuống 3.379,0 (2,30% so với lượt đầu), recall từ 0,9049 xuống 0,9035. Với qd-int8, ef=32, recall tăng từ 0,9007 lên 0,9048. CloudBeaver còn bật ở lượt build đầu nên chưa tách được ảnh hưởng của tải nền và việc dựng lại index. Chênh lệch trên 2% vẫn có thể nằm trong dao động giữa các lượt. Để kết luận, cần lặp nhiều build độc lập dưới cùng điều kiện tải và ước lượng khoảng tin cậy cho chênh lệch QPS. [Sweep, 08:46:22–08:49:20 và 09:05:01–09:07:02](../results/sweep.csv)

**B3.** Các điểm PaySim dùng k=10. Bảng chọn lượt build đầu cho mỗi cấu hình, các lần build lại được so sánh bên dưới. [Fraud, cột index/build/setting](../results/fraud.csv)

| Index | Tham số | Recall@10 | Fill | Catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| Exact | none | 1,0000 | 1,0000 | 0,8915 | 0,9796 | 22,431 |
| HNSW | m=16, ef=5 | 0,4911 | 0,5006 | 0,8873 | 0,9659 | 0,688 |
| HNSW | m=16, ef=20 | 0,9822 | 1,0000 | 0,8836 | 0,9786 | 0,846 |
| HNSW | m=4, ef=40 | 0,8422 | 1,0000 | 0,8856 | 0,9780 | 0,675 |
| IVFFlat | lists=265, probes=1 | 0,8794 | 0,9997 | 0,8926 | 0,9773 | 0,859 |
| IVFFlat | lists=265, probes=4 | 0,9986 | 1,0000 | 0,8915 | 0,9796 | 1,719 |

**B3a.** Với ef=5, HNSW chỉ giữ khoảng năm ứng viên cho mười vị trí. IVFFlat dò một cụm đôi khi cũng thiếu hàng. SQL có thể trả thành công một danh sách ngắn. Cần đo tỉ lệ yêu cầu trả thiếu k và phân bố fill theo chi nhánh, bên cạnh tỉ lệ lỗi. [Fraud, ef=5 và probes=1](../results/fraud.csv)

**B3b.** So với exact, ở lượt đầu m=16, ef=5 làm recall giảm 50,89 điểm phần trăm, catch giảm 0,42 điểm. Với m=4, ef=40, đồ thị thưa hơn vẫn trả đủ k, recall giảm 15,78 điểm và catch giảm 0,59 điểm. Điểm gian lận đặt trọng số lớn lên láng giềng gần: thay một hàng xa bằng hàng cùng nhãn ít ảnh hưởng quyết định. Nhưng qua ba build, catch ở m=16, ef=5 dao động 0,7377–0,8873, còn m=4, ef=40 đạt 0,8856–0,8871. Cần đặt ngưỡng cho cả recall và catch ở cùng FPR, rồi kiểm lại sau mỗi build. [Fraud, các lượt HNSW](../results/fraud.csv) · [Hàm knn_fraud_score](../vlab/bank.py)

**B3c–d.** IVFFlat dò bốn cụm giữ catch ngang exact và hạ p99 từ 22,431 xuống 1,719 ms. Ở 100 triệu dòng, phép ngoại suy A2 cho khoảng 32 giây mỗi lượt quét. Khi đó cần thu hẹp ứng viên trước khi tính khoảng cách. Tỉ lệ gian lận PaySim tăng theo tuần. Nếu hành vi mới chưa có trong bộ nhớ, catch có thể giảm ngay cả khi tìm đúng láng giềng cũ. Cần đo catch theo tuần khi có nhãn và giám sát độ trễ đưa giao dịch vào chỉ mục. Race đặt ngưỡng insert lag p99 là 2 s, còn fraud.csv chỉ có catch gộp. [Fraud, exact và probes=4](../results/fraud.csv) · [Đề bài B3d](../docs/LAB.md) · [Race, slo](../results/race-hv2A202604002-qd-int8-20261207-114736.json)

## Phần C · Lọc theo chi nhánh và RLS

Mỗi ô ghi **fill / recall / p99 (ms)** ở lượt đầu, k=10, ef=40. Cả 21 phép đo đều có `foreign_rows=0`. Cột cuối ghi plan theo thứ tự ba chi nhánh: H là HNSW index scan, B là btree bitmap + sort, F là Qdrant filtered HNSW, P là Qdrant payload-index scan exact. [Branch, dòng 2–22](../results/branch.csv)

| Chế độ | CN 1 (9,78%) | CN 18 (1,04%) | CN 95 (0,20%) | Plan |
|---|---|---|---|---|
| post-filter | 0,391 / 0,3867 / 1,071 | 0,046 / 0,0457 / 0,902 | 1 / 1 / 1,203 | H/H/B |
| iterative-strict | 1 / 0,9733 / 1,660 | 1 / 0,9393 / 9,360 | 1 / 1 / 1,207 | H/H/B |
| iterative-relaxed | 1 / 0,9737 / 1,783 | 1 / 0,9627 / 8,377 | 1 / 1 / 1,066 | H/H/B |
| exact-btree | 1 / 1 / 14,292 | 1 / 1 / 2,699 | 1 / 1 / 1,399 | B/B/B |
| rls | 0,391 / 0,3867 / 1,964 | 0,046 / 0,0457 / 1,963 | 1 / 1 / 1,994 | H/H/B |
| rls-iterative | 1 / 0,9733 / 2,725 | 1 / 0,9393 / 10,642 | 1 / 1 / 2,612 | H/H/B |
| qdrant | 1 / 0,9967 / 3,559 | 1 / 1 / 3,337 | 1 / 1 / 2,325 | F/P/P |

**C1.** Nếu ứng viên phân bố đều, ở CN 1 kỳ vọng 40 × 0,0978 = 3,912 hàng, tức fill 0,3912. Ở CN 18 kỳ vọng 0,416 hàng, fill 0,0416, gần số đo 0,046. Với post-filter hoặc RLS thông thường ở CN 18, giao dịch viên yêu cầu 10 giao dịch tương tự nhưng thường thấy danh sách trống, đôi khi chỉ vài dòng của chi nhánh mình (trung bình 10 × 0,046 = 0,46 dòng). Màn hình trống dễ khiến họ tưởng chi nhánh chưa có giao dịch tương tự, dù exact-btree trả đủ 10 dòng.

**C2.** Ở CN 95 planner lọc bằng btree rồi tính khoảng cách trên toàn chi nhánh nên fill và recall đều bằng 1. Với phân bố đã đo, chọn lọc trước và exact cho chi nhánh khoảng 1% trở xuống. Ở nhóm gần 10%, exact mất 14,292 ms, nên dùng RLS cùng iterative scan để giữ đủ hàng ở 2,725 ms. Đo lại điểm chuyển khi số hàng mỗi chi nhánh tăng. [Branch, lượt đầu](../results/branch.csv)

**C3.** Strict giữ thứ tự khoảng cách trong khi mở rộng tìm kiếm. Relaxed cho phép kết quả ra lệch thứ tự. Ở CN 18, relaxed đạt recall 0,9627 so với 0,9393 của strict, cả hai đều đủ k. Nếu bỏ bước sắp xếp ngoài, một giao dịch xa hơn có thể đứng đầu màn hình dù trong kết quả đã có giao dịch gần hơn. Nếu ứng dụng chỉ lấy dòng đầu, nó có thể chọn sai giao dịch tham chiếu. Cần sắp tập ứng viên theo khoảng cách tăng dần ở truy vấn ngoài trước khi hiển thị hoặc lấy top-1. [Branch, CN 18](../results/branch.csv)

**C4.** Kết quả dưới đây đọc theo danh tính chi nhánh của yêu cầu. Một phép thử phát hiện rò đúng như dự kiến cũng được lab đánh dấu pass. [Leak, tám mục probe](../results/leak-20261207-090913.json)

| Phép thử | Thấy | Khác chi nhánh | Ý nghĩa và kiểm thử CI |
|---|---:|---:|---|
| Analyst, ngữ cảnh theo transaction | 1.864 | 0 | Kiểm đúng tập hàng của chi nhánh |
| Analyst, thiếu ngữ cảnh | 0 | 0 | Yêu cầu thiếu danh tính phải trả rỗng |
| Tái dùng kết nối còn ngữ cảnh session | 17.605 | 17.605 | Đặt ngữ cảnh theo transaction. CI luân phiên hai chi nhánh trên cùng kết nối, kể cả sau rollback |
| View quyền chủ sở hữu | 180.000 | 178.136 | Bắt buộc view ứng dụng dùng quyền người gọi. CI so tập hàng qua view với policy |
| View quyền người gọi | 1.864 | 0 | Kiểm cả số hàng hợp lệ và số hàng lạ |
| Hàm top-k quyền chủ sở hữu | 10 | 8 | Dùng quyền người gọi. CI gọi hàm bằng role ứng dụng và kiểm chi nhánh từng hàng |
| Hàm top-k quyền người gọi | 2 | 0 | Đạt cô lập nhưng thiếu hàng, cần kiểm fill riêng |
| Role ETL đặc quyền | 180.000 | 178.136 | Tách tài khoản ETL. CI kiểm danh sách role đặc quyền và quyền kế thừa của ứng dụng |

**C5.** Với Qdrant, chỉ dịch vụ truy vấn được giữ thông tin xác thực. Dịch vụ lấy branch_id từ danh tính đã xác thực, bắt buộc bộ lọc trên mọi đường đọc và từ chối yêu cầu thiếu ngữ cảnh. Lập payload index trước khi nạp. CN 18 và 95 có 1.864 và 358 điểm khớp nên quét exact, CN 1 có 17.605 điểm nên dùng filtered HNSW, với ngưỡng khoảng 2.560 vector của lab. Giống luật ở C2, Qdrant chọn cách tìm theo quy mô tập còn lại sau lọc: tập nhỏ thì tính khoảng cách cho mọi hàng, tập lớn thì duyệt đồ thị để giảm số phép tính. Mốc 1% ở C2 là kinh nghiệm trên phân bố đã đo. Với Qdrant, cùng tỉ lệ đó vẫn có thể vượt `full_scan_threshold` khi kho dữ liệu tăng. Chi phí gồm duy trì payload index khi ghi, quản lý khóa và kiểm thử mọi đường truy cập trực tiếp. [Branch, mode=qdrant, cột plan](../results/branch.csv)

## Phần D · Cuộc đua giờ cao điểm

Lượt tốt nhất của `hv2A202604002` dùng **qd-int8**, build mặc định, **ef=64**. Ở 16 client trong 60 s, lượt này đạt **3.151,8 QPS**, p99 **10,47 ms**, recall sau churn **0,9521**, không có lỗi hoặc ghost. **insert_lag_p99_s = 0,104**, **erasure_lag_p99_s = 0,088**, **write_ratio = 0,996**. Cả sáu điều kiện đều đạt. [Leaderboard, dòng 2](../results/leaderboard.csv) · [Race, load/writes/checks](../results/race-hv2A202604002-qd-int8-20261207-114736.json)

1. B1 cho recall 0,9048 ở qd-int8 ef=32, còn ba lượt churn ở ef=64 đạt 0,9517 / 0,9507 / 0,9525, giữ biên ít nhất 5,07 điểm phần trăm trên ngưỡng 0,90. [Sweep, 09:07:02](../results/sweep.csv) · [Churn 09:53](../results/churn-qd-int8-20261207-095307.json) · [10:50](../results/churn-qd-int8-20261207-105011.json) · [10:51](../results/churn-qd-int8-20261207-105130.json)
2. Với 16 client và tải ghi, xoá đồng thời, qd-int8 ef=64 đạt 3.147,1–3.267,9 QPS ở ba lượt churn trên và 3.151,8 QPS ở race, vượt nhu cầu 2.000 lượt tra/s của A3 nếu mỗi giao dịch tra một lần. [Race, load](../results/race-hv2A202604002-qd-int8-20261207-114736.json)
3. Ở các điểm đạt recall mục tiêu trong B1, pg-hnsw và pg-halfvec (ef_search=20) có insert lag p99 lần lượt 19,898 và 15,304 s khi churn, vượt ngưỡng 2 s, còn pg-vchordrq (probes=10) giữ lag 0,097 s nhưng chỉ đạt 1.746,6 QPS ở 16 client. [Sweep B1](../results/sweep.csv) · [HNSW](../results/churn-pg-hnsw-20261207-092744.json) · [Halfvec](../results/churn-pg-halfvec-20261207-091819.json) · [VectorChord](../results/churn-pg-vchordrq-20261207-091955.json)
4. Nhánh 1,04% đạt fill 1 với Qdrant trong phép đo lọc riêng, nên khi triển khai cần giữ bộ lọc và tiếp tục đo fill dưới tải ghi. [Branch, CN 18, mode=qdrant](../results/branch.csv)
5. PaySim có cấu hình recall 0,4911 nhưng catch 0,8873, vì vậy recall đạt trong race vẫn cần được bổ sung bằng kiểm định catch trên dữ liệu có nhãn. [Fraud, HNSW 08:51:56](../results/fraud.csv)

## Phần E · Memo gửi hội đồng rủi ro

**Quyết định.** Thí điểm Qdrant `qd-int8, ef=64` cho tra cứu, giữ Postgres làm nguồn giao dịch. Qdrant đạt 3.151,8 QPS, p99 đọc 10,47 ms, recall 0,9521 và insert lag p99 0,104 s. Postgres HNSW ef_search=20 đạt 3.017 QPS nhưng insert lag p99 19,898 s vượt ngưỡng 2 s. Catch@1% trên PaySim là 0,8836 cho Postgres. Qdrant cần đo chỉ số này trước triển khai. [Race Qdrant](../results/race-hv2A202604002-qd-int8-20261207-114736.json) · [Churn Postgres](../results/churn-pg-hnsw-20261207-092744.json) · [Fraud, 08:52:07](../results/fraud.csv)

**Cô lập.** Áp RLS tại Postgres và tách quyền ETL (phép thử thấy 178.136 dòng ngoài chi nhánh). Chỉ dịch vụ tra cứu giữ khoá Qdrant và buộc lọc theo chi nhánh đã xác thực. CN 18 (1,04%) đạt fill 1, không có dòng lạ. Cần kiểm cả trường hợp thiếu ngữ cảnh và truy cập trực tiếp. [Leak, ETL](../results/leak-20261207-090913.json) · [Branch, Qdrant](../results/branch.csv)

**Quyền xoá.** Vector gắn customer_id với lịch sử giao dịch là dữ liệu nhạy cảm, phải hạn chế truy cập (NĐ 356, Điều 4 khoản 1 điểm k, khoản 2). Xác minh yêu cầu, xoá vector theo customer_id và đối soát các bản sao. Chỉ cách ly hồ sơ bắt buộc lưu khi có căn cứ theo Luật 91, Điều 14 khoản 2 và Điều 19. Thông báo lý do nếu chưa thể xoá. Erasure lag p99 trên engine là 19,779 s ở Postgres và 0,088 s ở Qdrant. Với toàn yêu cầu, phản hồi trong 2 ngày làm việc, thực hiện trong 20 ngày (30 ngày nếu cần bên xử lý hoặc bên thứ ba), gia hạn có lý do một lần tối đa 20 ngày (NĐ 356, Điều 5 khoản 4). VACUUM và optimizer dọn dữ liệu cũ nhưng chưa đủ ngăn khôi phục trái phép theo Điều 14 khoản 3 Luật 91. Mã hoá bản sao, hạn chế và ghi log quyền phục hồi. Khi thử khôi phục, áp lại danh sách xoá và kiểm tra vector đã biến mất trước khi mở truy vấn. [Luật 91, Điều 4 và 14](https://vanban.chinhphu.vn/?docid=214590&pageid=27160) · [NĐ 356](https://vanban.chinhphu.vn/?classid=0&docid=216387&pageid=27160)

**Vận hành.** Theo TT 09, Điều 5, đề xuất cấp độ 3 cho luồng thẻ 24/7, xét cấp độ 4 từ 10 triệu khách hàng và lấy cấp cao nhất của các thành phần. Lịch sử giao dịch là thông tin cá nhân (Điều 4 khoản 3). Vì vector tiết lộ hành vi khách hàng, đề xuất hạn chế tiếp cận bằng quy định nội bộ và xếp kho vào loại **thông tin bí mật** (Điều 4 khoản 4). Điều 8 khoản 3 yêu cầu mã hoá hoặc có biện pháp bảo vệ khi tạo lập, trao đổi, lưu trữ. Chọn mã hoá kho, đường truyền và bản sao. Cả hai hệ thống phải tách production, sao lưu trong 24 giờ, chuyển bản sao ra ngoài chậm nhất ngày làm việc kế tiếp, thử phục hồi hằng năm (Điều 20, 22). Lưu log truy cập, lỗi và hiệu năng tập trung 3 tháng, sao lưu 1 năm. Giao mỗi tài khoản dịch vụ cho một người chịu trách nhiệm, cấp quyền tối thiểu (Điều 26, 28, 30). [TT 09/2020](https://thuvienphapluat.vn/van-ban/Tien-te-Ngan-hang/Thong-tu-09-2020-TT-NHNN-an-toan-he-thong-thong-tin-trong-hoat-dong-ngan-hang-455885.aspx) · [TT 50/2024, Điều 22 khoản 1 và 6: bãi bỏ Điều 25 TT 09 từ 01/01/2025](https://congbao.chinhphu.vn/tai-ve-van-ban-so-50-2024-tt-nhnn-43225-52827#page=24)

**Rollback và giới hạn.** Nếu p99 vượt ngưỡng hoặc xuất hiện dòng lạ, tắt tra vector bằng cờ cấu hình, quay về bộ luật phê duyệt cũ và đối soát log. Mục tiêu 5 phút cần diễn tập. PaySim mô phỏng, Cohere đo độ khó tra cứu, client dùng chung host với engine. Race 60 s chưa đo đồng bộ và xoá đầu cuối qua hai kho dưới tải có lọc chi nhánh. [Race, slo.duration](../results/race-hv2A202604002-qd-int8-20261207-114736.json)

## Ghi chú dùng AI

Dùng Claude Code
Việc AI làm: dựng môi trường (venv, Docker, tải dữ liệu), chạy các lệnh `lab.py` cho Phần A–D gồm `churn` và lượt `race` sau khi tôi chọn cấu hình và xác nhận, tóm tắt số đo từ `results/`, giải thích khái niệm (định luật Little, HNSW/IVF, RLS, iterative scan), và rà REPORT để đối chiếu số với `results/` và chỉ ra câu chưa trả lời. AI không chọn cấu hình race và không viết câu trả lời A–E. Tôi kiểm lại bằng cách chạy lại để double check.
