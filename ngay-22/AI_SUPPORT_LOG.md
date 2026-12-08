# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-submission.md#ai-log).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Tạo repo và kiểm tra cấu trúc đề | Đọc `README.md`, `SUBMISSION.md`, `RUBRIC.md`, tạo repo từ template và chạy `check_setup.py` | Cung cấp họ tên, mã học viên, lớp, chọn ngành Giáo dục / AI tutor | Chạy `check_setup.py` xác nhận `Sẵn sàng` và đối chiếu đúng danh sách 6 ngành của đề |
| Tìm case và kiểm chứng nguồn gốc | Gợi ý các sự cố AI trong ngành Giáo dục và tra cứu nguồn gốc trực tiếp (PubMed Central / Patterns và The Guardian) | Chọn 2 case rõ ràng, khác sự kiện (Stanford GPT Detectors và Ofqual A-level 2020) và rà soát nội dung từng nguồn | Mở trực tiếp bài gốc trên PubMed Central (`PMC10382961`) phát hiện số liệu chính thức là **61,3%** (thay vì 61,22% ở bản nháp cũ) nên đã sửa đúng theo bài đăng; mở trực tiếp bài The Guardian kiểm khớp các con số **39,1%**, **700.000**, **3,5%**, **2,2%**, **0,06%** và ngày đăng **13/08/2020** |
| Soạn khung Industry Risk Snapshot, Brief Case và Harm Map | Hỗ trợ trình bày đúng cấu trúc bảng 2 cột, tách mục 7 thành 3 phần và đối chiếu tiêu chí 8 kiểu lỗi / 4 lớp trong `docs/` | Kiểm tra lại lập luận, đảm bảo không khẳng định lớp lỗi khi thiếu dữ liệu và ghi `Chưa đủ dữ liệu để đánh giá` ở các trường thiếu số liệu | Chạy `scripts/kiem_nop_bai.py` để kiểm hình thức và tự rà soát lại các câu hỏi tự soi trong `RUBRIC.md` |
| Tổng hợp bảng nhóm (`6-bang-tong-hop-ban.md`) | Ghép dòng ngành Giáo dục của mình với dòng ngành Y tế của Phạm Minh Tâm và soạn phần B (4 câu hỏi kèm case dẫn chứng) | Chia sẻ case với bạn cùng bàn, kiểm tra lại số liệu và kết luận so sánh giữa 2 ngành | Chạy `scripts/kiem_nop_bai.py` xác nhận kết quả `Sẵn sàng nộp` |
