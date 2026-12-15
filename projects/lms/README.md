[Về portfolio](../../README.md) · **[Mở website](https://onthitracnghiem.site.je/)** · [Video demo](https://www.youtube.com/watch?v=LcDIMHIlToo) · [Mã nguồn và hướng dẫn chạy](https://github.com/LTH862006/Website_Ontaptracnghiem_LMS)

# LMS | Ôn tập và thi thử trắc nghiệm

Người học lưu tài liệu theo môn, ôn tập, làm đề thi thử có giới hạn thời gian và xem lại kết quả của từng lần thi.

**PHP · MariaDB · JavaScript · Bootstrap · Gemini API**

## Khi người học mất kết nối giữa bài thi

1. Mỗi khi người học chọn đáp án, hệ thống lưu câu trả lời lên máy chủ.
2. Khi mở lại đề trên cùng thiết bị hoặc máy khác, người học có thể tiếp tục lượt thi nếu vẫn còn thời gian. Máy chủ tính thời gian còn lại từ lúc bắt đầu.
3. Sau khi nộp bài, máy chủ chấm điểm và trả về kết quả để người học xem lại các câu sai.

[Giao diện phòng thi](https://github.com/LTH862006/Website_Ontaptracnghiem_LMS/blob/main/source/FRONTEND/assets/js/pages/exam-room.js) · [API làm bài thi](https://github.com/LTH862006/Website_Ontaptracnghiem_LMS/blob/main/source/BACKEND/docs/API_LAM_BAI_THI.md)

## Thư viện học tập

Người học có thể yêu cầu Gemini tóm tắt tài liệu PDF hoặc DOCX trong thư viện cá nhân. Máy chủ kiểm tra quyền đọc tài liệu trước khi xử lý yêu cầu.

[API tài liệu và tóm tắt](https://github.com/LTH862006/Website_Ontaptracnghiem_LMS/blob/main/source/BACKEND/docs/API_TAI_LIEU_VA_AI.md)
