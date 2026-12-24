# Học tiếng Trung: HSK 5 lên HSK 7-9

Web app tự học tiếng Trung theo đề cương HSK 3.0 (新版HSK考试大纲, 11/2025).

## Có gì trong app

- Lộ trình 3 giai đoạn: củng cố HSK 5, HSK 6, HSK 7-9 (khoảng 15 từ/ngày, 6 ngày/tuần).
- Kho từ đầy đủ theo đề cương mới (`words.json`): HSK 5 có 1.579 từ, HSK 6 có 1.777 từ, HSK 7-9 có 5.562 từ.
- Ôn tập lặp lại ngắt quãng kiểu SM-2, chấm 3 mức Quên, Nhớ, Dễ, có thẻ hai chiều.
- Sổ lỗi sai tự động và chức năng lọc nhanh những từ đã biết.
- Bài học có ngữ pháp, luyện tập, luyện nghe dài và luyện nói (shadowing).
- Nút **普通话 / 粵語** trên đầu trang: khóa tiếng Quảng Đông 30 bài (5 chặng từ Starter tới Real Hong Kong, `yue.json`), có Jyutping, 6 thanh, so sánh Phổ thông ↔ Quảng Đông, hội thoại và ôn tập.
- Mục **Luyện**: đủ 321 điểm ngữ pháp HSK 5, 6, 7-9 (`grammar.json`), thi thử dạng HSK 3.0 có tính giờ, luyện viết chữ Hán theo thứ tự nét, luyện dịch Việt ↔ Trung, chuỗi ngày học, biểu đồ tiến độ, sao lưu và khôi phục tiến độ.

Dữ liệu nét chữ trong `strokes/` lấy từ hanzi-writer-data / Make Me a Hanzi, theo giấy phép Arphic Public License (xem `strokes/LICENSE-ARPHIC.txt`).

## Chạy thử

Mở `index.html` qua một web server, ví dụ `python3 -m http.server`, hoặc bật GitHub Pages cho repo.

Tiến độ được lưu trong trình duyệt (localStorage). Các tính năng dùng Claude (nghĩa tiếng Việt, chữa bài viết và bài nói, bài đọc soạn theo từ đã học) chỉ chạy khi mở app trên claude.ai.

## Cập nhật v14
- Mỗi từ trong Kho từ có nghĩa tiếng Việt (CVDICT của Phong Phan, CC BY-SA 4.0) và âm Hán Việt (bảng phiên âm của dự án chinese-hanviet-cognates).
- Mục Luyện thêm có: Ôn từ bằng câu điền, Thư viện 30 bài đọc theo cấp (`readings.json`), Nghe chép chính tả 听写, Phân tích điểm yếu.
- Tiếng Quảng Đông: 60 bài trong 10 chặng (480 từ), nhập vai với Claude (8 tình huống, chỉ chạy trên claude.ai), bài chuyển câu Phổ thông sang Quảng Đông (40 câu).

## Cập nhật v15
- Luyện nói chấm thanh điệu từng chữ: so chữ máy nghe được với pinyin của câu mẫu (dữ liệu `charpy.json` từ pinyin-data, MIT, xem `LICENSE-pinyin-data.txt`).
- Luyện viết chữ chấm điểm từng chữ, có chế độ tô theo nét mờ.
- Thi thử có thêm đề đầy đủ khoảng 50 câu, 60 phút.
- Nhắc học: tạo file lịch `.ics` lặp lại hằng ngày hoặc 6 ngày/tuần. Biểu đồ 12 tuần trong mục Tiến độ.
- Cài như app (PWA) và học offline trên bản GitHub Pages (`manifest.webmanifest`, `sw.js`). Chuyển tiến độ giữa các máy bằng mã, có nút “Gộp”.

## v16 (12/2026)

- **Câu ví dụ cho 1.579 từ HSK 5, 1.777 từ HSK 6 và 5.562 từ HSK 7-9** (`ex5.json`, câu tự soạn kèm dịch tiếng Việt): hiện trên thẻ từ, dùng cho bài câu điền, nghe chép và đề thi.
- **Đề chuẩn HSK 5 (72 câu, 110 phút) và HSK 6 (82 câu, 125 phút)** theo số câu và thời gian của đề mẫu HSK 3.0. Phần Nghe có bài hội thoại dài, phần Viết có câu viết chữ Hán vào chỗ trống. Cách chia câu giữa các phần là ước lượng.
- **Thi nói mô phỏng** (khoảng 20 phút): nghe và nhắc lại, đọc to đoạn văn, trả lời câu hỏi, nói theo đề. Tự chấm phát âm; trên claude.ai có Claude nhận xét.
- **18 bài nghe dài soạn sẵn** (`lis.json`): HSK 5 có 10 bài, HSK 6 có 8 bài, HSK 7-9 có 6 bài, không cần Claude.
- **Tự đồng bộ cho bản GitHub** qua một Gist bí mật trong tài khoản GitHub của người học (mã chỉ có quyền `gist`, lưu trên máy).
