# Phân rã tính năng — SnapVocab

> Hub: [specs.md](./specs.md). Mỗi nhóm dưới đây là backlog implement + AC đo được.  
> Các F-Must còn lại nên tách file `docs/spec/features/F-*.md` khi implement.

**Quy ước ID:** `F-{AREA}-{nn}` · Priority **M**ust / **S**hould / **C**ould · Trace FR / BF / SS / MH.

---

## 1. AUTH — Xác thực & Tài khoản

**Trace:** FR-01 · BF-01, BF-02, BF-03, BF-04 · SS-03 · MH: Welcome, Register, OTP Verify, Login, Forgot Password, Profile

| ID        | Tính năng                 | P   | AC tóm tắt                                                                              |
| --------- | ------------------------- | --- | --------------------------------------------------------------------------------------- |
| F-AUTH-01 | Đăng ký email/password    | M   | Email unique; password policy (min length, ký tự đặc biệt); tạo user PENDING→verify OTP |
| F-AUTH-02 | Xác thực OTP/email verify | M   | TTL ≤ 10 phút; ≤ 5 lần thử; resend cooldown ≥ 60s; one-time use; PENDING→ACTIVE         |
| F-AUTH-03 | Đăng nhập + JWT           | M   | Access Token + Refresh Token; sai credential → generic message không tiết lộ field      |
| F-AUTH-04 | Refresh token             | M   | Rotate/revoke on logout; 401 → refresh → retry flow trên mobile                         |
| F-AUTH-05 | Khôi phục mật khẩu        | M   | OTP/link reset; set new password; revoke tất cả phiên cũ; chống email enumeration |
| F-AUTH-06 | Đăng xuất                 | S   | Refresh token revoke; xóa session local trên mobile                                     |
| F-AUTH-07 | Hồ sơ cá nhân (view/edit) | M   | Chỉ owner xem/sửa; cập nhật tên hiển thị; xem thống kê học tập cơ bản                   |
| F-AUTH-08 | Upload avatar             | M   | Presigned upload → validate MIME (ảnh) + size ≤ 5MB → lưu metadata; TTL URL ≤ 15 phút   |
| F-AUTH-09 | Đăng nhập sinh trắc học   | S   | Vân tay/Face ID optional; fallback password; bật/tắt trong Settings                     |

**Auth level:** Guest cho F-AUTH-01 → 05; Learner JWT cho 06 → 09.

**Business rules:**

1. Mật khẩu hash backend, không lưu plaintext.
2. OTP không tái sử dụng sau khi xác thực thành công.
3. Password và OTP không bao giờ log hoặc trả về response.
4. Object key avatar do backend sinh, không dùng tên file user nhập.

---

## 2. RECOG — Scan-to-Vocabulary (Nhận diện ảnh)

**Trace:** FR-02 · BF-06 · SS-06, SS-07 · MH: Camera, Scan Result

| ID         | Tính năng                             | P   | AC tóm tắt                                                                               |
| ---------- | ------------------------------------- | --- | ---------------------------------------------------------------------------------------- |
| F-RECOG-01 | Camera capture                        | M   | Request permission UX; fallback gallery nếu từ chối camera                               |
| F-RECOG-02 | Gallery pick                          | M   | MIME/size validate client (ảnh, ≤ 10MB) + server                                         |
| F-RECOG-03 | Android overlay bubble                | C   | Floating widget chụp/quét từ app khác; stretch feature, không chặn MVP                   |
| F-RECOG-04 | Submit recognition                    | M   | `POST /api/scan` trả `202` + requestId ngay; kiểm tra key/size rồi quota trước khi nhận job; UX loading/cancel |
| F-RECOG-05 | AI Florence-2 pipeline                | M   | Florence-2-large: OD + Tiled OD + Self-grounding; trả label, headword, source, reliability, box; không SAM/CLIP/crop |
| F-RECOG-06 | Backend recognition filter            | M   | Lọc theo `scan.min-reliability` cấu hình được (lớp bảo vệ cuối) |
| F-RECOG-07 | Multi-object result UI                | S   | Hiển thị nhiều object; Learner chọn từng object để lưu                                   |
| F-RECOG-08 | Label deduplication                   | M   | AI giữ 1 box / label (box điểm cao nhất); tránh trả từ vựng lặp                          |
| F-RECOG-09 | No-object / low-reliability / AI error | M   | error.code + message thân thiện + CTA retry/thử ảnh khác; app không crash                |
| F-RECOG-10 | Word mapping                          | M   | Ánh xạ label → Word: tra nguyên nhãn, rồi `headword`; `word = null` nếu thiếu mục; tra lúc đọc kết quả |
| F-RECOG-11 | Save from scan                        | M   | `POST /api/topics/{id}/items?scanRequestId=…` tạo TopicItem trong Topic cá nhân, lưu `source_scan_id`; xem BF-07, F-VOCAB |
| F-RECOG-12 | Scan history                          | S   | `GET /api/scan/history` (phân trang, tối đa 50/trang, kèm 4 từ xem trước và ảnh khi DONE) đã triển khai; retention 30 ngày (ARC-13) chưa triển khai |
| F-RECOG-13 | Daily scan quota                      | M   | Mặc định 20 scan/ngày/Learner, đếm từ `scan_requests` (status ≠ FAILED); `GET /api/scan/quota`; hết lượt trả `QUOTA_EXCEEDED` kèm remaining/resetAt |
| F-RECOG-14 | Recognition queue                     | M   | Hàng đợi trong bộ nhớ (1 worker, tối đa 3 job chờ); PENDING→PROCESSING→DONE/FAILED; poll `GET /api/scan/{requestId}` mỗi 2,5 s; timeout giao diện 90s |
| F-RECOG-15 | Báo cáo thiếu từ                      | S   | Gửi nhãn từ chưa có trong từ điển vào Feedback queue cho Admin xử lý                     |

