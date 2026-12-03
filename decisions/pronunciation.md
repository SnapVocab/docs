# Lộ trình Học & Chấm điểm Phát âm (Pronunciation Training)

Tài liệu đặc tả nguồn học thuật quốc tế, cấu trúc giáo trình 7 chủ điểm, dữ liệu mở rộng và thiết kế kiến trúc cho tính năng **Luyện phát âm (Azure AI Speech + Cá nhân hóa theo âm vị yếu)**.

---

## 1. Nguồn học thuật & Giáo trình chuẩn quốc tế (7 Chủ điểm)

Hệ thống bài học phát âm của SnapVocab được tổng hợp và chuẩn hóa theo 5 nguồn giảng dạy ngữ âm học tiếng Anh chuẩn quốc tế, điều chỉnh sát theo các lỗi phát âm phổ biến của người Việt:

| # | Chủ điểm (`code`) | Nguồn học thuật & Giáo trình tham chiếu | Trọng tâm ngữ âm cho người Việt |
|---|---|---|---|
| **1** | **Nguyên âm đơn** (`monophthongs`) | • **Bảng IPA chuẩn quốc tế (44 âm)** — quy chuẩn General American & Received Pronunciation<br>• **Cambridge — *English Pronunciation in Use* (Mark Hancock / Martin Hewings)**: phân biệt cặp nguyên âm căng – lỏng theo cặp tối thiểu (*Minimal Pairs*)<br>• **Ann Baker — *Ship or Sheep?* & *Tree or Three?***: đối chiếu khẩu hình `/iː/–/ɪ/`, `/uː/–/ʊ/`, `/æ/–/e/` | Khắc phục thói quen đọc gộp cặp nguyên âm dài/ngắn (*sheep = ship*, *pool = pull*) và âm *e bẹt* `/æ/` bị đọc thành `/e/`. |
| **2** | **Nguyên âm đôi** (`diphthongs`) | • **Cambridge *English Pronunciation in Use*** (Unit nguyên âm trượt & nguyên âm kết hợp `/r/`)<br>• **BBC Learning English — *The Sounds of English***: kỹ thuật chuyển khẩu hình 2 pha từ nguyên âm gốc sang âm trượt `/ɪ, ʊ/` | Tránh đọc nguyên âm đôi thành âm đơn phẳng của tiếng Việt (như đọc `/eɪ/` thành *ê*, `/oʊ/` thành *ô*). |
| **3** | **Phụ âm bật & xát** (`stops-fricatives`) | • **BBC Learning English — *The Sounds of English*** (cặp vô thanh – hữu thanh theo vị trí cấu âm: môi–môi, răng–môi, khe răng, lợi, ngạc)<br>• **ELSA Speak Curriculum** & **North American Phonetics (Celce-Murcia)**: hiện tượng *Flap T* (`/ɾ/`) trong tiếng Anh Mỹ (*water, better*) | Sửa lỗi đọc `/θ, ð/` thành *thờ/đờ* tiếng Việt, phân biệt `/s/–/z/`, `/ʃ/–/ʒ/`, bật hơi `/p, t, k/` và nhận diện `h` câm. |
| **4** | **Tắc xát, Âm mũi & Âm lỏng** (`affricates-nasals-liquids`) | • **Peter Roach — *English Phonetics and Phonology*** (nhóm tắc xát `/tʃ, dʒ/`, âm mũi `/m, n, ŋ/` và âm bên `/l/` sáng – tối)<br>• **Rachel's English (American English Pronunciation)**: kỹ thuật cong lưỡi `/r/` không chạm vòm miệng và *Dark `/l/`* ở cuối từ (*call, milk*) | Sửa lỗi lẫn `/r/–/l/`, thiếu âm mũi cuối `/ŋ/`, hoặc đọc `/tʃ, dʒ/` thiếu lực bật. |
| **5** | **Âm cuối (Ending Sounds)** (`ending-sounds`) | • **ELSA Speak Core Skills** & **Betty Azar / Pronunciation Pairs**: hệ thống bài tập âm bật cuối `/t, d, k, p/`, âm xát cuối `/s, z, ʃ, f, v/`<br>• **Oxford Learner's Grammar / Practical English Usage (Michael Swan)**: quy tắc hình thái phát âm đuôi `-ed` (`/t, d, ɪd/`) và `-s/-es` (`/s, z, ɪz/`) | Khắc phục hiện tượng phổ biến nhất ở người Việt là nuốt mất phụ âm cuối làm sai nghĩa hoặc mất thì quá khứ/số nhiều. |
| **6** | **Cụm phụ âm & Âm câm** (`clusters-silent`) | • **Cambridge *Pronunciation Games* & *English Phonetics***: cấu trúc âm tiết tiếng Anh (`CCCVC` – cụm 2 và 3 phụ âm đầu/cuối)<br>• **Oxford Dictionaries & Merriam-Webster Pronouncing Guide**: nhóm chữ cái câm kinh điển (`kn-`, `-bt`, `-mb`, `-stle`, `island`) | Bỏ thói quen chêm nguyên âm thừa (*"sờ-tờ-rít"*) vào cụm phụ âm và bỏ sót âm cuối trong cụm `/ks, kt, nt, nd, st/`. |
| **7** | **Trọng âm, Nối âm & Giao tiếp** (`stress-linking-fluency`) | • **BBC Learning English — *Tim's Pronunciation Workshop***: nối âm phụ–nguyên âm (*Consonant-to-Vowel Linking*, *pick it up*) và giản lược âm `/ə/` (*Schwa*)<br>• **Cambridge *English Pronunciation in Use***: quy tắc trọng âm danh từ – động từ 2 âm tiết và hậu tố 3+ âm tiết | Tạo nhịp điệu lên xuống tự nhiên, tránh đọc từng từ rời rạc ngang bằng nhau. |

