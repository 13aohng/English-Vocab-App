# VocabFlow — Học từ vựng giao tiếp & Đồng bộ Google Sheets

**VocabFlow** là web app học từ vựng tối ưu cho giao diện điện thoại, dùng **Google Sheets** làm cơ sở dữ liệu cá nhân thông qua **Google Apps Script**. Dữ liệu của ai nằm hoàn toàn trên Google Drive của người đó — không cần dựng server hay database phức tạp.

## Tính năng chính

- **3 chế độ ôn tập (`Ôn tập`):**
  - **Flashcard:** Lặp lại ngắt quãng (Spaced Repetition `Lv 0 → Lv 5`, lịch ôn `1 → 3 → 7 → 14 → 30 → 60 ngày`). Quên từ tự động đưa về `Lv 0` để ôn lại chắc chắn.
  - **Pop-quiz:** Trắc nghiệm nhanh định nghĩa tiếng Anh mô phỏng bot nhắc bài.
  - **Đặt câu (`+20 XP`):** Gõ hoặc bấm micro nói để tự đặt 1 câu thực tế, lưu vào cột `my_sentence` và có nút copy nhờ Gemini sửa độ tự nhiên.
- **Tư duy bằng tiếng Anh (`Kho từ`):** Ưu tiên hiển thị **English Definition**, nghĩa tiếng Việt làm mờ (chạm để xem), lọc theo chủ đề (`Daily Life`, `Work`, `Movies & Art`, `Small Talk`, `Feelings`, `Travel`, `Education`...) và xuất CSV.
- **Phát âm 3 tầng dự phòng:** Tự động chuyển đổi giữa Web Speech API, Free Dictionary API (MP3) và TTS MP3 để hoạt động tốt trên cả trình duyệt di động.
- **Tạo Prompt Luyện Nói:** Tự gom 3–5 từ cùng chủ đề vào prompt mẫu để dán sang **Gemini Pro Voice / Live**.
- **Hệ thống XP & Phần thưởng (`Thưởng`):**
  - **Cửa hàng XP:** Đổi quà bằng `wallet_xp` (mặc định tham khảo `10 XP = 1.000đ`), vẫn giữ nguyên `total_xp` trọn đời. Hỗ trợ **giới hạn số lượng theo tuần/tháng** để tránh lạm phát.
  - **Mục tiêu lớn:** Cột mốc dài hạn không trừ XP (giữ chuỗi dài hoặc đạt số từ thành thạo), mở khóa tối đa `1 lần/tháng`.
- **Bảo mật riêng tư:** Kết nối qua mã PIN bí mật (`API_TOKEN` lưu trong *Script Properties* của Google Apps Script). File `index.html` hoàn toàn không chứa link Sheet hay mật khẩu của bạn.

---

## Cấu trúc Google Sheet (3 tab)

Tạo một file Google Sheet mới với đúng **3 tab** và hàng tiêu đề ở dòng 1 như sau:

### 1. Tab `Vocab`
```text
id | word | ipa | en_def | meaning | topic | collocation | example | example_vi | my_sentence | level | next_review | used_in_speaking
```
*(Khuyên dùng Data Validation dạng dropdown cho cột `topic`: `Daily Life`, `Work`, `Movies & Art`, `Small Talk`, `Feelings`, `Travel`, `Education`.)*

### 2. Tab `Profile`
```text
current_streak | longest_streak | last_study_date | total_xp | wallet_xp
```
Khởi tạo dòng 2 với: `0 | 0 | (để trống) | 0 | 0`.

### 3. Tab `Rewards`
```text
id | title | condition_type | target_value | limit_period | limit_count | redeemed_this_period | is_claimed
```
- `condition_type`: `xp_shop`, `streak`, hoặc `words_mastered`
- `limit_period`: `weekly`, `monthly`, hoặc `once`

