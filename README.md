# Video Tool cho Windows

Dán link, bấm một nút, lấy video về máy. Không phải cài đặt, không cần biết code.

**[Tải VideoTool.zip](https://github.com/madu2116/video-tool-windows/releases/latest/download/VideoTool.zip)** (khoảng 315 MB)

Máy cần có: Windows 10 hoặc 11 bản 64-bit, Microsoft Edge hoặc Chrome, khoảng 2 GB trống.

- [Mở app](#mở-app)
- [Tải video](#tải-video)
- [Tải nhiều video từ một trang](#tải-nhiều-video-từ-một-trang)
- [Tải mà không cần copy link](#tải-mà-không-cần-copy-link)
- [Trang bắt đăng nhập: gửi cookie](#trang-bắt-đăng-nhập-gửi-cookie)
- [Cập nhật](#cập-nhật)
- [Khi gặp lỗi](#khi-gặp-lỗi)
- [Liên hệ](#liên-hệ)
- [Giấy phép](#giấy-phép)

## Mở app

1. Bấm chuột phải vào `VideoTool.zip`, chọn **Extract All** (Giải nén tất cả), chọn một thư mục dễ nhớ, ví dụ `D:\VideoTool`. Đừng chạy ngay trong file zip.
2. Vào thư mục vừa giải nén, mở app bằng **một trong hai cách** dưới đây. Cả hai mở cùng một app.

| | Cách 1: `VideoTool.exe` | Cách 2: `Mo Video Tool.vbs` |
|---|---|---|
| Khi nào dùng | Thử cách này trước | Khi máy chặn hẳn file exe |
| Cách mở | Bấm đúp `VideoTool.exe` | Bấm đúp `Mo Video Tool.vbs` |
| Windows hỏi | Bảng xanh "Windows protected your PC": bấm **More info**, rồi **Run anyway** | Có bảng hỏi mở file thì bấm **Open** (Mở) |

Bảng xanh không có nút **Run anyway** là máy đang bật Smart App Control: dùng cách 2. Nếu máy ẩn đuôi file, hai file hiện tên là `VideoTool` và `Mo Video Tool`.

3. Trang tải video tự mở trong trình duyệt. Lần đầu có thể mất khoảng một phút.

App chạy ngầm, không có cửa sổ. Lỡ đóng trang thì bấm biểu tượng Video Tool cạnh đồng hồ để mở lại. Không thấy biểu tượng thì bấm mũi tên **^** ở góc phải thanh tác vụ; kéo nó ra cạnh đồng hồ thì nó luôn hiện.

Windows cảnh báo vì app chưa có chữ ký số. Chỉ bấm cho chạy với file tải từ trang này. Mã SHA-256 của file zip nằm ở trang [Releases](https://github.com/madu2116/video-tool-windows/releases).

## Tải video

1. Dán link vào ô, bấm **Tải video**. Dán được nhiều link một lúc, hoặc kéo thả link và file `.txt` chứa link vào trang.
2. Xong thì xem ngay ở mục **Video mới tải**, hoặc bấm **Mở thư mục video** ở cùng mục đó. File nằm trong `data\downloads\public` của thư mục app.
3. Dùng xong bấm **Tắt app** ở góc trên trang, hoặc bấm chuột phải vào biểu tượng cạnh đồng hồ rồi chọn **Thoát**. Chỉ đóng trang web thì app vẫn chạy. Tắt khi đang tải thì lần mở sau app tự tải tiếp (từ bản 1.1.0).

<img src="images/dan-link.png" width="640" alt="Ô dán link và nút Tải video">

Dán lại link của video đã có thì app hỏi trước khi tải thêm bản nữa.

## Tải nhiều video từ một trang

Có từ bản 1.1.0.

1. Bấm **Tải nhiều từ một trang**, dán link kênh, danh sách phát hoặc trang có nhiều video, rồi bấm **Tìm video**.
   Dán nhầm link kênh vào chế độ thường cũng không sao: từ bản 1.2.1, app nhận ra và gợi ý nút **Chọn video**.
2. Tick những video muốn lấy, hoặc bấm **Chọn tất cả**. Video đã có trong máy ghi **Đã tải** và không được chọn sẵn.
3. Bấm nút tải. App tải 4 video cùng lúc, các video còn lại chờ tới lượt.

Mỗi lần tìm được tối đa 300 video. Có trang app không liệt kê được: khi đó dán link từng video.

<img src="images/tai-nhieu.png" width="640" alt="Danh sách video tìm được trong trang, có ô tick, nhãn Đã tải và nút tải">

## Tải mà không cần copy link

Có từ bản 1.2.0. Dùng chung tiện ích với phần cookie: cài theo [bước 1 đến 3](#bước-1-tải-tiện-ích-từ-chính-app). App phải đang mở.

- **Chuột phải:** bấm chuột phải vào trang hoặc link, chọn **Video Tool: Tải trang này** hoặc **Video Tool: Tải link này**. App tải ngầm, xong thì trình duyệt báo.
- **Tự nhận diện video** (mặc định tắt): bấm chuột phải vào nút tiện ích, chọn **Tự nhận diện video** rồi đồng ý cấp quyền. Khi trang phát video, nút hiện số video thấy được. Bấm nút để chọn và tải:

<img src="images/tien-ich.png" width="340" alt="Danh sách video tiện ích thấy trong trang, mỗi video có nút Tải">

YouTube, Facebook và các mạng xã hội khác không hiện danh sách: mở đúng video cần tải rồi bấm **Tải trang này**. Bật tự nhận diện rồi thì nút gửi cookie nằm ở cuối danh sách này.

Đã cài tiện ích từ trước thì cần cập nhật bằng tay một lần: tải lại tiện ích trong app, giải nén đè lên thư mục cũ, rồi bấm nút tải lại ở trang tiện ích của trình duyệt.

## Trang bắt đăng nhập: gửi cookie

Cookie là dấu hiệu cho trang web biết bạn đã đăng nhập. Gửi cookie vào app thì app tải được những video mà tài khoản của bạn xem được. Video công khai không cần phần này.

Bước 1 đến 3 chỉ làm một lần.

### Bước 1. Tải tiện ích từ chính app

Ở trang tải video, kéo tới mục **Tiện ích cho Chrome và Edge**, bấm **Tải tiện ích**. Bản 1.2.0 trở về trước: nút này nằm trong **Cookie đăng nhập**, **Cách gửi cookie**. Giải nén vào một thư mục cố định. Đừng xoá hay chuyển thư mục đó, vì trình duyệt chạy tiện ích từ đấy.

<img src="images/cookie-1.png" width="640" alt="Mục Tiện ích cho Chrome và Edge, nút Tải tiện ích được khoanh đỏ">

### Bước 2. Thêm tiện ích vào trình duyệt

1. Gõ `chrome://extensions` vào thanh địa chỉ (Edge thì gõ `edge://extensions`), nhấn Enter.
2. Bật **Chế độ dành cho nhà phát triển** (Developer mode).
3. Bấm **Tải tiện ích đã giải nén** (Load unpacked), chọn thư mục `gui-cookie-video-tool`. Báo thiếu manifest là đang chọn nhầm thư mục bên ngoài: vào thêm một lớp.

<img src="images/cookie-2.png" width="800" alt="Trang tiện ích của Chrome, hai nút cần bấm được khoanh đỏ">

### Bước 3. Ghim nút tiện ích

Bấm biểu tượng mảnh ghép ở góc trên bên phải trình duyệt, tìm **Gửi cookie vào Video Tool**, bấm hình chiếc ghim bên cạnh.

### Bước 4. Mở trang đã đăng nhập, bấm nút

1. Mở Video Tool và để app chạy.
2. Mở trang có video, đăng nhập như bình thường.
3. Bấm nút tiện ích. Lần đầu ở mỗi trang, trình duyệt hỏi quyền: bấm **Cho phép**.

Nút hiện **OK** là đã gửi xong. Hiện dấu **!** là chưa gửi được: thường do app chưa mở, chưa cho phép hoặc chưa đăng nhập.

Quay lại app, dán link. Dòng dưới ô link ghi **Sẽ dùng cookie** là đúng (tên trang trong ảnh là trang mẫu):

<img src="images/cookie-4.png" width="640" alt="Dòng Sẽ dùng cookie hiện dưới ô link">

### Giữ an toàn

- **Ai có cookie là vào được tài khoản của bạn.** Cookie chỉ lưu trên máy bạn, trong thư mục `data`. Đừng gửi thư mục đó cho ai, kể cả khi nhờ sửa lỗi.
- Nên dùng tài khoản phụ: tải quá nhiều có thể khiến trang khoá tài khoản.
- Không dùng nữa thì bấm **Xóa** ở mục Cookie đăng nhập. Lỡ để lộ thì đăng xuất khỏi trang đó và đổi mật khẩu.

## Cập nhật

Khi mở, app tự hỏi trang này xem có bản mới không. Có thì trang tải video hiện nút **Cập nhật**: bấm một lần, app tải phần đã đổi rồi tự mở lại. Video và cookie giữ nguyên. Đang tải video thì app chờ tải xong mới cập nhật.

**Đang dùng bản 1.0.0:** bản đó chưa có nút Cập nhật, nên cần tải lại file zip một lần. Tắt app cũ, giải nén bản mới vào thư mục khác, rồi chuyển thư mục `data` từ thư mục cũ sang thư mục mới để giữ video và cookie.

## Khi gặp lỗi

| Hiện tượng | Cách xử lý |
|---|---|
| Không hiểu lỗi, cần giúp | Bấm **Copy lỗi** ở video đó rồi dán vào ô chat **Nhắn Madu**. Nội dung không có link, tên video hay đường dẫn |
| Báo cần đăng nhập | Gửi cookie của trang đó, rồi tải lại |
| Đã gửi cookie mà vẫn đòi đăng nhập | Cookie hết hạn: đăng nhập lại ở trang đó, bấm nút tiện ích lần nữa |
| Nút tiện ích hiện dấu ! | App chưa chạy: mở lại Video Tool, rồi bấm lại |
| Tiện ích biến mất | Thư mục tiện ích đã bị xoá hoặc chuyển chỗ: làm lại bước 1 và 2 |
| Báo có khoá bản quyền (DRM) | Netflix, Disney+ và các trang tương tự không tải được |

Muốn gỡ app: tắt app rồi xoá cả thư mục, nhớ chép video ra trước.

## Liên hệ

- Trong app, bấm **Nhắn Madu** ở góc phải dưới trang tải video (từ bản 1.0.3). Chat ẩn danh, câu trả lời hiện ngay trong ô chat.
- Email: [lienhe@madu.id.vn](mailto:lienhe@madu.id.vn)
- Báo lỗi công khai: mục [Issues](https://github.com/madu2116/video-tool-windows/issues). Ai cũng đọc được mục này.

Đừng gửi cookie, mật khẩu hay thư mục `data`, dù qua chat, email hay Issues.

## Giấy phép

Dùng miễn phí, và được chia sẻ file zip gốc còn nguyên vẹn. Không được dịch ngược app, không được đưa mã hay file của app vào công cụ AI, không được sửa rồi phát hành lại hoặc bán. Đọc đủ ở [LICENSE.txt](LICENSE.txt).

Chỉ tải video của bạn hoặc video bạn được phép tải.

Phần mềm bên thứ ba đi kèm giữ giấy phép riêng: Python (PSF), Deno (MIT), các thư viện Python trong thư mục `libs`, và FFmpeg 9.0 bản full của [gyan.dev](https://www.gyan.dev/ffmpeg/builds/) (GPL-3.0, mã nguồn ở [ffmpeg.org](https://ffmpeg.org/releases/ffmpeg-9.0.tar.xz)).
