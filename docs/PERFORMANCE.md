# Hiệu năng — ghi chú & cách đo lại

Tài liệu này tóm tắt những gì đã biết về hiệu năng của hệ thống, dẫn
chứng bằng số đo thật, để trả lời nhanh khi bị hỏi "hiệu năng thế nào"
hoặc "có đo chưa". Thiết kế và lý do đằng sau các con số (đơn luồng + K
nguồn, RWND, nhiều kênh) được giải thích ở `docs/DESIGN_QA.md`; tài liệu
này chỉ gom lại phần "đo được gì, bằng cách nào".

## 1. Công cụ đo

```sh
tools/bench.sh [SIZE_MB]     # so sánh --streams 1/2/4/8 trên localhost, mặc định 20 MB
```

Không cần sudo. Dùng lại các hàm `start_peer`/`peer_cmd`/`wait_for_line`
của `tests/lib.sh` (cùng cơ chế mà `make test` dùng hàng trăm lần một
cách ổn định) thay vì tự viết lại — bản đầu tiên tự viết lại bằng tay đã
dính một bug chỉ của riêng script đo (không liên quan gì tới
tracker/peer thật): khởi động nhiều `bin/peer` liên tiếp trong cùng một
lần gọi script, theo một cách lồng tiến trình nền cụ thể, thỉnh thoảng
làm vài tiến trình bị treo ở bước kết nối ban đầu. Bài học: khi cần một
harness đo mới, nên dựng trên `tests/lib.sh` đã có sẵn và đã được kiểm
chứng, thay vì viết lại từ đầu.

Với kịch bản "K người tải đồng thời từ 1 nguồn" (giới hạn
`SESSIONS_PER_SOURCE`), dùng thẳng test đã có:

```sh
bash tests/e2e_catalog.sh   # có kịch bản "busy_limit": 10 tải cùng lúc từ 1 nguồn
```

## 2. Kết quả đo trên localhost (WSL2, máy phát triển)

### 2.1. So sánh `--streams` (1 người tải, 1 nguồn)

Chạy `tools/bench.sh 20` (file 20 MB, mỗi giá trị đo 3 lần lấy trung vị):

| streams | Thời gian (s) | MB/s |
|---|---|---|
| 1 | 0.553 | 36.2 |
| 2 | 0.559 | 35.8 |
| 4 | 0.558 | 35.8 |
| 8 | 0.557 | 35.9 |

**Kết luận: trên localhost, số kênh song song (và RWND co giãn) không
tạo khác biệt đáng kể, thậm chí hơi chậm hơn một chút (overhead mở thêm
kết nối).** Đây đúng như dự đoán theo thiết kế (xem `docs/DESIGN_QA.md`
phần RWND): lợi ích của cửa sổ lớn hơn/nhiều kênh chỉ xuất hiện khi RTT
đáng kể (số chunk cần để "lấp đầy đường truyền" > W). Trên `lo`
(loopback), RTT ~ 0 nên W = 8 (128 KB) đã đủ để bão hoà băng thông sẵn
có; việc đổi `--streams` chỉ cộng thêm chi phí bắt tay TCP mà không có
RTT để bù lại. Để thấy được lợi ích thật của RWND/nhiều kênh cần đo qua
mạng có độ trễ thật (`tests/netem.sh`, vẫn cần `sudo`, chưa chạy được
trong môi trường này — xem mục 5 bên dưới).

Thông lượng tuyệt đối trên localhost (~36 MB/s) thấp hơn băng thông
loopback lý thuyết của máy (có thể hàng GB/s) vì nút thắt không phải là
mạng mà là CPU: mỗi chunk 16 KB phải qua tính CRC32 (ở nguồn và ở người
nhận), `pwrite()` đồng bộ, và chuyển tiếp qua một tiến trình Tracker
đơn luồng ở giữa.

### 2.2. K người tải đồng thời từ 1 nguồn

Đo trên localhost, máy 16 core. Peer (bên chia sẻ) cũng chỉ một luồng
như Tracker, nên đọc đĩa + tính CRC32 (và mã hoá nếu dùng `--key`, xem
mục 2.3 `docs/HUONG_DAN_SU_DUNG.md`) cho *tất cả* phiên đang gửi đều
chạy tuần tự trên cùng một luồng đó:

| | 1 người tải | 10 người tải cùng lúc (K=10) |
|---|---|---|
| File 20 MB | 0,52 s, ~38 MB/s | 2,6 s, ~77 MB/s gộp (≈2×, không phải ≈10×) |
| File 1 GB | 30,6 s, ~35 MB/s | 142,8 s, ~75 MB/s gộp (≈2,1×) |
| CPU tiến trình nguồn | thấp | tăng dần và **bão hoà gần 100% một nhân** (đo được với file 1 GB) |
| Tính đúng dữ liệu | OK | OK ở cả hai cỡ file, toàn bộ bản tải về khớp SHA-256 với bản gốc |

