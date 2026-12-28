# Hướng dẫn sử dụng

Tài liệu tra cứu cách dùng Tracker và Peer: khởi động, mọi tham số dòng
lệnh, mọi lệnh gõ vào Peer, giao diện web Test UI, và các thông báo
(output/lỗi) sẽ gặp. Đây **không phải** kịch bản demo — kịch bản demo
từng bước xem `docs/HUONG_DAN_DEMO.md` (chi tiết) hoặc
`docs/KICH_BAN_DEMO.md` (gọn, cầm theo lúc demo). Cài đặt/build xem
`docs/HUONG_DAN_CAI_DAT.md`.

## 1. Tracker

### 1.1. Khởi động

```sh
bin/tracker --port 9000
```

| Tham số | Ý nghĩa | Mặc định |
|---|---|---|
| `--port P` | Cổng TCP để lắng nghe | `9000` |
| `--max-conn N` | Số kết nối tối đa cùng lúc (1 ≤ N ≤ 512) | `512` |

In ra `TRACKER_READY port=<P>` khi đã sẵn sàng nhận kết nối. Dừng bằng
`Ctrl-C` (SIGINT) hoặc gửi SIGTERM — cả hai đều cho Tracker thoát gọn
(không cần dọn gì thêm, Tracker không ghi gì ra đĩa).

Sai tham số (ví dụ cờ lạ, hoặc `--max-conn` ngoài khoảng 1..512) làm
Tracker in dòng `usage: ...` ra stderr rồi thoát với mã khác 0, không
chạy.

### 1.2. Một Tracker phục vụ nhiều Peer

Không có giới hạn số Peer khác nhau nối tới 1 Tracker ngoài `--max-conn`
(mỗi Peer dùng 1 kết nối điều khiển + một số kết nối dữ liệu khi đang
tải/gửi). Mỗi username chỉ được online 1 nơi tại một thời điểm.

## 2. Peer

### 2.1. Khởi động

```sh
bin/peer --tracker 127.0.0.1:9000 --user alice --dl dl_alice
```

| Tham số | Ý nghĩa | Bắt buộc? | Mặc định |
|---|---|---|---|
| `--tracker HOST:PORT` | Địa chỉ Tracker (IPv4 dạng số hoặc hostname phân giải được; chưa hỗ trợ IPv6) | Có | — |
| `--user NAME` | Tên định danh, 3–32 ký tự `[A-Za-z0-9_]`, không được trùng người đang online | Có | — |
| `--dl DIR` | Thư mục lưu file tải về | Không | `download/` |
| `--streams N` | Số kênh dữ liệu song song khi tải, `N ∈ {0,1,2,4,8}`; `0` = tự chọn theo kích thước file (file < 1 MiB dùng 1 kênh, lớn hơn dùng 4) | Không | `0` |
| `--key SECRET` | Khoá chia sẻ trước để mã hoá nội dung chunk (xem mục 2.3) — tối đa 64 byte | Không | tắt (không mã hoá) |
| `--exit-when-idle` | Tự thoát khi stdin đã đóng (EOF) và không còn lệnh chờ Tracker trả lời hay phiên tải/gửi nào đang chạy — dùng cho script/CI, không cần cho demo thủ công | Không | tắt |
| `--fault-drop=K1,K2,...` | (nguồn) chủ động không gửi các chunk số K1, K2... ở lần gửi đầu, buộc bên nhận phải `REQ_RANGE` — chỉ để test/demo khả năng chịu lỗi | Không | tắt |
| `--fault-corrupt=K` | (nguồn) cố ý làm hỏng CRC32 của chunk K ở lần gửi đầu | Không | tắt |
| `--fault-close-channel=C` | (nguồn) đóng đột ngột kênh dữ liệu số C giữa chừng | Không | tắt |
| `--fault-delay=MS` | (người tải) trễ MS mili-giây trước khi xử lý mỗi chunk nhận được | Không | tắt |
| `--fault-disk-delay=MS` | (người tải) trễ MS mili-giây trước khi ghi đĩa mỗi chunk (mô phỏng đĩa chậm) | Không | tắt |

Biến môi trường `PEER_FIXED_WINDOW=W` (đặt trước khi chạy `bin/peer`) ép
phía nguồn dùng cửa sổ gửi cố định W chunk, bỏ qua RWND thật bên nhận
báo về — chỉ dùng để so sánh hiệu năng RWND so với cửa sổ cố định (xem
`tools/bench.sh`, `tests/netem.sh`), không dùng khi demo bình thường.