**Business rules:**

1. Nhãn từ AI service đã qua lọc từ điển (WordNet) trong pipeline; backend tra nguyên nhãn trước, không có thì tra `headword` (từ cuối, số ít). Bảng mapping/synonym chưa triển khai.
2. Mỗi Learner có quota scan/ngày mặc định 20 lượt, cấu hình được, đếm từ `scan_requests`: mọi scan không `FAILED` tính 1 lượt, nên ảnh không hợp lệ, hàng đợi đầy hay lỗi AI đều không trừ lượt.
3. Khi hết lượt, API trả `429 QUOTA_EXCEEDED` với `data = {limit, used, remaining = 0, resetAt}`; mobile hiển thị trạng thái hết lượt và không retry tự động.
4. Request hợp lệ được đưa vào hàng đợi trong bộ nhớ (executor riêng, không phải `@Async`), 1 worker/GPU; client poll theo dõi `PENDING`/`PROCESSING` thay vì giữ kết nối treo. Hàng đợi đầy → `AI_QUEUE_FULL`.
5. Không tự động lưu kết quả scan nếu Learner chưa xác nhận.
6. Ảnh scan lưu dưới `scans/{userId}/` trong bucket private, presigned URL TTL 5 phút; chưa có job dọn ảnh cũ.
7. Log: requestId, status, queuePosition/estimatedWaitMs, processing time, object count, errors.

---

## 3. DICT — Từ điển & Tra cứu

**Trace:** FR-03 · BF-05 · SS-04 · MH: Dictionary, Search, Word Detail

| ID        | Tính năng                     | P   | AC tóm tắt                                                                                      |
| --------- | ----------------------------- | --- | ----------------------------------------------------------------------------------------------- |
| F-DICT-01 | Text search                   | M   | Tìm kiếm từ tiếng Anh trong DB; p95 server < 500ms cho từ phổ biến; cache Redis top words       |
| F-DICT-02 | Voice VI → lookup             | S   | Mobile STT on-device (`expo-speech-recognition`) → text tiếng Việt → gửi `/words/search` → reverse-lookup bảng Translation; backend không gọi STT/translate API (ARC-12) |
| F-DICT-03 | Word detail (nghĩa/IPA/TTS) | M   | Hiển thị nghĩa tiếng Việt, phiên âm IPA, nút phát âm: nếu `audioUrl` có → phát stream; nếu null → TTS on-device (`expo-speech`); field thiếu → label rõ, không blank crash (ARC-12) |
| F-DICT-04 | Multi-sense / POS grouping    | S   | Nhiều nghĩa/loại từ → nhóm theo POS hiển thị UI rõ ràng                                         |
| F-DICT-05 | Relations / examples          | C   | Synonym/antonym/related words + câu ví dụ nếu dữ liệu hỗ trợ                                    |
| F-DICT-06 | Object word mapping           | M   | Bảng ánh xạ label AI → Word; hỗ trợ synonym/variant cho trường hợp từ điển Anh-Việt thiếu mục   |
| F-DICT-07 | Lưu từ → Topic cá nhân        | M   | Từ word detail → tạo TopicItem trong Topic cá nhân (source=DICT); xem F-VOCAB-02                |

**Business rules:**

1. Database từ vựng (357,729+ từ) là nguồn chính cho thông tin học tập.
2. UI phân biệt "Chưa có dữ liệu" vs trống, không crash.
3. Mapping/synonym table xử lý trường hợp label AI không khớp chính xác.

---

## 4. TOPIC — Chủ đề & Bộ sưu tập

**Trace:** FR-14 · BF-05 · SS-05 · MH: Collections, Topic List, Topic Items

