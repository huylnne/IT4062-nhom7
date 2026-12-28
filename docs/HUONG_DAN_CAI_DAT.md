# Hướng dẫn cài đặt

Tài liệu này hướng dẫn chuẩn bị máy, lấy mã nguồn, build và kiểm tra cài
đặt. Cách dùng chương trình sau khi đã build xem `docs/HUONG_DAN_SU_DUNG.md`;
kịch bản demo xem `docs/HUONG_DAN_DEMO.md`/`docs/KICH_BAN_DEMO.md`.

## 1. Hệ điều hành hỗ trợ

Chương trình dùng POSIX sockets, `poll()`, `pthread`, `pread()`/`pwrite()`
thuần Linux — chạy trên:

- **Linux** (đã build/test trên Ubuntu 24.04 và 26.04, kernel 6.x).
- **WSL2** trên Windows (mọi bản dùng kernel Linux thật, ví dụ
  Ubuntu-24.04 qua `wsl --install`) — đây là môi trường phát triển chính
  của nhóm.

Không hỗ trợ build trực tiếp trên Windows (MSVC/MinGW) hay macOS (chưa
test; `pread`/`pwrite`/`poll` có trên macOS nhưng nhóm chưa kiểm chứng).

## 2. Công cụ cần cài

| Công cụ | Dùng để | Bắt buộc? |
|---|---|---|
| `gcc` (hỗ trợ `-std=c11`) | Biên dịch | Có |
| `make` (GNU Make) | Chạy Makefile | Có |
| `git` | Lấy mã nguồn | Có |
| `python3` (chuẩn, không cần thư viện ngoài) | Chạy giao diện web Test UI | Không (chỉ cần nếu dùng Test UI) |
| `tmux` | Script demo tự động `tools/demo.sh` | Không (chỉ cần nếu chạy `tools/demo.sh`) |
| `iproute2` (lệnh `tc`) | `tests/netem.sh` (giả lập mạng trễ/mất gói) | Không (chỉ cần nếu chạy `netem.sh`, và cần thêm quyền `sudo`) |
| `valgrind` | Kiểm tra rò rỉ bộ nhớ/fd khi muốn tự kiểm chứng thêm | Không |
| `strace`, `lsof`, `ss` | Soi hành vi hệ thống lúc demo (xem `docs/KICH_BAN_DEMO.md`) | Không |

Cài trên Ubuntu/WSL2 (Debian-based):

```sh
sudo apt-get update
sudo apt-get install -y build-essential git python3 tmux iproute2 valgrind strace lsof
```

(`build-essential` kéo theo `gcc`, `make`; `iproute2` đã có sẵn trên hầu
hết bản Ubuntu/WSL2 nên có thể không cần cài lại — lệnh trên để chắc
chắn.)

**Không bắt buộc cài thêm thư viện mã hoá/mạng ngoài** (CRC32, SHA-256,
sockets đều tự viết hoặc dùng chuẩn POSIX) — đây là lý do `make` chạy
được ngay trên máy sạch chỉ có `gcc`+`make`.

## 3. Lấy mã nguồn

```sh
git clone git@github.com:huylnne/IT4062-nhom7.git
cd IT4062-nhom7
```

(dùng HTTPS nếu chưa cấu hình SSH key với GitHub:
`git clone https://github.com/huylnne/IT4062-nhom7.git`)

Thư mục gốc của repo clone về **chính là** thư mục chứa `Makefile`,
`tracker/`, `peer/`, `common/` — không có thư mục con tên `btl/` bên
trong, mọi lệnh trong các tài liệu khác (`cd <đường-dẫn-tới-repo>`) đều
chỉ thư mục gốc này.

## 4. Build

```sh
make clean && make
```

Cờ biên dịch: `-std=c11 -Wall -Wextra -Werror -O2 -g -D_GNU_SOURCE
-D_FILE_OFFSET_BITS=64`, liên kết `-pthread`. Không cảnh báo nào được
phép — build lỗi vì warning nghĩa là có vấn đề thật, không phải do máy
thiếu cấu hình.