Ví dụ dòng mẫu:
| id | title | condition_type | target_value | limit_period | limit_count | redeemed_this_period | is_claimed |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| r1 | Ly trà sữa | xp_shop | 600 | weekly | 1 | 0 | FALSE |
| r2 | Vé xem phim | xp_shop | 1200 | monthly | 2 | 0 | FALSE |
| m1 | Đi chơi cuối tuần / Staycation | streak | 30 | monthly | 1 | 0 | FALSE |

---

## Hướng dẫn tự cài đặt (5 phút)

### Bước 1: Tạo API bằng Google Apps Script
1. Trong file Google Sheet của bạn, vào **Tiện ích mở rộng (Extensions) → Apps Script**.
2. Dán mã nguồn backend **`Code.gs`** (hỗ trợ `doGet`, `doPost`, xác thực `API_TOKEN`, `LockService` tránh xung đột dữ liệu) vào rồi bấm **Lưu**.
3. Vào **Cài đặt dự án (Project Settings) → Thuộc tính tập lệnh (Script Properties)** và thêm:
   - **Property:** `API_TOKEN`
   - **Value:** Tự đặt một chuỗi mật khẩu bí mật của riêng bạn.
4. Bấm **Triển khai (Deploy) → Triển khai mới (New deployment) → Ứng dụng web (Web app)**:
   - **Execute as:** `Me` (Tôi)
   - **Who has access:** `Anyone` (Bất kỳ ai — yêu cầu có đúng `API_TOKEN` mới đọc/ghi được dữ liệu).
5. Cấp quyền truy cập và sao chép đường link Web App có dạng `https://script.google.com/macros/s/.../exec`.

### Bước 2: Chạy Web App (`index.html`)
- Bạn có thể mở trực tiếp link GitHub Pages của repo này, hoặc tải `index.html` về tự host trên **GitHub Pages / Vercel / Netlify** miễn phí.
- **Lưu ý khi dùng GitHub Pages:** Đảm bảo file `index.html` (viết thường toàn bộ) nằm ngay ở thư mục gốc (`/`) của nhánh `main`.

### Bước 3: Kết nối trên điện thoại
1. Mở link web trên trình duyệt điện thoại.
2. Bấm vào dòng trạng thái **`Chế độ Demo (bấm để nối Sheet)`** ở ngay dưới tiêu đề **VocabFlow v2**.
3. Dán **link Web App Apps Script (`.../exec`)** và **`API_TOKEN`** bạn đã đặt → bấm **Kết nối & Đồng bộ**.
4. Chọn **Chia sẻ → Thêm vào màn hình chính (Add to Home Screen)** để sử dụng như app riêng.

*(Thông tin link và mã PIN chỉ được lưu cục bộ trong `localStorage` của trình duyệt bạn đang dùng — không bao giờ bị đẩy lên GitHub).*

---

## Dùng cho ngôn ngữ khác (ví dụ: Tiếng Trung)

Bạn có thể nhân bản hệ thống này cho **tiếng Trung** hoặc ngoại ngữ khác mà không cần đổi cấu trúc bảng:
1. Tạo bản sao (**Make a copy**) file Google Sheet đã gắn sẵn Apps Script.
2. Trong `Code.gs`, đổi `LANG: 'en'` thành `'zh'` (và đổi `APP_LANG` tương ứng nếu tự host bản riêng).
3. Dùng cột `ipa` để lưu **Pinyin**, cột `en_def` cho giải thích ngắn / từ ghép liên quan, và chỉnh lại danh sách `topic` theo cấp độ (ví dụ `HSK 1`, `HSK 2`, `HSK 3`, `Daily Life`...).

---

## Lưu ý bảo mật

- **Không** gõ cứng `API_TOKEN` hoặc dán link `.../exec` cá nhân trực tiếp vào `index.html` nếu bạn để repository ở chế độ **Public**.
- Nếu muốn dùng **Private repository** hoàn toàn, bạn có thể triển khai `index.html` miễn phí qua **Vercel** hoặc **Netlify**.