| ID         | Tính năng                    | P   | AC tóm tắt                                                                   |
| ---------- | ---------------------------- | --- | ---------------------------------------------------------------------------- |
| F-TOPIC-01 | Browse Collections           | M   | Danh sách bộ sưu tập (VD: TOEIC Words, Animals); pagination                  |
| F-TOPIC-02 | Browse Topics in Collection  | M   | Danh sách topics thuộc collection; hỗ trợ phân cấp parent/child              |
| F-TOPIC-03 | View TopicItems + EAV attrs  | M   | Danh sách từ vựng/cụm từ kèm thuộc tính linh hoạt (nghĩa, IPA, ví dụ, audio) |
| F-TOPIC-04 | Save topic item → Topic      | M   | Sao chép TopicItem vào Topic cá nhân được chọn; source=TOPIC; unique per Topic |
| F-TOPIC-07 | Seed Collections/Topics      | M   | Seed dữ liệu mẫu khi init DB (vd: 3 collections, 15 topics, 300 từ) cho M1   |

**Business rules:**

1. Mô hình EAV: Schema → SchemaAttributeGroup → SchemaAttribute; giá trị lưu ở TopicItemAttributeGroup → TopicItemAttributeValue.
2. Soft-delete collection/topic không xóa TopicItem đã lưu của Learner.

---

## 5. VOCAB — Topic & TopicItem (Từ vựng cá nhân)

**Trace:** FR-04, FR-05.01 · BF-07 · SS-08 · MH: My Vocabulary, Topic Detail

| ID         | Tính năng                        | P   | AC tóm tắt                                                                        |
| ---------- | -------------------------------- | --- | --------------------------------------------------------------------------------- |
| F-VOCAB-01 | Create/list/update/delete Topics | M   | Owner-only trong Collection USER; luôn tạo Topic mặc định khi đăng ký            |
| F-VOCAB-02 | Add TopicItem from word/scan/top | M   | Tạo TopicItem + khởi tạo FsrsRecord vào Topic đích; unique per Topic (không trùng từ trong cùng Topic); trùng → thông báo lỗi thân thiện |
| F-VOCAB-03 | List/filter/sort TopicItems      | M   | Lọc theo UI state (new/learning/reviewing/mastered) suy từ FSRS, ngày lưu, độ khó, ngày due |
| F-VOCAB-04 | Delete/archive TopicItem         | M   | Không xóa Word gốc trong từ điển; FsrsRecord gắn từ → xóa/ẩn; soft operation      |
| F-VOCAB-05 | Learning state surface           | S   | Hiển thị state UI theo map chuẩn: NEW→new; LEARNING/RELEARNING→learning; REVIEW `stability` <21d→reviewing; REVIEW `stability` ≥21d→mastered |
| F-VOCAB-06 | Source tag                       | C   | Gắn nguồn từ: SCAN / DICT / TOPIC; hiển thị filter theo source                    |
| F-VOCAB-07 | EAV attribute values             | M   | Lưu các giá trị thuộc tính động: nghĩa, POS, ví dụ, IPA, audio, hình ảnh           |
| F-VOCAB-08 | Empty state UX                   | M   | Chưa có từ → CTA "Tra cứu / Scan để thêm từ mới"; chưa có Topic → tạo Topic nhanh |

**Không** implement entity `Deck`/`Note`/`Card`/`SavedWord`/`UserWord`.

**Business rules:**

1. Canonical model: Collection (USER) → Topic → TopicItem + FsrsRecord. UI "My Vocabulary" = danh sách TopicItem trong Topic cá nhân.
2. Mỗi TopicItem gắn 1 FsrsRecord độc lập. Giao diện hiển thị do Template gắn với Topic quy định.
3. TopicItem là nguồn đầu vào chính cho Flashcard, Quiz, SRS.
4. UI/progress state là taxonomy suy từ FSRS theo FR-04; không lưu `mastered` như CardState riêng.
5. Xóa/archive TopicItem không xóa Word khỏi dictionary gốc.

---

## 6. FLASH — Flashcard & Topic Template

**Trace:** FR-05, FR-13.07 · BF-08 · SS-09 · MH: Flashcard, Study Session, Template Management