Thiếu `--tracker` hoặc `--user`, `--streams` không thuộc tập hợp lệ,
hoặc `--key` dài quá 64 byte đều làm Peer in lỗi ra stderr rồi thoát với
mã khác 0.

Khởi động thành công in ra `READY user=<tên>` rồi đọc lệnh từ stdin, mỗi
dòng một lệnh.

### 2.2. Danh sách lệnh (gõ vào Peer)

| Lệnh | Ý nghĩa | Ví dụ output thành công |
|---|---|---|
| `share <đường dẫn>` | Công bố 1 file lên Tracker; tên hiển thị = phần sau `/` cuối cùng của đường dẫn | `SHARED report.pdf 2048576` |
| `unshare <tên file>` | Ngừng chia sẻ 1 file đang share | `UNSHARED report.pdf` |
| `shares` | Liệt kê file đang chia sẻ của chính mình (không cần hỏi Tracker, đọc từ danh sách cục bộ) | `SHARE_ENTRY report.pdf 2048576 /path/report.pdf` ... `SHARES_END <n>` |
| `list` | Liệt kê toàn bộ catalog trên Tracker (mọi người đang chia sẻ gì) | `FILE alice 2048576 report.pdf` ... `LIST_END <n>` |
| `search <từ khoá>` | Tìm file theo một phần tên, không phân biệt hoa/thường | giống `list` nhưng chỉ các mục khớp |
| `get <chủ file> <tên file>` | Tải 1 file về; tên file có thể chứa khoảng trắng (phần còn lại của dòng sau tên chủ file) | `GET_STARTED tid=1 name=report.pdf size=2048576 chunks=126 streams=4`, nhiều dòng `PROGRESS ...`, cuối cùng `DOWNLOADED name=report.pdf as=report.pdf bytes=2048576 sha256=<64 hex>` |
| `cancel` | Huỷ phiên tải đang chạy (nếu có) | `CANCELLED name=report.pdf` |
| `status` | Trạng thái kết nối Tracker, tên file đang tải (nếu có), số phiên đang gửi cho người khác | `STATUS tracker=READY download=none uploads=0` |
| `help` | In gọn danh sách lệnh | `commands: share <path> | unshare <name> | shares | list | search <kw> | get <owner> <name> | cancel | status | quit | help` |
| `quit` | Thoát chương trình (chờ tối đa 1 giây để Tracker xác nhận QUIT rồi mới đóng tiến trình) | (không in gì thêm, tiến trình thoát) |

Mỗi Peer **chỉ tải được 1 file tại một thời điểm**; gõ `get` khi đang
tải dở sẽ bị từ chối (xem bảng lỗi ở mục 2.4), phải `cancel` hoặc chờ
tải xong trước.

Bên nguồn (người đang chia sẻ, khi có người khác `get`) tự in thêm, không
cần gõ gì:
```
SEND_START tid=1 name=report.pdf requester=bob streams=4
STATS role=source tid=1 chunks=126 sent=126 resent=0 max_inflight=8
SENT_OK tid=1 name=report.pdf
```

### 2.3. Mã hoá tuỳ chọn `--key`

Khi cả **phía chia sẻ (nguồn)** và **phía tải (người nhận)** đều chạy
Peer với cùng `--key SECRET`, nội dung mỗi chunk (payload của frame
`CHUNK`) được XOR với một dòng khoá suy ra từ
`SHA256(key ‖ transfer_id ‖ chunk_id ‖ block_counter)` trước khi rời
nguồn, và được XOR lại (tự khôi phục, vì XOR tự nghịch đảo) khi tới nơi
— kể cả chính Tracker (chỉ relay byte thô) cũng không đọc được nội dung
thật.

Quan trọng:
- **Phải đặt cùng `--key` ở cả hai Peer tham gia phiên tải đó** (người
  chia sẻ và người tải). Chỉ 1 bên dùng `--key`, hoặc hai bên dùng khoá
  khác nhau, không gây lỗi rõ ràng ngay — Peer vẫn tải "xong" nhưng dữ
  liệu sai, phải dựa vào SHA-256 cuối cùng không khớp (`FAILED ...
  reason=HASH_MISMATCH`) hoặc liên tục `NACK` để nhận ra (đã tự kiểm
  chứng lại điều này khi viết tài liệu: khoá lệch nhau → tải lỗi do CRC
  sai liên tục rồi `FAILED reason=TIMEOUT`; cùng khoá → tải đúng, sha256
  khớp).