**Chuẩn dữ liệu từ vựng & chấm điểm kỹ thuật:**
- **Phiên âm từ điển gốc:** Từ điển nội bộ SnapVocab (`words` + `pronunciations` đã đối chiếu với **CMUdict**, **open-dict-data/ipa-dict**, **Wiktionary**).
- **Chấm điểm AI:** **Microsoft Azure AI Speech Pronunciation Assessment API** (`eastasia`, `v1`, `en-US`, `HundredMark`, granularity `Phoneme`, bảng ký hiệu `IPA`, bật `EnableMiscue`).

---

## 2. Bản đồ Giáo trình (7 Chủ điểm · 36 Bài học)

File seed chuẩn đặt tại [pronunciation-curriculum.json](file:///d:/snap-vocab-backend/snapvocab/src/main/resources/pronunciation-curriculum.json):

| Chủ điểm | Số bài | Các bài học (`lesson.code`) |
|---|---|---|
| 1. Nguyên âm đơn (`monophthongs`) | 6 | `i-long-short`, `u-long-short`, `ae-vs-e`, `wedge-vs-open-a`, `open-o-vs-open-a`, `er-and-schwa` |
| 2. Nguyên âm đôi (`diphthongs`) | 6 | `diphthong-ei`, `diphthong-ai`, `diphthong-oi`, `diphthong-ou`, `diphthong-au`, `r-colored-diphthongs` |
| 3. Phụ âm bật & xát (`stops-fricatives`) | 9 | `p-vs-b`, `t-vs-d-flap`, `k-vs-g`, `f-vs-v`, `th-voiceless`, `th-voiced`, `s-vs-z`, `sh-vs-zh`, `h-and-silent-h` |
| 4. Tắc xát, Mũi & Lỏng (`affricates-nasals-liquids`) | 4 | `ch-vs-j`, `r-vs-l-dark-l`, `nasals-m-n-ng`, `w-vs-j` |
| 5. Âm cuối (`ending-sounds`) | 4 | `ending-stops`, `ending-fricatives`, `ending-ed`, `ending-s-es` |
| 6. Cụm phụ âm & Âm câm (`clusters-silent`) | 4 | `initial-2-clusters`, `initial-3-clusters`, `final-clusters`, `silent-letters` |
| 7. Trọng âm, Nối âm & Giao tiếp (`stress-linking-fluency`) | 3 | `two-syllable-stress`, `multi-syllable-stress`, `linking-everyday` |

Mỗi bài mặc định có **6 từ tinh tuyển** (hoặc cụm từ) + **1 câu thực hành ngắn** (`7 mục/bài`, tổng **252 mục cốt lõi**).

---

## 3. Chiến lược Dữ liệu & Phân trang mở rộng

Để bài học phong phú mà không tách thành hàng trăm lesson vụn:
- **Trang đầu (`page = 0`, `size = 7`):** Trả về đúng bộ mục tinh tuyển (`curated`) từ `pronunciation_lesson_items` + mẹo khẩu hình `tipVi`. Người dùng đọc xong bộ này đạt điểm trung bình `>= 75%` là **Hoàn thành bài học**.
- **Trang mở rộng (`page >= 1`, nút "Luyện thêm từ vựng" trên Mobile):** Backend truy vấn động các từ tiếng Anh phổ biến trong **Topic hệ thống (`collections.type = 'SYSTEM'`)** giao với bảng **`words` + `pronunciations`** khớp `targetPhonemes` của bài học đó (loại trừ các từ đã có ở trang `0`), phân trang đều `10 từ/trang`.

---

## 4. Thiết kế Database Schema (Dự kiến Migration)

1. **`pronunciation_units`**: `id`, `code` (UNIQUE), `title`, `description`, `sort_order`.
2. **`pronunciation_lessons`**: `id`, `unit_id` (FK), `code` (UNIQUE), `title`, `target_phonemes_json`, `tip_vi`, `sort_order`.
3. **`pronunciation_lesson_items`**: `id`, `lesson_id` (FK), `text`, `ipa`, `meaning_vi`, `item_type` (`WORD` | `SENTENCE`), `word_id` (nullable FK → `words.id`), `sort_order`.
4. **`user_pronunciation_attempts`**: `id`, `user_id` (FK), `word_id` (nullable), `lesson_item_id` (nullable), `reference_text`, `accuracy_score`, `fluency_score`, `completeness_score`, `pron_score`, `error_type`, `phonemes_json`, `created_at`.
5. **`user_phoneme_stats`**: `id`, `user_id`, `phoneme`, `avg_score`, `attempts_count`, `last_practiced_at` (`UNIQUE(user_id, phoneme)`).

---

## 5. Thiết kế Backend API & Cá nhân hóa

- **Cấu hình Azure ([application.yaml](file:///d:/snap-vocab-backend/snapvocab/src/main/resources/application.yaml#L47-L57)):**
  - Dùng `azure.speech.quota-per-day = 0` (**không giới hạn lượt/ngày** theo quy định của user; kiểm soát an toàn bằng `max-audio-mb: 5` và `max-audio-seconds: 15`).
  - Dùng WAV PCM 16kHz Mono gửi trực tiếp lên `https://eastasia.stt.speech.microsoft.com/speech/recognition/conversation/cognitiveservices/v1?language=en-US&format=detailed`.
- **Các Endpoint chính:**
  - `GET /api/pronunciation/curriculum` — danh sách 7 chủ điểm, 36 bài học kèm tiến độ hoàn thành & điểm cao nhất của user.
  - `GET /api/pronunciation/lessons/{lessonId}/items?page=0&size=7` — lấy chi tiết bài học + danh sách từ phân trang (`page = 0` curated, `page >= 1` mở rộng từ `SYSTEM` topics + từ điển).
  - `GET /api/pronunciation/daily-focus` — trả về **Hồ sơ âm vị yếu** (`top 3–5` âm IPA điểm thấp nhất từ `user_phoneme_stats`) + **5 từ gợi ý cần luyện hôm nay** (cố định trong ngày theo múi giờ `Asia/Ho_Chi_Minh`, ưu tiên: từ đọc `< 75%` → từ hay quên trong `fsrs_records` → từ mới lưu/scan → từ `SYSTEM` topic chứa âm yếu).
  - `POST /api/pronunciation/assess` (`multipart/form-data`: `audio`, `referenceText`, optional `wordId`, `lessonItemId`) — gọi Azure Speech, lưu attempt + cập nhật `user_phoneme_stats`, ghi `learning_event` để giữ Streak & cộng XP.

---

## 6. Điểm tích hợp trên Mobile App

1. **Tab Học → Thẻ "Luyện phát âm" (`Pronunciation Hub`):**
   - Khối trên: **Âm cần sửa của bạn** (`/n/ 69%`, `/θ/ 64%`...) + **5 từ gợi ý hôm nay (`0/5`)** kèm nút *Luyện ngay*.
   - Khối dưới: Lộ trình **7 Chủ điểm · 36 Bài học** kèm mẹo khẩu hình `tipVi`, phân trang nút *"Luyện thêm từ vựng"*, tô màu xanh/vàng/đỏ cho từng âm vị IPA sau khi nói.
2. **Nút nhanh 🎙️ Luyện đọc:** Gắn cạnh nút loa ở **Word Detail** (phủ Tra từ điển, Scan ảnh, Từ của tôi) và trên thẻ **Flashcard SRS**. Mọi lượt đọc nhanh đều đổ điểm vào `user_phoneme_stats` để làm giàu gợi ý cá nhân hóa.