| ID         | Tính năng                  | P   | AC tóm tắt                                                                                |
| ---------- | -------------------------- | --- | ----------------------------------------------------------------------------------------- |
| F-FLASH-01 | Auto FsrsRecord per Item   | M   | 1 TopicItem gắn 1 FsrsRecord duy nhất; FsrsRecord khởi tạo card_state=NEW, FSRS params init |
| F-FLASH-02 | System templates (seed)    | M   | Đã seed theo `code`: `STANDARD`, `LISTENING`, `REVERSE`. IMAGE_VOCAB, SPELLING, CONTEXT: PLANNED. Các template này là chế độ hiển thị flashcard, không phải Quiz Mode |
| F-FLASH-03 | Topic template config      | S   | Cấu hình TemplateElement (`FIELD`, `SECTION_BREAK`, `COLUMN_BREAK`; `side` = `CardSide`) và TemplateField (SemanticRole) |
| F-FLASH-04 | Assign template → Topic    | M   | Đổi template không mất TopicItem, chỉ đổi render; FsrsRecord giữ nguyên                   |
| F-FLASH-05 | Mobile render by config    | M   | Render front/back theo `TemplateElement.side` (`CardSide`); SemanticRole quyết định hành vi field; ẩn field thiếu dữ liệu, không vỡ layout |
| F-FLASH-06 | Submit FSRS rating         | M   | Learner chọn Again/Hard/Good/Easy; cập nhật FsrsRecord (card_state/due/stability/difficulty) |
| F-FLASH-07 | Study session              | M   | Build queue new + due TopicItems; session → card → interact → rate → next → summary       |
| F-FLASH-08 | Interaction types          | M   | FLIP (lật thẻ), TYPE_IN (gõ từ), TAP_TO_REVEAL (chạm lộ dần)                             |
| F-FLASH-09 | Template field config      | S   | SemanticRole: `TARGET_WORD`, `DEFINITION`, `NATIVE_TRANSLATION`, `EXAMPLE_SENTENCE`, `AUDIO`, `IMAGE` (nullable) |
| F-FLASH-11 | Delete custom template     | S   | Soft-delete; Topic đang dùng → fallback template SYSTEM mặc định; FsrsRecord giữ nguyên   |

**Business rules:**

1. System template: template_type=SYSTEM, không sửa/xóa bởi Learner.
2. Custom template: template_type=TOPIC_CUSTOM, thuộc Topic của user.
3. Đổi template Topic: TopicItem và FsrsRecord giữ nguyên, chỉ thay đổi cách render.
4. Field thiếu dữ liệu (VD: từ không có IMAGE) → ẩn, layout tự điều chỉnh.
5. TYPE_IN yêu cầu mặt sau có trường từ vựng mục tiêu.

---

## 7. QUIZ — Kiểm tra từ vựng

**Trace:** FR-06 · BF-09 · SS-10 · MH: Quiz, Quiz Result

| ID        | Tính năng                | P   | AC tóm tắt                                                                            |
| --------- | ------------------------ | --- | ------------------------------------------------------------------------------------- |
| F-QUIZ-01 | Generate quiz from Topic | M   | Sinh quiz từ TopicItem trong Topic, resolve dữ liệu theo SemanticRole của active Template; chọn Mode (`MCQ`/`MATCHING`/`FILL_BLANK`) và Direction (`EN_VI`/`VI_EN`); số câu ∈ {5, 10, 20}, item hợp lệ ≥ số câu; else lỗi + CTA |
| F-QUIZ-02 | Multiple choice (MCQ)    | M   | Chọn nghĩa/từ đúng từ nhiều đáp án; check từng câu, feedback ngay; đáp án nhiễu cùng Topic |
| F-QUIZ-03 | Matching                 | S   | Ghép từ tiếng Anh ↔ nghĩa tiếng Việt; check **từng cặp** (per-pair attempt), feedback ngay; cặp đúng bị khóa |
| F-QUIZ-04 | Fill blank               | C   | Điền từ còn thiếu trong câu/gợi ý; submit từng câu, feedback ngay; so khớp case-insensitive + trim |
| F-QUIZ-05 | Grade + finalize         | M   | Backend chấm từng interaction khi nhận; `complete` finalize session: correctCount, incorrectCount, accuracy |
| F-QUIZ-06 | Idempotent check/complete | M  | `Idempotency-Key` đảm bảo retry check/pair attempt/complete không chấm hoặc cộng trùng điểm/XP |
| F-QUIZ-07 | Progress/XP hook         | S   | Hoàn thành quiz → cập nhật Progress, XP và progress Daily Mission trong cùng transaction |
| F-QUIZ-08 | Quiz history             | S   | Learner xem lịch sử Quiz session: điểm, thời gian, accuracy; filter theo Topic         |

**Business rules:**

1. Đáp án nhiễu lấy từ TopicItem cùng Topic, không trùng nghĩa.
2. Số từ chưa đủ → CTA "Lưu thêm từ trước khi tạo quiz."
3. Kết quả quiz không cập nhật thông số FSRS (chỉ ghi nhận kết quả Quiz, progress, XP).
4. Incremental grading: không submit toàn bộ bài; không check Matching theo cả round.
5. `LISTENING` là Template flashcard, không phải Quiz Mode.

---

## 8. SRS — Spaced Repetition System (FSRS)

**Trace:** FR-07 · BF-10 · SS-11 · MH: Review, Home (due count)