Build thành công tạo ra:
- `bin/tracker`, `bin/peer` — hai chương trình chính.
- `tests/unit_test`, `tests/fake_peer`, `tests/fake_tracker` — phục vụ
  bộ test.

## 5. Kiểm tra cài đặt đã đúng chưa

```sh
make test              # unit test + mọi tests/e2e_*.sh, ~10-15 giây
```

Toàn bộ dòng in ra phải là `PASS ...`, kết thúc bằng dòng `SUMMARY N/N`
(N/N nghĩa là mọi kịch bản trong bộ đó đều qua) cho từng bộ test — không
có dòng `FAIL`. Nếu `make test` xanh hết, coi như cài đặt đúng và sẵn
sàng chạy/demo.

Kiểm tra sâu hơn (không bắt buộc, chạy thêm nếu nghi ngờ có lỗi hẹn giờ
hoặc lỗi bộ nhớ):

```sh
SLOW=1 make test              # thêm các bước chờ timeout thật, vài phút
make asan && make test-asan   # build lại với AddressSanitizer/UBSan rồi chạy lại mọi test
```

## 6. Chạy thử nhanh trên 1 máy

```sh
bin/tracker --port 9000                                   # terminal 1
bin/peer --tracker 127.0.0.1:9000 --user alice --dl dl_a   # terminal 2
bin/peer --tracker 127.0.0.1:9000 --user bob --dl dl_b     # terminal 3
```

Chi tiết lệnh và tuỳ chọn xem `docs/HUONG_DAN_SU_DUNG.md`.

## 7. Chạy trên nhiều máy (qua LAN/VPN)

Tracker và mỗi Peer có thể chạy trên các máy khác nhau, miễn tất cả nối
được nhau qua TCP/IPv4 (Tracker `bind()` trên `0.0.0.0`, tức lắng nghe
trên mọi interface mạng của máy chạy nó — đã xác nhận trong
`tracker/main.c`):

1. Trên máy chạy Tracker, tìm địa chỉ IP trong mạng LAN:
   ```sh
   ip addr show   # hoặc: hostname -I
   ```
   Lấy địa chỉ dạng `192.168.x.x` (hoặc IP nội bộ VPN nếu dùng VPN).
2. Khởi động Tracker bình thường (`bin/tracker --port 9000`) — không
   cần đổi gì để nghe từ máy khác, vì đã lắng nghe trên mọi interface.
3. Trên các máy Peer khác, trỏ `--tracker` sang đúng IP đó:
   ```sh
   bin/peer --tracker 192.168.1.50:9000 --user alice --dl dl_alice
   ```
4. **Tường lửa:** máy chạy Tracker phải cho phép kết nối TCP đến vào
   đúng cổng đã chọn (mặc định `9000`). Trên Ubuntu/WSL2 dùng `ufw` (nếu
   bật):
   ```sh
   sudo ufw allow 9000/tcp
   ```
   Trên Windows (khi Tracker chạy trong WSL2 và Peer khác ở ngoài mạng,
   không cùng máy Windows), cần thêm quy tắc inbound ở Windows Defender
   Firewall trỏ sang cổng WSL2 tương ứng, vì theo mặc định Windows không
   tự mở cổng vào máy WSL2 cho các máy khác trong LAN.
5. `--tracker` chấp nhận cả địa chỉ IPv4 dạng số lẫn hostname phân giải
   được (`gethostbyname`) — chưa hỗ trợ IPv6.

**Chưa kiểm chứng được trong phiên làm việc viết tài liệu này:** chạy
thật qua 2 máy vật lý khác nhau (chỉ xác nhận qua đọc code
`tracker/main.c`, `peer/link.c` rằng Tracker bind `INADDR_ANY` và Peer tự
phân giải host bằng `inet_pton`/`gethostbyname`). Nếu máy demo dùng
mạng công ty/trường có NAT đối xứng hoặc chặn cổng lạ, cần mở cổng thủ
công như bước 4 ở trên.

