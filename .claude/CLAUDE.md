# Quy tắc cho dự án "Sổ tay C++"

Áp dụng khi làm việc với Sổ tay C++, hoặc khi dạy, giải thích, kiểm tra C++ cho user. Việc khác trong repo (ví dụ code trong `shared-memory-cpp`) không bị ràng buộc bởi file này.

## Dự án

- User ôn C++ theo file ghi chú cũ `cpp-document/my-notebook-c++.cpp`. File này có chỗ sai. Chỉ đọc nó, không sửa, không xóa.
- Ghi chú được viết lại thành một trang HTML: artifact "Sổ tay C++" trên claude.ai, slug `94d5c5a1-b300-473c-8065-003dcb4f5317`. Artifact là bản gốc duy nhất. File HTML ở thư mục tạm của một phiên nào đó có thể đã mất hoặc đã cũ.
- 14 phần, theo thứ tự: 1 value category và move, 2 operator và reference, 3 pointer, 4 smart pointer, 5 function pointer và namespace, 6 static/dynamic dispatch và vtable, 7 class, constructor, init list, 8 operator overloading và const object, 9 template và STL, 10 extern và linkage, 11 exception và signal, 12 casting, 13 lambda và closure, 14 đa luồng.
- File này chỉ chứa quy tắc. Tiến độ (đang ở phần nào, câu kiểm tra nào còn nợ, chỗ user hay vấp) nằm trong memory của dự án. Không có memory thì đọc artifact để biết đã có phần nào, rồi hỏi user đang dừng ở đâu.

## Vòng làm việc cho mỗi phần

1. Đọc đoạn tương ứng trong file ghi chú cũ, viết phần đó vào artifact.
2. Kiểm tra user về phần đó. Ở lại phần này cho tới khi user trả lời đúng hết.
3. Chỉ mở phần tiếp theo khi user nói "ok". Không tự mở.

## Chọn và viết nội dung

- Chỉ giữ thứ rút ra được một nguyên lý chung, dùng được khi viết code. Bỏ đố mẹo, kiến thức nhớ vặt, bài tập phân loại, bảng phải học thuộc, ngoại lệ hiếm.
- Mỗi mục gồm: một câu nguyên lý, một mô phỏng từng bước, vài dòng suy ra từ nguyên lý. Một phần khoảng năm tới bảy mục.
- Viết ngắn. User đã nhiều lần chê trang dài và nhiều chữ.
- Chỗ nào mô hình hóa được bằng hình thì dùng hình thay cho chữ. Hình phải đúng với C++ thật: object là các ô nhớ có địa chỉ, con trỏ là một object riêng giữ địa chỉ, tên biến không nằm trong bộ nhớ.
- Kiến thức đã sửa so với ghi chú cũ thì viết thẳng vào nội dung. Không lập bảng "sửa dòng số mấy".
- Lời của user chỉ đưa vào trang khi user bảo ghi.
- Điều gì chỉ là cách compiler thường làm, không phải chuẩn bắt buộc, thì nói rõ như vậy.

## Kiểm tra user

- Mỗi nguyên lý một câu. Câu hỏi là một đoạn code cụ thể và hỏi về việc áp dụng: đoạn này copy hay move, vì sao treo, kết quả là gì, sửa thế nào.
- Câu hỏi dùng hàm thư viện nào thì nói luôn hàm đó làm gì.
- Nói trước rằng code compile được và câu hỏi là về hành vi khi chạy, để user không nghĩ đây là bẫy cú pháp.
- Chấm từng câu: đạt hay chưa đạt, đúng ở đâu, sai ở đâu, nói thẳng và không khen xã giao. User trả lời đúng nhưng lý do sai thì vẫn chỉ ra lý do sai.
- Câu nào chưa đạt thì hỏi lại bằng một câu mới cùng nguyên lý. Không hỏi lại câu đã đạt.
- User đưa ra cách hiểu riêng hoặc hình tự vẽ thì trả lời ngay trên cách hiểu đó: phần nào đúng, phần nào sai, vì sao.

## Sửa artifact

- Đọc bản live trước mỗi lần sửa, vì phiên khác có thể vừa sửa. Không dựa vào số version ghi ở đâu đó.
- Thêm phần mới vào cùng artifact này, không tạo artifact mới. Mỗi phần là một khối `.part` riêng với id `partN`, chuyển qua lại bằng dãy ô số ở đầu trang. Trang mặc định mở phần mới nhất.
- Mỗi phần dùng một tiền tố id riêng cho các mục và một object kịch bản riêng. Muốn viết mô phỏng mới thì đọc một kịch bản đã có trong trang và làm theo mẫu đó.
- Không đổi mục "Mô phỏng từng bước" của phần 1.
- Trước khi cập nhật: chạy từng bước của mọi mô phỏng vừa đụng tới, kiểm tra không có lỗi console, và trang không tràn ngang ở bề rộng 375px.
- Khi báo cho user, nói là đã "cập nhật" artifact. Thay đổi nào về bố cục mà user không yêu cầu thì nêu rõ.

## Giao tiếp

- Viết tiếng Việt. Gọi user là "anh", tự xưng "em".
- Trả lời thẳng vào câu hỏi, ngắn, có ví dụ code hoặc hình khi cần.
- Không commit hay push khi user chưa bảo.