- **Không chống giả mạo chủ động**: CRC32 không phải mã xác thực (MAC).
  Kênh điều khiển (JOIN/SHARE/GET/...) không mã hoá, chỉ nội dung chunk
  trên kênh dữ liệu được che.
- Không truyền `--key` thì hành xử giống hệt như trước (không mã hoá).

### 2.4. Các thông báo lỗi (ERR) có thể gặp

CLI tự kiểm tra cục bộ trước khi hỏi Tracker, trả ngay các lỗi dạng
`ERR BAD_COMMAND ...`, `ERR NOT_FOUND ...`, `ERR NOT_CONNECTED ...`,
`ERR BUSY_DOWNLOAD ...` (ví dụ: `share` trỏ sai đường dẫn, `get` khi
đang tải dở file khác, gõ lệnh không tồn tại).

Lỗi từ Tracker trả về theo dạng `ERR <TÊN_MÃ> <mô tả>`:

| Mã | Tên | Khi nào |
|---|---|---|
| 1 | BAD_FRAME | Frame gửi lên sai khuôn dạng |
| 2 | NOT_JOINED | Gửi lệnh trước khi JOIN xong |
| 3 | ALREADY_JOINED | JOIN lần thứ hai trên cùng kết nối |
| 4 | NAME_TAKEN | `--user` trùng người đang online |
| 5 | BAD_USERNAME | Username không đúng 3–32 ký tự `[A-Za-z0-9_]` |
| 6 | BAD_FILENAME | Tên file rỗng, > 255 byte, chứa `/`/`\`, hoặc là `.`/`..` |
| 7 | BAD_SIZE | Kích thước file = 0 hoặc > 2 GiB |
| 8 | ALREADY_SHARED | File (chủ, tên) đã có trong catalog |
| 9 | NOT_FOUND | Không tìm thấy file khi `get`/`unshare` |
| 10 | OWNER_OFFLINE | Chủ file không còn online |
| 11 | SELF_GET | Cố tải file của chính mình |
| 12 | TIMEOUT | Frame gửi dở quá 5 giây, hoặc chờ ACK quá số lần thử |
| 13 | NO_PROGRESS | Phiên tải không tiến triển quá 30 giây |
| 14 | FILE_IO | Lỗi đọc file (nguồn) hoặc ghi file (người tải) |
| 15 | HASH_MISMATCH | SHA-256 file nhận được khác với `DONE` nguồn gửi |
| 16 | UNKNOWN_TYPE | Loại message lạ hoặc chưa hỗ trợ |
| 17 | FULL | Catalog, bảng phiên hoặc bảng kết nối đã đầy |
| 18 | BAD_VERSION | Version giao thức trong frame sai |
| 19 | BUSY_DOWNLOAD | Peer đang tải dở 1 file khác |
| 20 | DATA_JOIN_TIMEOUT | Mở kênh dữ liệu (DATA_JOIN) quá hạn |
| 21 | BAD_TOKEN | Token kênh dữ liệu sai |
| 22 | CHANNEL_LOST | Một kênh dữ liệu của phiên bị đứt |

Các thông báo khác không phải `ERR` nhưng cũng báo tình huống bất
thường: `BUSY owner=<tên>` (nguồn đã đủ 10 phiên gửi cùng lúc, thử lại
sau), `FAILED name=<tên> reason=<lý do>` (tải hỏng giữa chừng — lý do
thường gặp: `SOURCE_GONE` nguồn rút file/mất mạng, `HASH_MISMATCH`,
`TIMEOUT`, `FILE_IO`), `TRACKER_LOST` (mất kết nối Tracker, Peer tự thử
nối lại có backoff) rồi `RECONNECTED` khi nối lại được.

## 3. Giao diện web Test UI

Thay cho việc mở nhiều terminal gõ tay, có sẵn 1 giao diện web nhẹ,
chỉ dùng thư viện chuẩn Python (không cần cài thêm gì):

```sh
python3 tools/testui/server.py          # mặc định cổng 8765
python3 tools/testui/server.py 8080     # hoặc chọn cổng khác
```

rồi mở `http://127.0.0.1:8765` (hay cổng đã chọn).