| ID       | Tính năng              | P   | AC tóm tắt                                                                                   |
| -------- | ---------------------- | --- | -------------------------------------------------------------------------------------------- |
| F-SRS-01 | Due queue              | M   | Lấy FsrsRecord có due ≤ now thuộc Topic của Learner; sắp xếp ưu tiên overdue trước           |
| F-SRS-02 | Rating → schedule      | M   | Learner chọn Again/Hard/Good/Easy → FSRS cập nhật FsrsRecord: card_state, due, stability, difficulty |
| F-SRS-03 | Daily count Home       | S   | Home hiển thị số từ cần ôn hôm nay (due count + overdue count)                               |
| F-SRS-04 | Overdue priority       | S   | Từ quá hạn ôn → đẩy lên đầu review queue trước từ vừa đến hạn                                |
| F-SRS-05 | Reset/archive word     | C   | Reset FsrsRecord về card_state=NEW hoặc archive; cho phép Learner bỏ qua từ khó              |
| F-SRS-06 | FSRS parameters        | M   | card_state (NEW/LEARNING/REVIEW/RELEARNING/SUSPENDED), due, stability, difficulty, reps, lapses |
| F-SRS-07 | Review session summary | S   | Sau khi hết queue → summary: số từ ôn, accuracy, thời gian                                   |

**Business rules:**

1. FSRS trên FsrsRecord: recall tốt → interval tăng; recall kém → interval giảm hoặc đưa về LEARNING/RELEARNING theo thuật toán.
2. Từ mới → card_state=NEW, lịch ôn đầu tiên.
3. Review queue chỉ gồm FsrsRecord thuộc từ vựng của Learner hiện tại.
4. Mỗi lượt ôn cập nhật FsrsRecord trực tiếp và phát sinh LearningEvent cho progress.

---

## 9. PROGRESS — Tiến độ học tập

**Trace:** FR-08 · BF-11 · SS-12 · MH: Home, Progress Dashboard

| ID        | Tính năng      | P   | AC tóm tắt                                                                                |
| --------- | -------------- | --- | ----------------------------------------------------------------------------------------- |
| F-PROG-01 | Summary counts | M   | Tổng quan: words saved / learned / due / mastered; rebuild từ TopicItem + FsrsRecord + learning-state map |
| F-PROG-02 | Streak         | S   | Chuỗi ngày học liên tiếp; tăng khi hoàn thành min activity/day; reset nếu bỏ ngày         |
| F-PROG-03 | Accuracy       | S   | Tỷ lệ chính xác tổng hợp từ Quiz + Review (correctCount / total)                          |
| F-PROG-04 | History charts | S   | Lịch sử hoạt động: daily/weekly/monthly view; biểu đồ số từ học, số review, quiz attempts |
| F-PROG-05 | Daily goal     | C   | Learner đặt mục tiêu học/ngày; tracking vs actual; có thể tích hợp mission                |
| F-PROG-06 | Home widgets   | M   | Summary ngắn gọn trên Home: due count, streak, recently learned, progress bar             |

**Business rules:**

1. Progress cập nhật sau mọi hoạt động học: lưu từ, flashcard review, quiz complete.
2. Streak rule: min activity threshold mỗi ngày (≥ 1 review hoặc ≥ 1 quiz).
3. Dữ liệu progress cá nhân không công khai, ngoại trừ thông tin trên Leaderboard (`displayName`, `avatar`, `Weekly XP`).

---

## 10. GAME — Gamification (XP, Coin, Mission, Badge, Leaderboard)

**Trace:** FR-09 · BF-11, BF-12 · SS-13, SS-14 · MH: Missions, Badges, Shop, Leaderboard