## 8. Lỗi thường gặp và cách sửa

| Lỗi | Nguyên nhân | Cách sửa |
|---|---|---|
| `make`: warning bị báo là lỗi | Trình biên dịch khác bản/khác flag mặc định sinh thêm warning | Báo lại log build để kiểm tra — không tự ý bỏ `-Werror`, vì đó là yêu cầu của SPEC, không phải tuỳ chọn |
| `bin/tracker: Address already in use` | Cổng đã có tiến trình khác (có thể là 1 lần chạy Tracker cũ chưa tắt hẳn) đang dùng | Đổi `--port`, hoặc tìm và tắt tiến trình cũ: `lsof -i :9000` rồi `kill <pid>` |
| Peer in `could not connect/join tracker at ...` | Tracker chưa chạy, sai IP/port, hoặc bị tường lửa chặn | Kiểm tra Tracker đã `TRACKER_READY`; kiểm tra `--tracker HOST:PORT` đúng; xem mục 7 nếu chạy khác máy |
| `--user` bị từ chối lúc JOIN (ví dụ trùng tên) | Tên không hợp lệ (phải 3–32 ký tự chữ/số/`_`) hoặc đã có người khác đang online cùng tên | Đổi `--user`; mỗi username chỉ 1 kết nối tại một thời điểm |
| `share <path>` báo lỗi `not a regular file` / `file not readable` | Đường dẫn sai, trỏ vào thư mục, hoặc không có quyền đọc | Kiểm tra lại đường dẫn bằng `stat -c '%s' <path>`; đổi quyền file nếu cần |
| `get` mãi không xong, hoặc tải xong nhưng `sha256sum` không khớp dù không cố ý `--fault-*` | Hai bên `--key` khác nhau (một bên có `--key`, bên kia không, hoặc khoá khác nhau) — xem `docs/HUONG_DAN_SU_DUNG.md` phần `--key` | Đặt cùng `--key` ở cả phía chia sẻ và phía tải, hoặc bỏ `--key` ở cả hai bên |
| `python3 tools/testui/server.py` báo "chưa thấy bin/tracker / bin/peer" | Chưa `make` trước khi mở Test UI | Chạy `make` trước, rồi mở lại Test UI |
| `sudo tests/netem.sh` báo thiếu quyền hoặc không có `tc` | Chưa cài `iproute2`, hoặc môi trường không cho `sudo` không tương tác (ví dụ một số máy ảo CI) | Cài `iproute2`; chạy trên máy có `sudo` thật (không chạy được trong môi trường phát triển hiện tại của nhóm, xem `NOTES.md`) |

Mọi lệnh ở mục 4–6 phía trên đã chạy thử thật trong lúc viết tài liệu
này: build sạch không warning, `make test` xanh hết — `unit_test`
113/113, và 7 bộ e2e cộng lại 59/59 (`e2e_catalog` 13/13, `e2e_channels`
7/7, `e2e_faults` 2/2, `e2e_flow` 1/1, `e2e_join` 16/16, `e2e_reconnect`
5/5, `e2e_transfer` 15/15) — cùng `share`/`list`/`get`/`status`/`help`/
`--key` chạy tay và so khớp sha256sum. Phần **chưa chạy thử thật được**
trong môi trường viết tài liệu (máy phát triển đơn, không có máy thứ
hai/mạng LAN thật, không có `sudo` tương tác, chưa cài
`valgrind`/`strace`):
- Mục 7 (chạy qua nhiều máy thật) — chỉ xác nhận qua đọc code.
- `sudo tests/netem.sh` — xem `NOTES.md` phần "Known remaining gaps".
- Các lệnh dùng `valgrind`/`strace` trong `docs/KICH_BAN_DEMO.md` —
  hai công cụ này không có sẵn trên máy viết tài liệu; lệnh cài đặt ở
  mục 2 là cách cài chuẩn trên Ubuntu/Debian, chưa tự chạy lại để xác
  nhận log mẫu.
