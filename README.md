# Bản phát hành firmware — máy chấm điểm sát hạch TOPID V2

Kho này **chỉ chứa bản phát hành đã ký**, không chứa mã nguồn. Máy ngoài hiện
trường tự đọc `ban-moi-nhat.json` ở đây để biết có bản mới hay không.

| Tệp | Là gì |
|---|---|
| `ban-moi-nhat.json` | máy đọc tệp này đầu tiên: bản mới nhất là bản nào, tải ở đâu |
| `ban-moi-nhat.json.sig` | chữ ký của chính tệp trên, để máy biết tệp không bị tráo |
| `firmware-da-ky.bin` | chương trình, chữ ký gắn ở đuôi tệp |
| `du-lieu/` | những tệp luật thi và giọng đọc đã đổi so với bản trước |

Máy **từ chối mọi tệp không mang chữ ký của ProTek**, dù nạp tay từ điện thoại
hay tự tải về. Vì vậy để kho này công khai không làm lộ gì và cũng không cho ai
nạp được firmware lạ vào máy.

## Cách cập nhật một máy

1. Giữ **hai nút VOL ở hông máy** khoảng một giây (khi chưa vào bài thi) — màn
   hình bày ra menu cập nhật.
2. Lần đầu, bấm **CÀI** để khai mạng WiFi: máy tự phát một mạng tên `protek.vn`
   mật khẩu `12345678`, điện thoại nối vào rồi mở `192.168.4.1`, chọn mạng WiFi
   của trung tâm trong danh sách và nhập mật khẩu. Khai một lần là xong, máy tắt
   WiFi của nó ngay sau đó.
3. Những lần sau chỉ cần **giữ nút BĐ**. Máy tự nối mạng, soát từng tệp, tải
   đúng cái khác rồi tự nạp. Đang nạp thì đừng rút điện.

   Bấm nhanh BĐ chỉ là thoát, không chạy gì — cố ý làm vậy để bấm nhầm không kéo
   theo việc ghi lại bộ nhớ máy.

Mất điện giữa chừng cũng không sao: bản mới được ghi vào vùng nhớ đang nghỉ, ghi
xong và kiểm chữ ký xong máy mới đổi sang. Hỏng thì máy vẫn khởi động bằng bản cũ.