| ID        | Tính năng             | P   | AC tóm tắt                                                                                      |
| --------- | --------------------- | --- | ----------------------------------------------------------------------------------------------- |
| F-GAME-01 | XP log                | S   | Cộng XP khi hoàn thành activity; idempotent event key; ExperienceLog ghi source + amount        |
| F-GAME-02 | Coin transaction      | S   | Cộng/trừ Coin; balance ≥ 0 mọi lúc; CoinTransaction ghi amount có dấu + balanceAfter + sourceType + eventKey unique |
| F-GAME-03 | Daily mission         | S   | Đúng 5 nhiệm vụ/ngày từ pool (cân bằng theo slot + weighted random; personalization `missionProfile` để sau MVP); progress đồng bộ → manual claim → reward riêng từng nhiệm vụ |
| ~~F-GAME-04~~ | ~~Weekly mission/stamps~~ | — | **Đã loại khỏi scope (2026-10-03):** không có Activity Stamp, Daily/Weekly Chest, thưởng tuần/tháng |
| F-GAME-05 | Badges                | S   | 12 huy hiệu cố định theo 4 metric (streak dài nhất, quiz hoàn thành, quiz 100%, từ khác nhau tự thêm); ghi nhận khi app đồng bộ, nhận một lần, không thưởng; báo bằng modal, không notification. Badge scan hoãn. Canonical: [badges.md](../decisions/badges.md) |
| F-GAME-06 | Leaderboard           | S   | Xếp hạng theo Weekly XP; Redis sorted set hoặc snapshot cache; hiển thị top N + vị trí user |
| F-GAME-07 | Shop browse + buy     | C   | Catalog `THEME`/`AVATAR_FRAME`/`XP_BOOSTER`; mua 1 đơn vị, `Idempotency-Key` + `expectedPrice`; trừ Coin + CoinTransaction + UserItem cùng transaction; cosmetic không mua trùng; XP Booster ≤ `maxQuantity` |
| F-GAME-08a | Equip cosmetic       | C   | Trang bị/bỏ Theme, Avatar Frame; `UserItem.equipped`; tối đa 1 equipped/type, equip mới tự bỏ item cũ trong cùng transaction |
| F-GAME-08b | Activate XP Booster  | C   | ×2 XP Review/Quiz, mặc định 30 phút server time; tối đa 1 active; không stack/queue/extend; `BoosterActivation` |
| F-GAME-09 | Admin config          | S   | Admin CRUD: Mission templates (nhiệm vụ ngày), Badges, Shop Items, XP reward rules (Badges: release đầu chỉ seed/migration, release tiếp theo có Admin xem, sửa hiển thị, Bật/Tắt — [badges.md](../decisions/badges.md) PD-BDG-10, PD-BDG-13a) |
| F-GAME-10 | Mission reset cycle   | S   | Daily missions reset 00:00 Asia/Ho_Chi_Minh (xem ../decisions/daily_mission.md §3.1); progress không cộng dồn sang ngày sau    |
| F-GAME-11 | Anti-cheat            | S   | Không cộng progress cho action spam; lượt scan hợp lệ phải có "≥ 1 từ được lưu thành công"      |

**Detail:** Xem [daily_mission.md](../decisions/daily_mission.md) — MissionTemplate, UserDailyMission, reset cycle, claim reward theo từng nhiệm vụ.

**Business rules:**

1. Reward idempotent (event key); retry không cộng trùng XP/Coin.
2. Coin chỉ là đơn vị trong app, không quy đổi tiền thật.
3. Balance Coin ≥ 0 mọi thời điểm.
4. Mission claim: COMPLETED → CLAIMED → cộng reward; chỉ cộng 1 lần.
5. Leaderboard: Redis cache, không full-scan aggregate mỗi request.
6. Shop/Inventory/XP Booster: [decisions/shop.md](../decisions/shop.md) là canonical.

---

## 11. NOTIF — Thông báo

**Trace:** FR-10 · BF-13 · SS-15 · MH: Notifications, Settings

| ID         | Tính năng             | P   | AC tóm tắt                                                                              |
| ---------- | --------------------- | --- | --------------------------------------------------------------------------------------- |
| F-NOTIF-01 | Push SRS reminder     | M   | Push notification nhắc nhở ôn SRS daily; qua Expo Push / Firebase FCM; respect settings |
| F-NOTIF-02 | In-app notification   | S   | Lưu notification trong DB; system announcement (không có notification khi hoàn thành Daily Mission hay đạt badge trong MVP)     |
| F-NOTIF-03 | Mark as read          | S   | Learner đánh dấu đã đọc từng notification hoặc read all                                 |
| F-NOTIF-04 | Device token register | M   | Đăng ký/cập nhật device token khi mở app; hết hạn → re-register                         |
| F-NOTIF-05 | Notification settings | M   | Learner bật/tắt push; cấu hình giờ nhận (nếu hỗ trợ); Settings screen                   |

**Business rules:**

1. Push qua Expo Push hoặc Firebase FCM.
2. In-app notification lưu database, Learner xem lại khi mở app.
3. Tối đa 1 push nhắc SRS/ngày khung 19–21h; tuân thủ cấu hình giờ nhận (nếu có).
4. Tắt push → không gửi push, vẫn lưu in-app.

---

## 12. STORAGE — Object Storage & Media

**Trace:** FR-11 · BF-04 (avatar), BF-06 (scan) · SS-16 · MH: Profile (avatar), Camera (scan)

