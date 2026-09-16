I. MỤC TIÊU
- Cung cấp kiến thức về mã xác thực thông điệp MAC, tạo mã xác thực thông điệp sử dụng
hàm hash (HMAC) sử dụng công cụ Cryptool.
- Cung cấp kiến thức về chữ ký số, demo các bước tạo chữ ký số trên thông điệp sử dụng
công cụ Cryptool.
II. CHUẨN BỊ TRƯỚC KHI THỰC HIỆN BÀI THỰC HÀNH
- Sinh viên ôn tập lại phần lý thuyết chương 4.
- Cài đặt công cụ CrypTool 1 (
III. CÁCH THỨC VÀ HẠN CHÓT NỘP BÀI
- Sinh viên trả lời tất cả các câu hỏi trong bài thực hành vào file <MSSV>_Lab03.docx (sử
dụng mẫu file trả lời được đính kèm) và nộp bài theo deadline của bài Lab03 ở LMS, không
nhận bài nộp qua email hay các hình thức khác.
- Thời gian để thực hiện bài Lab là 14 ngày.
IV. NỘI DUNG THỰC HIỆN
Phần 1. Mã xác thực thông điệp MAC
1.1. Tìm hiểu mã xác thực thông điệp MAC
- Mã xác thực thông điệp, là một thông tin ngắn được sử dụng để xác thực một thông
điệp, nói cách khác, mã xác thực thông điệp được sử dụng để xác nhận rằng tin
nhắn đến từ người gửi đã nêu (tính xác thực) và không bị thay đổi (tính toàn vẹn).
- Phân loại mã xác thực thông điệp:
o CMAC (hay CBC MAC): được tạo ra dựa trên thuật toán mã hoá đối xứng
(AES và Triple-DES) theo chế độ CBC, dùng đầu ra của khối cuối như là MAC
<img width="780" height="636" alt="image" src="https://github.com/user-attachments/assets/0a797106-9486-4e83-b564-e5db02d1ec53" />
HMAC (keyed-hash message authentication code): sử dụng hàm băm mật mã (hash) cùng với một khoá đối xứng
<img width="611" height="334" alt="image" src="https://github.com/user-attachments/assets/0452b911-cd86-401c-83ad-34053524d937" />


Câu 1. Sử dụng công cụ Cryptool để tính toán HMAC cho một thông điệp theo các
bước như bên dưới:
Bước 1. Trong cửa sổ chương trình Cryptool, chọn menu Indiv. Procedures →
Hash → Generation of HMACs…
Bước 2. Chọn hàm Hash tương ứng
Bước 3. Chọn biến thể HMAC (variant)
Bước 4. Nhập khoá (một hoặc nhiều khoá tuỳ theo biến thể HMAC đã chọn)
Bước 5. HMAC được tạo ra tự động sau khi nhập các thông số cần thiết
<img width="511" height="447" alt="image" src="https://github.com/user-attachments/assets/eaa69513-75e1-4b16-b36e-0b44893ae342" />
Bạn hãy sử dụng hướng dẫn như bên trên để thực hiện tính HMAC cho thông điệp và
các thông tin bên dưới, ghi lại kết quả vào file trả lời và nhận xét về độ dài của các
HMAC thu được:
- Thông điệp:
"Chúc mừng bạn đã mua hàng lần thứ mười! Hãy tặng một ly cà phê và một chiếc bánh ngọt miễn phí khi bạn cho nhân viên thu ngân xem tin nhắn này!"
- Hàm Hash:
Chọn các loại hàm hash: MD5, SHA-1, SHA-256, SHA-512
- Biến thể (variant):
Chọn tất cả biến thể có trong danh sách ứng với từng hàm hash lựa chọn ở trên.
- Nhập khoá:
k: tên đầy đủ của sinh viên viết liền (ví dụ: NguyenVanAn)
k’ (nếu có): nhập mã số sinh viên
Câu 2. Hãy liệt kê những hình thức tấn công dựa trên xác thực thông điệp?
Câu 3. Trình bày sự khác nhau giữa mã xác thực thông điệp (MAC) và hàm băm (Hash)