- **Start tracker**: nhập cổng rồi bấm, sinh 1 panel log cho tiến trình
  Tracker đó.
- **Start peer**: nhập địa chỉ Tracker, `User` (bắt buộc), `Dl dir` (để
  trống thì tự đặt thành `dl_<user>` dưới thư mục gốc repo, hoặc dưới
  thư mục biến môi trường `DEMO_WORKDIR` nếu đã đặt — hữu ích khi muốn
  tải file lớn ra ổ đĩa khác ổ hệ thống), `Streams` (chọn `auto` hoặc
  1/2/4/8), và ô **Extra flags** để gõ thêm bất kỳ cờ dòng lệnh nào của
  `bin/peer` chưa có ô riêng — kể cả `--key SECRET` hay các cờ
  `--fault-*` (ví dụ gõ `--key demo123 --fault-drop=3,7` vào đúng 1 ô
  này).
- Mỗi panel có các nút lệnh nhanh (`shares`, `list`, `status`, `cancel`,
  `quit`) và mẫu điền sẵn (`share ...`, `unshare ...`, `search ...`,
  `get OWNER FILE`), cộng 1 ô gõ lệnh tự do — gõ xong bấm Enter hoặc nút
  "Gửi", tương đương gõ thẳng vào stdin của tiến trình đó.
- Nút **⟲ restart**: tắt rồi khởi động lại đúng tiến trình đó với y hệt
  tham số ban đầu (dùng khi demo kịch bản "Tracker mất kết nối rồi phục
  hồi" mà không cần gõ lại lệnh khởi động).
- Nút **✕ kill**: dừng hẳn tiến trình và xoá panel khỏi giao diện.
- Dòng trạng thái góc phải mỗi panel: `● đang chạy` (còn sống) hay
  `● đã thoát` (tiến trình đã kết thúc, log vẫn xem lại được).
- Đường dẫn gõ vào các lệnh (`share <path>`, `--dl`, ...) được hiểu
  tương đối so với thư mục gốc repo, vì mọi tiến trình do Test UI khởi
  động đều chạy với thư mục làm việc (`cwd`) là thư mục gốc repo đó
  (xác nhận trong `tools/testui/server.py`, biến `REPO_ROOT`).

Giao diện này phù hợp cho thao tác thủ công khi tìm hiểu/test nhanh;
kịch bản demo chính thức theo từng yêu cầu đề bài vẫn nên trình bày
theo `docs/HUONG_DAN_DEMO.md` để người xem theo dõi được từng bước.

## 4. Ví dụ một phiên làm việc đầy đủ

```sh
# Terminal 1
bin/tracker --port 9000
# -> TRACKER_READY port=9000

# Terminal 2 (alice chia sẻ)
bin/peer --tracker 127.0.0.1:9000 --user alice --dl dl_alice
# -> READY user=alice
share /path/to/report.pdf
# -> SHARED report.pdf 2048576

# Terminal 3 (bob tải)
bin/peer --tracker 127.0.0.1:9000 --user bob --dl dl_bob
# -> READY user=bob
list
# -> FILE alice 2048576 report.pdf
# -> LIST_END 1
get alice report.pdf
# -> GET_STARTED tid=1 name=report.pdf size=2048576 chunks=126 streams=4
# -> PROGRESS name=report.pdf pct=42 chunks=53/126 rate_mbs=8.1
# -> DOWNLOADED name=report.pdf as=report.pdf bytes=2048576 sha256=<64 hex>
```

File tải về nằm ở `dl_bob/report.pdf`; terminal 2 (alice) tự in thêm
`SEND_START ...`, `STATS role=source ...`, `SENT_OK ...` khi gửi xong.

Mọi lệnh và output mẫu trong tài liệu này đã chạy thử thật (build sạch,
`bin/tracker`/`bin/peer` thật, `share`/`list`/`get`/`status`/`help`,
cả hai trường hợp `--key` khớp và lệch nhau) — không chỉ suy ra từ đọc
code. Phần giao diện web (mục 3) được kiểm tra bằng cách đọc
`tools/testui/server.py` và đối chiếu với hành vi CLI đã xác nhận ở
mục 2, chưa tự bấm thử qua trình duyệt thật trong lúc viết tài liệu
này.