Tỷ lệ chậm lại (~2×) giống hệt nhau dù file nhỏ (20 MB) hay lớn gấp 50
lần (1 GB), và CPU nguồn đo được tiến thẳng lên gần bão hoà một nhân khi
thử với file 1 GB — hai điều này cùng xác nhận đây là giới hạn ổn định
do kiến trúc, không phải nhiễu đo đạc. Tăng `SESSIONS_PER_SOURCE` lên 10
đúng về giao thức (Tracker cho vào đủ 10 phiên, dữ liệu vẫn toàn vẹn)
nhưng **không giúp tổng tốc độ nhanh gấp 10 lần**, vì nút thắt không nằm
ở Tracker (vẫn chỉ relay byte thô, RAM thấp) mà ở chính một luồng CPU
của peer nguồn, bị 10 phiên chia nhau. Đây là giới hạn kiến trúc đã
biết (đơn luồng cho cả Tracker lẫn Peer — xem `docs/DESIGN_QA.md`),
không phải lỗi; sửa cần đổi cách peer đọc đĩa/gửi (đa luồng hoặc async
I/O), rủi ro cao hơn lợi ích ở quy mô bài tập này.

### 2.3. Bộ nhớ Tracker

Sau khi chuyển tiếp khoảng 70 MB qua nhiều phiên (có lúc 2 phiên 20 MB
chạy song song), Tracker chỉ dùng tối đa khoảng 2,4 MB RAM — khớp với
thiết kế: Tracker chỉ relay byte thô qua buffer nhận/hàng đợi gửi, không
giữ file, và cửa sổ gửi W giới hạn lượng dữ liệu tồn lại mỗi phiên. Tự
động hoá một phần qua `tests/e2e_join.sh` (`tracker_rss_stable`: RSS
không tăng quá 2 MB sau nhiều JOIN/QUIT) và `tests/e2e_transfer.sh`
(`tracker_rss_after_transfers`: RSS không tăng quá 8 MB sau các lượt
truyền file) trong `make test`.

## 3. Những điểm đã rà soát, không phải nút thắt

- **CRC32** (`common/crc32.c`): đã dùng bảng tra cứu 256 phần tử (1 byte
  mỗi vòng lặp), không phải tính từng bit — đủ nhanh, không cần đổi.
- **Catalog/session tra cứu tuyến tính** (`tracker/catalog.c`,
  `tracker/handlers.c`): duyệt O(n) trên tối đa 512 kết nối / 4096 file —
  đã có ghi chú trong code rằng ở quy mô bài tập việc này đủ nhanh, đổi
  sang hash table chỉ có lợi nếu quy mô lớn hơn nhiều (giới hạn đã biết,
  không phải thiếu sót chưa nhận ra).
- **`common/frame.c` `recvbuf_extract`**: trước đây có lỗi `memmove`
  chồng vùng nhớ (đã sửa, xem `NOTES.md`) — không phải vấn đề hiệu năng
  mà là lỗi đúng/sai dữ liệu; nhắc lại ở đây vì nó từng nằm trên đúng
  đường dẫn nóng (hot path) của mọi chunk.

## 4. Điểm có chi phí nhận biết được nhưng là lựa chọn có chủ đích

- **Mã hoá `--key`** (`common/cipher.c`): sinh keystream bằng
  `SHA256(key || nonce)` cho mỗi khối 32 byte, tức khoảng 512 lần gọi
  SHA-256 cho mỗi chunk 16 KB. Đây là tính năng tuỳ chọn (tắt theo mặc
  định, xem `docs/HUONG_DAN_SU_DUNG.md` mục 2.3), đổi lấy việc không cần
  thư viện mã hoá ngoài; nếu bật, chi phí CPU thêm này là có chủ đích,
  không phải sơ suất.

## 5. Việc còn thiếu (không phải vì quên, mà vì môi trường hiện tại không chạy được)

Số liệu trên mạng có độ trễ/mất gói thật (`tests/netem.sh`, cần
`sudo tc qdisc`) chưa chạy được trong môi trường phát triển hiện tại —
xem `NOTES.md` phần "Known remaining gaps". Nếu máy demo có `sudo` thật,
chạy `sudo tests/netem.sh` để có số đo thật thay cho các ước tính lý
thuyết ở mục 2 phía trên.