| ID        | Tính năng                  | P   | AC tóm tắt                                                                              |
| --------- | -------------------------- | --- | --------------------------------------------------------------------------------------- |
| F-STOR-01 | Presigned upload           | M   | Backend sinh object key + presigned PUT URL; mobile upload trực tiếp lên Object Storage |
| F-STOR-02 | Upload complete + validate | M   | Client báo upload xong; backend HEAD object + validate MIME allowlist + size            |
| F-STOR-03 | Private access URL         | S   | Presigned GET URL; TTL ≤ 15 phút; bucket private mặc định                               |
| F-STOR-04 | Avatar upload flow         | M   | Upload avatar ≤ 5MB; validate MIME (image/\*); cập nhật user avatarUrl                  |
| F-STOR-05 | Scan image storage         | S   | Lưu ảnh scan nếu cần (lịch sử/debug); tuân thủ privacy; bucket private                  |
| F-STOR-06 | Crop image storage         | S   | **Đã bỏ** — SAM gỡ khỏi pipeline; app tự vẽ box trên ảnh gốc                            |
| F-STOR-07 | Orphan cleanup             | S   | Scheduled job xóa object không còn tham chiếu (vd. ảnh scan cũ) — chưa triển khai       |
| F-STOR-08 | Storage metadata           | M   | DB lưu: object key, owner, MIME, size, type, state (TEMP/PERMANENT), timestamp          |

**Công nghệ:**

- Dev/Local: MinIO hoặc S3-compatible
- Production: MinIO (container trên máy chủ Oracle Cloud), S3 API

**Business rules:**

1. Object key do backend sinh, không dùng tên file user.
2. Backend validate MIME + size ở biên hệ thống.
3. Object storage chỉ lưu binary; quyền truy cập do backend/DB kiểm soát.

---

## 13. OPENAPI — Tài liệu hóa API

**Trace:** FR-12 · SS-18

| ID       | Tính năng            | P   | AC tóm tắt                                                                                |
| -------- | -------------------- | --- | ----------------------------------------------------------------------------------------- |
| F-API-01 | Swagger UI env-gated | M   | Swagger UI bật dev/staging; off hoặc restrict production                                  |
| F-API-02 | Grouped tags         | S   | API nhóm theo tags: auth, user, word, storage, recognition, learning, gamification, admin |
| F-API-03 | Error schema         | S   | Error envelope thống nhất: code / message / details / requestId                           |
| F-API-04 | DTO schemas          | S   | Request/response chính có schema rõ trong OpenAPI spec                                    |
| F-API-05 | Internal vs Public   | S   | Endpoint backend ↔ AI service tách rõ với endpoint public/mobile                          |

**Business rules:**

1. Không hardcode secrets hoặc thông tin môi trường thật trong tài liệu API.
2. Response envelope: `{ statusCode, data, error }` (`error` là mã lỗi dạng chuỗi).

---

## 14. ADMIN — Quản trị hệ thống (CMS)

**Trace:** FR-13 · BF-14 · SS-17, SS-02 · MH: CMS Dashboard

| ID       | Tính năng                     | P   | AC tóm tắt                                                                            |
| -------- | ----------------------------- | --- | ------------------------------------------------------------------------------------- |
| F-ADM-01 | User list/search/detail       | M   | ROLE_ADMIN only; xem danh sách user, tìm kiếm, chi tiết tiến độ học tập               |
| F-ADM-02 | Ban/Unban user                | M   | Khóa/mở khóa tài khoản Learner; user bị ban → không đăng nhập được                    |
| F-ADM-03 | Reset password user           | M   | Admin reset mật khẩu cho Learner; sinh mật khẩu tạm hoặc gửi link reset               |
| F-ADM-04 | Dictionary CRUD + soft-delete | M   | Thêm/sửa/xóa Word, Definition, Translation, Pronunciation; soft-delete không gãy TopicItem |
| F-ADM-05 | Collection/Topic CRUD         | M   | Quản lý cấu trúc chủ đề; CRUD TopicItem + thuộc tính EAV                              |
| F-ADM-06 | Import batch dictionary       | S   | Import từ vựng hàng loạt CSV/Excel; validate + dedup; báo cáo kết quả import          |
| F-ADM-07 | System template management    | M   | Admin CRUD System Templates; Learner không sửa/xóa system template                    |
| F-ADM-08 | Gamification config           | S   | Admin CRUD: Missions, Badges, Shop Items, XP reward rules (Badges: release đầu chỉ seed/migration, release tiếp theo có Admin xem, sửa hiển thị, Bật/Tắt — [badges.md](../decisions/badges.md) PD-BDG-10, PD-BDG-13a) |
| F-ADM-09 | Feedback queue                | C   | Xem báo lỗi từ Learner (từ vựng sai, nhận diện sai); cập nhật trạng thái xử lý        |
| F-ADM-10 | Stats dashboard               | S   | Biểu đồ: users active, lượt dùng AI service, dung lượng storage, tổng quan hệ thống   |

**Admin CMS chạy độc lập, không nằm trong Mobile App.**

**Business rules:**

1. Tất cả API admin yêu cầu ROLE_ADMIN.
2. Xóa từ vựng: soft-delete để không hỏng TopicItem của Learner.
3. Admin không can thiệp tiến độ học tập cá nhân cụ thể của Learner.

**Milestone:** Admin có thể parallel M4; không block M1–M2–M3.

---

## 15. Milestone Map (Features)

| Milestone | Features chính                                                                  |
| --------- | ------------------------------------------------------------------------------- |
| **M1**    | AUTH, DICT, TOPIC, VOCAB, FLASH cơ bản, STOR avatar, OPENAPI                    |
| **M2**    | RECOG full pipeline, STOR scan/crop, VOCAB from scan (source=SCAN)              |
| **M3**    | FLASH templates đầy đủ (Template, TemplateElement, TemplateField), QUIZ, SRS, PROGRESS, NOTIF |
| **M4**    | GAME (XP, Coin, Mission, Badge, Leaderboard, Shop), ADMIN, production harden    |

### Chi tiết tính năng theo Milestone

```mermaid
gantt
    title SnapVocab Feature Milestones
    dateFormat X
    axisFormat %s

    section M1 — Core Auth & Vocab
    AUTH (F-AUTH-01→09)           :m1a, 0, 1
    DICT (F-DICT-01→07)          :m1b, 0, 1
    TOPIC (F-TOPIC-01→04,07)     :m1c, 0, 1
    VOCAB (F-VOCAB-01→08)        :m1d, 0, 1
    FLASH basic (F-FLASH-01,02,04,06,07) :m1e, 0, 1
    STOR avatar (F-STOR-01→04,08):m1f, 0, 1
    OPENAPI (F-API-01→05)        :m1g, 0, 1

    section M2 — Scan-to-Learn
    RECOG full (F-RECOG-01→12)   :m2a, 1, 2
    STOR scan/crop (F-STOR-05,06):m2b, 1, 2

    section M3 — Learning Engine
    FLASH templates (F-FLASH-03,05,08,09,11) :m3a, 2, 3
    QUIZ (F-QUIZ-01→08)          :m3b, 2, 3
    SRS (F-SRS-01→07)            :m3c, 2, 3
    PROGRESS (F-PROG-01→06)      :m3d, 2, 3
    NOTIF (F-NOTIF-01→05)        :m3e, 2, 3

    section M4 — Gamification & Prod
    GAME (F-GAME-01→11)          :m4a, 3, 4
    ADMIN (F-ADM-01→10)          :m4b, 3, 4
    STOR prod (F-STOR-07)        :m4c, 3, 4
```

---

## 16. Tổng quan Feature Count

| Area     | Must   | Should | Could  | Total   |
| -------- | ------ | ------ | ------ | ------- |
| AUTH     | 7      | 2      | 0      | 9       |
| RECOG    | 11     | 3      | 1      | 15      |
| DICT     | 4      | 2      | 1      | 7       |
| TOPIC    | 5      | 0      | 0      | 5       |
| VOCAB    | 6      | 1      | 1      | 8       |
| FLASH    | 7      | 3      | 0      | 10      |
| QUIZ     | 4      | 3      | 1      | 8       |
| SRS      | 3      | 3      | 1      | 7       |
| PROGRESS | 2      | 3      | 1      | 6       |
| GAME     | 0      | 8      | 3      | 11      |
| NOTIF    | 3      | 2      | 0      | 5       |
| STORAGE  | 4      | 4      | 0      | 8       |
| OPENAPI  | 1      | 4      | 0      | 5       |
| ADMIN    | 6      | 3      | 1      | 10      |
| **Tổng** | **63** | **41** | **10** | **114** |



---

## 17. Template feature card (bắt buộc khi implement sâu)

```markdown
# F-xxx — Tên

- Trace: FR / BF / SS / MH / Milestone
- Actor & Auth
- Input / Output
- Business rules (numbered)
- API endpoints
- Entities & states
- Edge cases
- Acceptance criteria (đo được)
- Out of scope riêng feature
```

---

## 18. Checklist

- [x] FR IDs khớp specs: Auth=01, Recog=02, Dict=03, Vocab=04, Flash=05, Quiz=06, SRS=07, Progress=08, Game=09, Noti=10, Storage=11, OpenAPI=12, Admin=13
- [x] AI pipeline: Florence-2-large zero-shot, OD + Tiled OD + Self-grounding. Không SAM, không CLIP; YOLOv8s chỉ là đường cơ sở khi đánh giá ([ai_recognition.md](../decisions/ai_recognition.md)).
- [x] Không `SavedWord`/`UserWord` — Canonical: Collection → Topic → TopicItem + Template + FsrsRecord
- [x] SRS: FSRS trên FsrsRecord gắn cặp (user_id, topic_item_id)
- [x] Milestone M1–M4 mapping đầy đủ
- [x] Mỗi F có: ID, tên, priority, AC tóm tắt
- [x] Business rules per area
- [x] Idempotency: quiz check/complete, reward claim, XP/Coin dùng idempotency key
