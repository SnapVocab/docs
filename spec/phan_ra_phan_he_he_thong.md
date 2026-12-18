# Phân Rã Phân Hệ Hệ Thống — SnapVocab

> Hub: [specs.md](./specs.md) · Source of truth cho mọi FR/BF/SS/MH.  
> Tài liệu mô tả cách hệ thống SnapVocab được phân rã thành các phân hệ (module/subsystem), trách nhiệm, entities, API chính và quan hệ phụ thuộc giữa chúng.  
> Quyết định canonical: xem bảng §66–76 trong specs.md.

**Quy ước ID:** `SS-{nn}` — mỗi SS là một phân hệ/module trong kiến trúc backend hoặc hệ thống.
**Quy ước Endpoint (REST API Naming Convention):** Tất cả các public API của Backend có **Base Path là `/api`** (không dùng `/api/v1`; khớp các controller hiện có như `/api/auth`, `/api/collections`, `/api/topics`). Endpoint trong các bảng dưới ghi tương đối so với base path. Luôn dùng danh từ số nhiều và gom nhóm theo prefix (VD: `/api/me/quizzes`). Tài liệu này mô tả trách nhiệm phân hệ; contract chi tiết xem controller thực tế (VD: `QuizController`). Route `/api/v1/detect` là route nội bộ của Python AI service, không thuộc public API Backend.

---

## Tổng quan phân hệ

Hệ thống SnapVocab được chia thành **18 phân hệ** thuộc 5 lớp chức năng:

```text
┌──────────────────────────────────────────────────────────────────────────────────────────┐
│                                   HỆ THỐNG SNAPVOCAB                                     │
│                                                                                          │
│  ═══════════════════════ LỚP PRESENTATION (Client) ══════════════════════════            │
│  ┌────────────────────────┐  ┌────────────────────────┐                                  │
│  │  SS-01: MOBILE APP     │  │  SS-02: ADMIN CMS      │                                  │
│  │  (React Native/Expo)   │  │  (Web App Dashboard)   │                                  │
│  └────────────┬───────────┘  └────────────┬───────────┘                                  │
│               │                            │                                              │
│  ═══════════════════════ LỚP IDENTITY & SECURITY ════════════════════════════            │
│  ┌────────────────────────────────────────────────────────┐                               │
│  │  SS-03: IDENTITY (Auth, User, Profile, JWT, OTP)       │                               │
│  └────────────────────────┬───────────────────────────────┘                               │
│                            │                                                              │
│  ═══════════════════════ LỚP DOMAIN CHÍNH ═══════════════════════════════════            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐              │
│  │  SS-04:      │  │  SS-05:      │  │  SS-06:      │  │  SS-07:          │              │
│  │  DICTIONARY  │  │  TOPIC       │  │  RECOGNITION │  │  AI SERVICE      │              │
│  │  (Từ điển)   │  │  (Chủ đề)    │  │  (Orchestr.) │  │  (Florence-2)    │              │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  └──────────────────┘              │
│         │                 │                  │                                            │
│  ┌──────┴─────────────────┴──────────────────┴────────────────────────────┐               │
│  │  SS-08: VOCABULARY (Topic / TopicItem — Personal Vocabulary)           │               │
│  └───────────────────────────┬────────────────────────────────────────────┘               │
│                               │                                                          │
│  ═══════════════════════ LỚP LEARNING ENGINE ════════════════════════════════            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐              │
│  │  SS-09:      │  │  SS-10:      │  │  SS-11:      │  │  SS-12:          │              │
│  │  FLASHCARD   │  │  QUIZ        │  │  SRS         │  │  PROGRESS        │              │
│  │  & TEMPLATE  │  │              │  │  (FSRS)      │  │  TRACKING        │              │
│  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────────┘              │
│                                                                                          │
│  ═══════════════════════ LỚP ENGAGEMENT & INFRA ═════════════════════════════            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐              │
│  │  SS-13:      │  │  SS-14:      │  │  SS-15:      │  │  SS-16:          │              │
│  │  GAMIFICATION│  │  SHOP        │  │  NOTIFICATION│  │  STORAGE         │              │
│  │  (XP,Coin,   │  │  (Vật phẩm)  │  │  (Push/      │  │  (Object         │              │
│  │  Badge,      │  │              │  │   In-app)    │  │   Storage)       │              │
│  │  Mission)    │  │              │  │              │  │                  │              │
│  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────────┘              │
│                                                                                          │
│  ┌──────────────┐  ┌──────────────┐                                                      │
│  │  SS-17:      │  │  SS-18:      │                                                      │
│  │  ADMIN       │  │  API DOCS    │                                                      │
│  │  (Dashboard) │  │  (OpenAPI)   │                                                      │
│  │  └──────────────┘  └──────────────┘                                                      │
└──────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## SS-01: Mobile App — Ứng dụng di động

### Mô tả

Giao diện người dùng chính của hệ thống. Cung cấp trải nghiệm học từ vựng trên thiết bị di động: camera/gallery, tra cứu từ điển, flashcard, quiz, SRS, gamification và quản lý hồ sơ cá nhân.

### Công nghệ

| Thành phần       | Công nghệ                          |
| ---------------- | ---------------------------------- |
| Framework        | React Native / Expo                |
| Ngôn ngữ         | TypeScript                         |
| Navigation       | Expo Router                        |
| State management | Tùy chọn (Context / Zustand / TQ)  |
| API Client       | Axios / Fetch + interceptor JWT    |

### Chức năng chính

- Màn hình Welcome/Onboarding, đăng ký, đăng nhập, OTP verify
- Hồ sơ cá nhân, avatar upload
- Camera capture, gallery pick, gửi ảnh nhận diện
- Nút nổi quét màn hình (Android overlay bubble — Could)
- Tra cứu từ điển (text + voice), duyệt Collection/Topic
- My Vocabulary (danh sách Topic/TopicItem cá nhân), word detail
- Flashcard study session, render theo cấu hình Topic Template
- Quiz (MCQ, matching, fill blank)
- SRS review session, FSRS rating
- Progress dashboard, streak, accuracy
- Leaderboard, missions, badges, shop
- Thông báo in-app, cấu hình push notification
- Settings

### Trace

- FR: FR-01 → FR-12 (consumer)
- BF: BF-01 → BF-13

### Milestone

- M1: Auth, Profile, Dictionary, Topic, Vocab, Flashcard cơ bản
- M2: Camera/Scan, Scan result
- M3: Quiz, SRS, Progress, Notification
- M4: Gamification, Leaderboard, Shop

---

## SS-02: Admin CMS — Dashboard quản trị

### Mô tả

Web application nội bộ (tách biệt với Mobile App) dành cho Admin quản lý người dùng, từ vựng, chủ đề, gamification, card template và xem thống kê hệ thống.

### Công nghệ

| Thành phần | Công nghệ          |
| ---------- | ------------------- |
| Platform   | Web App nội bộ      |
| Auth       | JWT (role ROLE_ADMIN) |

### Chức năng chính

- Quản lý người dùng: list, search, ban/unban, reset password
- Quản lý từ điển: CRUD Word/Definition/Translation/Pronunciation, soft-delete
- Quản lý Collection/Topic: cấu trúc chủ đề, TopicItem, thuộc tính EAV
- Import dữ liệu từ vựng hàng loạt (CSV/Excel)
- Quản lý Topic Template hệ thống
- Quản lý gamification: Missions, Badges, Shop Items, XP config (Badges: release tiếp theo có Admin xem, sửa hiển thị, Bật/Tắt — [badges.md](../decisions/badges.md) PD-BDG-10, PD-BDG-13a)
- Xem Feedback/báo lỗi từ người dùng
- Dashboard thống kê: users active, lượt dùng AI, dung lượng storage

### Trace

- FR: FR-13
- BF: BF-14

### Milestone

- M4 (có thể parallel, không block M1–M3)

---

## SS-03: Identity — Xác thực & Quản lý người dùng

### Mô tả

Quản lý toàn bộ vòng đời tài khoản: đăng ký, xác thực email/OTP, đăng nhập (mật khẩu + sinh trắc học), quản lý phiên JWT, khôi phục mật khẩu và hồ sơ cá nhân. Cung cấp identity context cho tất cả phân hệ khác.

### Entities

| Entity         | Mô tả                                                                       |
| -------------- | ---------------------------------------------------------------------------- |
| `User`         | Tài khoản người dùng (name, email, hashedPassword, avatarUrl, status, role)  |
| `Authority`    | Quyền/vai trò: ROLE_LEARNER, ROLE_ADMIN                                     |
| `RefreshToken` | Token làm mới phiên đăng nhập; lưu trong Redis (`refresh_token:<token>` → email), thu hồi bằng cách xóa key |
| `UserSettings` | Cài đặt của Learner: uiLanguage, theme, dailyGoal, srsReminderAt, pushEnabled (bảng `user_settings`) |
| `OtpToken`     | Mã OTP xác thực (code, userId, type, expiresAt, used, attemptCount)          |

### Chức năng chính

- Đăng ký tài khoản (email, password, tên hiển thị)
- Xác thực email/OTP (TTL ≤ 10 phút, max 5 lần, resend ≥ 60s, one-time)
- Đăng nhập (email/password → Access Token + Refresh Token)
- Đăng nhập vân tay/sinh trắc học (Should)
- Refresh token (rotate, revoke on logout)
- Đăng xuất (revoke refresh token)
- Khôi phục mật khẩu (OTP/link reset)
- Xem/cập nhật hồ sơ cá nhân (tên, avatar)
- Cung cấp user identity + role cho Spring Security filter chain

### API Endpoints

| Method | Endpoint                    | Mô tả                                    | Auth     |
| ------ | --------------------------- | ----------------------------------------- | -------- |
| GET    | `/app-config`               | Cấu hình app (minSupportedAppVersion)    | Public   |
| POST   | `/auth/register`            | Đăng ký tài khoản mới                    | Public   |
| POST   | `/auth/verify-otp`          | Xác thực OTP                              | Public   |
| POST   | `/auth/resend-otp`          | Gửi lại OTP                               | Public   |
| POST   | `/auth/login`               | Đăng nhập                                 | Public   |
| POST   | `/auth/refresh`             | Làm mới access token                      | Public   |
| POST   | `/auth/logout`              | Đăng xuất (revoke refresh token)          | Learner  |
| POST   | `/auth/forgot-password`     | Yêu cầu reset mật khẩu                   | Public   |
| POST   | `/auth/reset-password`      | Đặt mật khẩu mới                          | Public   |
| GET    | `/users/me`                 | Xem hồ sơ cá nhân                         | Learner  |
| PUT    | `/users/me`                 | Cập nhật hồ sơ (firstName, lastName, bio) | Learner  |
| GET    | `/users/me/settings`        | Cài đặt cá nhân (MH-PROFILE-03)           | Learner  |
| PUT    | `/users/me/settings`        | Cập nhật cài đặt (partial update)         | Learner  |
| POST   | `/auth/change-password`     | Đổi mật khẩu; đăng xuất thiết bị khác     | Learner  |

### Business Rules

1. Mật khẩu hash ở backend, không lưu plaintext.
2. OTP TTL ≤ 10 phút, max 5 lần thử, resend cooldown ≥ 60s, không tái sử dụng.
3. JWT + role-based access. API cá nhân yêu cầu JWT hợp lệ.
4. Refresh token revoke khi logout hoặc rủi ro bảo mật.
5. Sai credential → generic message, không tiết lộ email tồn tại.

### Trace

- FR: FR-01
- BF: BF-01, BF-02, BF-03, BF-04

### Milestone: M1

---

## SS-04: Dictionary — Từ điển & Tra cứu từ vựng

### Mô tả

Quản lý cơ sở dữ liệu từ vựng Anh-Việt (357,729+ từ). Cung cấp API tra cứu, word detail và ánh xạ nhãn AI sang từ vựng. Là nguồn dữ liệu chính cho toàn bộ luồng học tập.

### Entities

| Entity           | Mô tả                                                                |
| ---------------- | --------------------------------------------------------------------- |
| `Word`           | Từ vựng gốc trong dictionary (word, pos)                              |
| `Definition`     | Định nghĩa/giải thích của từ                                          |
| `Translation`    | Bản dịch/nghĩa tiếng Việt                                            |
| `Pronunciation`  | Phiên âm IPA, audio URL                                              |
| `WordDefinition` | Liên kết word ↔ definition (hỗ trợ nhiều nghĩa/loại từ)              |
| `WordRelation`   | Quan hệ synonym/antonym/related words                                 |
| `ObjectWordMapping` | Ánh xạ nhãn AI pipeline → Word (xử lý từ điển Anh-Việt thiếu mục) |

### Chức năng chính

- Tra cứu từ vựng bằng văn bản (text search, p95 < 500ms cho từ phổ biến)
- Tra cứu giọng nói — Should: mobile dùng **STT on-device** (`expo-speech-recognition`) capture tiếng Việt → text → gửi lên `/words/search`; backend chỉ cần reverse-lookup bảng Translation (ý Việt → Word). **Không cần STT engine, translate API phía backend.** (ARC-12)
- Xem word detail: nghĩa tiếng Việt, phiên âm IPA, phát âm, loại từ
  - **Phát âm:** API trả `audioUrl` (nullable, từ DB minhqnd); nếu null → mobile fallback TTS on-device (`expo-speech`). Không cần TTS server, không thay đổi DB schema. (ARC-12)
- Hiển thị nhiều nghĩa/POS theo nhóm
- Hiển thị synonym/antonym/ví dụ (nếu dữ liệu hỗ trợ) — Could
- Ánh xạ label từ AI service sang Word (tra cứu trực tiếp + mapping/synonym)
- Admin CRUD từ vựng, definition, translation, pronunciation (soft-delete)
- Import dữ liệu từ vựng hàng loạt (CSV/Excel)

### API Endpoints

| Method    | Endpoint                        | Mô tả                                      | Auth    |
| --------- | ------------------------------- | ------------------------------------------- | ------- |
| GET       | `/words/search`                 | Tra cứu từ vựng (text, voice result)        | Learner |
| GET       | `/words/{id}`                   | Chi tiết từ vựng                             | Learner |
| GET       | `/words/by-label/{label}`       | Ánh xạ nhãn AI → word detail                | System  |
| GET/POST/PUT/DELETE | `/admin/words`        | Admin CRUD từ vựng                           | Admin   |
| POST      | `/admin/words/import`           | Import hàng loạt                             | Admin   |

### Sub-components

```text
Dictionary
  ├── WordSearchService         — Text search, ranking, cache Redis top words
  ├── VoiceLookupService        — Reverse-lookup bảng Translation (tiếng Việt → Word); **không** gọi STT hay translate API; STT được thực hiện on-device bằng expo-speech-recognition (ARC-12)
  ├── WordDetailService         — Aggregate word + definitions + translations + pronunciations; `audioUrl` nullable
  ├── ObjectWordMappingService  — Ánh xạ AI label → Word (synonym/mapping table)
  ├── DictionaryImportService   — Batch import CSV/Excel
  └── DictionaryAdminService    — CRUD + soft-delete
```

### Trace

- FR: FR-03, FR-13.02, FR-13.03
- BF: BF-05, BF-06 (ánh xạ), BF-14

### Milestone: M1

---

## SS-05: Topic — Chủ đề & Bộ sưu tập học tập

### Mô tả

Quản lý bộ sưu tập (Collections) và chủ đề (Topics) từ vựng theo mô hình EAV linh hoạt. Cho phép Learner duyệt và học từ theo chủ đề có sẵn.

### Entities

| Entity                    | Mô tả                                                                         |
| ------------------------- | ------------------------------------------------------------------------------ |
| `Collection`              | Tập hợp chủ đề lớn (VD: TOEIC Words, Animals)                                 |
| `Topic`                   | Chủ đề cụ thể, hỗ trợ phân cấp (parent_id), thuộc Collection                  |
| `TopicItem`               | Phần tử nội dung (từ vựng/cụm từ) thuộc Topic                                 |
| `Schema`                  | Data contract thuộc tính mà Topic sử dụng (`topics.schema_id`)                 |
| `SchemaAttributeGroup`    | Nhóm thuộc tính của Schema                                                     |
| `SchemaAttribute`         | Định nghĩa thuộc tính (VD: Nghĩa tiếng Việt, Phiên âm, Ví dụ, Audio)         |
| `TopicItemAttributeGroup` | Instance nhóm thuộc tính của một TopicItem                                     |
| `TopicItemAttributeValue` | Giá trị thực tế của `SchemaAttribute` cho từng TopicItem                       |

### Chức năng chính

- Duyệt danh sách Collections
- Xem Topics theo Collection (hỗ trợ phân cấp parent/child)
- Xem TopicItems kèm thuộc tính EAV (nghĩa, phiên âm, ví dụ, audio)
- Sao chép/lưu TopicItem vào Topic cá nhân (source = TOPIC)
- Admin CRUD Collection/Topic/TopicItem và thuộc tính

### API Endpoints

| Method    | Endpoint                                | Mô tả                                    | Auth    |
| --------- | --------------------------------------- | ----------------------------------------- | ------- |
| GET       | `/collections`                          | Danh sách Collections                     | Learner |
| GET       | `/collections/{id}/topics`              | Topics trong Collection                   | Learner |
| GET       | `/topics/{id}`                          | Chi tiết Topic + children                 | Learner |
| GET       | `/topics/{id}/items`                    | TopicItems + attributes                   | Learner |
| GET/POST/PUT/DELETE | `/admin/collections`          | Admin CRUD Collection                     | Admin   |
| GET/POST/PUT/DELETE | `/admin/topics`               | Admin CRUD Topic                          | Admin   |
| GET/POST/PUT/DELETE | `/admin/topic-items`          | Admin CRUD TopicItem + attributes         | Admin   |

### Trace

- FR: FR-03 (topic browse), FR-04.01 (save from topic), FR-13.02
- BF: BF-05 (luồng chủ đề)

### Milestone: M1

---

## SS-06: Recognition — Orchestration nhận diện ảnh

### Mô tả

Phân hệ backend phía Spring Boot chịu trách nhiệm orchestrate luồng nhận diện ảnh: cấp URL upload, kiểm tra quota, xếp hàng job, gọi AI service, lọc kết quả, ánh xạ sang từ vựng và trả kết quả khi mobile poll. **Không** chạy model AI trực tiếp.

### Entities

| Entity | Mô tả |
| ------ | ----- |
| `ScanRequest` (`scan_requests`) | Một lượt scan: user, objectKey, status, errorCode, result_json (box từ AI), modelVersion, detectionCount, processingTimeMs, startedAt/finishedAt, version. Cũng là nguồn đếm quota. Xem [database.md §5](../db/database.md). |
| `ScanDetectionsDTO` | Nội dung `result_json`: `imageWidth`, `imageHeight`, `detections[]` (label, headword, source, reliability, box). Không phải bảng riêng. |

### Chức năng chính

- Cấp presigned URL upload dưới `scans/{userId}/` (chỉ jpeg/png/webp)
- Kiểm tra `objectKey` thuộc Learner, ảnh đã upload, ≤ 10MB — **trước** khi tính quota
- Kiểm tra quota/ngày bằng cách đếm `scan_requests` (status ≠ FAILED) dưới khóa Redisson theo user
- Xếp hàng job (1 worker, tối đa 3 job chờ); đầy → `AI_QUEUE_FULL`
- Gọi FastAPI AI service qua HTTP nội bộ (`X-Request-Id`, `X-Service-Token`, timeout 60s)
- Ánh xạ lỗi AI thành mã lỗi scan (`INVALID_IMAGE`, `AI_UNAVAILABLE`, `AI_TIMEOUT`, `AI_ERROR`)
- Lọc lần cuối theo `scan.min-reliability`; lưu box vào `result_json`
- Khi poll: ánh xạ label → Word (tra nhãn, rồi `headword`) và trả kết quả
- Bộ quét: đánh dấu `INTERRUPTED` job mất khi restart hoặc quá thời gian tối đa
- Log `requestId` (MDC), `modelVersion`, số object, thời gian xử lý

### API Endpoints

| Method | Endpoint | Mô tả | Auth |
| ------ | -------- | ----- | ---- |
| POST | `/scan/upload-url` | Body `{contentType}` → `{uploadUrl, objectName, contentType, expiredAt}` | Learner |
| POST | `/scan` (`application/json`) | Body `{objectKey}` → `202 {requestId, status: PENDING}` | Learner |
| GET | `/scan/{requestId}` | `{requestId, status, errorCode, createdAt, finishedAt, result}`; `result = {imageWidth, imageHeight, items[]}` khi `DONE`. Scan của người khác trả 404 | Learner |
| GET | `/scan/quota` | `{limit, used, remaining, resetAt}` | Learner |
| POST | `/scan` (`multipart/form-data`) | **Deprecated** — endpoint đồng bộ cũ, field `file`, trả kết quả ngay (kèm ảnh vẽ sẵn box nếu AI bật). Vẫn tính quota | Learner |
| GET | `/scan/history` | Lịch sử scan của Learner (Should — chưa triển khai) | Learner |

Mỗi phần tử `items[]`: `label`, `score`, `source`, `reliability`, `box {x1, y1, x2, y2}`, `word` (LookupResult, `null` nếu không có trong từ điển). Mã lỗi trả trong `RestResponse.error`; riêng `QUOTA_EXCEEDED` kèm `data = {limit, used, remaining, resetAt}`.

### Sub-components

```text
Recognition (Backend)
  ├── ScanController        — /api/scan: upload-url, submit, poll, quota, endpoint đồng bộ cũ
  ├── ScanServiceImpl       — Điều phối: kiểm tra key/size → quota → enqueue → 202 + requestId
  ├── ScanQuotaService      — Đếm scan_requests trong ngày dưới khóa Redisson; tạo ScanRequest
  ├── ScanJobQueue          — ThreadPoolTaskExecutor riêng (không phải Spring bean, để @Async mail không bị ảnh hưởng)
  ├── ScanWorker            — PENDING → PROCESSING → DONE/FAILED, mỗi bước một transaction ngắn
  ├── AiDetectionService    — HTTP client gọi AI, ánh xạ lỗi AI → ScanErrorCode
  ├── ScanResultAssembler   — Lọc theo reliability; ánh xạ label/headword → Word (delegate SS-04)
  ├── ScanRequestSweeper    — @Scheduled + lúc khởi động: đánh dấu INTERRUPTED job kẹt
  └── ScanObjectKeys        — Quy ước key scans/{userId}/{uuid}.{ext}, kiểm tra quyền sở hữu
```

### Trace

- FR: FR-02
- BF: BF-06

### Milestone: M2

---

## SS-07: AI Service — Pipeline nhận diện từ vựng mở

### Mô tả

Service **độc lập** (Python FastAPI) chạy pipeline nhận diện từ vựng mở (open-vocabulary) dựa trên Florence-2 ở chế độ zero-shot. Nhận đường dẫn ảnh từ backend, trả danh sách đối tượng đã lọc theo từ điển. Chạy trên RunPod Serverless GPU; không dùng SAM, CLIP. Chi tiết: [ai_recognition.md](../decisions/ai_recognition.md).

### Công nghệ

| Thành phần | Công nghệ |
| ---------- | --------- |
| Framework | Python FastAPI, Uvicorn 1 process |
| Models | Florence-2-large (production); Florence-2-base chỉ để chạy thử trên CPU |
| Pipeline production | `<OD>` toàn ảnh + `<OD>` trên 4 ô + self-grounding (4 lượt generate); dense caption / từ vựng nền tắt |
| Phần cứng | RunPod Serverless GPU 16–24 GB, scale-to-zero; T4 trung bình 5,565 s/ảnh |
| Đồng thời | 1 ảnh tại một thời điểm (semaphore) |

### Chức năng chính

- Nhận `image_url` (presigned GET của MinIO) từ backend rồi tự tải ảnh (không nhận trực tiếp từ mobile); kiểm tra `X-Service-Token` nếu đặt `SERVICE_TOKEN`
- Xoay ảnh theo EXIF, resize cạnh dài ≤ 1.400 px
- Florence-2-large: `<OD>` toàn ảnh + `<OD>` trên 4 ô + self-grounding; làm sạch nhãn bằng WordNet/NLTK
- Loại box quá nhỏ/quá lớn; lọc nhãn theo từ điển (WordNet); NMS 2 tầng; 1 box / nhãn
- Gắn `headword` (từ cuối, dạng số ít) và `reliability` (theo `source`)
- Không có vật thể → danh sách rỗng, **không** phải lỗi
- Lỗi có cấu trúc: `INVALID_REQUEST`, `INVALID_IMAGE`, `UNAUTHORIZED`, `MODEL_NOT_READY`, `QUEUE_FULL`, `MODEL_ERROR`
- Chế độ bất đồng bộ: nhận job, xử lý xong gọi webhook backend có chữ ký HMAC-SHA256
- Logging: `request_id`, `model_version`, số object, thời gian xử lý

### API Endpoints (Internal)

| Method | Endpoint | Mô tả |
| ------ | -------- | ----- |
| POST | `/api/v1/detect-url` | Nhận `{image_url}`, trả danh sách detected objects (đồng bộ) |
| POST | `/api/v1/detect-async` | Nhận `{request_id, image_url, callback_url}`, trả `202 QUEUED`, gọi webhook khi xong |
| POST | `/api/v1/detect` | Nhận ảnh multipart (field `file`); chỉ cho endpoint đồng bộ cũ |
| GET | `/health` | Trạng thái nạp model, `model_version`, `gpu_available` |
| GET | `/ping` | Health check cho RunPod load balancer |

### Output Schema

```json
{
  "request_id": "3f2a9c1e-...",
  "model_version": "Florence-2-base/od+self",
  "processing_time_ms": 21450,
  "detections": [
    {
      "label": "coffee mug",
      "headword": "mug",
      "score": 0.9,
      "source": "od",
      "reliability": "HIGH",
      "box": { "x1": 120, "y1": 80, "x2": 350, "y2": 420 }
    }
  ],
  "labels": ["coffee mug"],
  "annotated_image_base64": null,
  "annotated_image_mime": null,
  "image_width": 900,
  "image_height": 1200
}
```

Lỗi: `{"error": {"code": "INVALID_IMAGE", "message": "..."}}`. Chi tiết contract ở [server.md §5.3](../sa/server.md).

### Trace

- FR: FR-02.05, FR-02.06
- BF: BF-06 (bước 8–10)
- Phụ lục A (specs.md §12)

### Milestone: M2

### Ghi chú

- AI service nằm trong mạng nội bộ; dùng `SERVICE_TOKEN` nếu cổng ra được mạng ngoài.
- Endpoint nội bộ tách rõ với endpoint public/mobile.
- MVP dùng zero-shot; fine-tune LoRA là hướng mở rộng (ngoài phạm vi MVP).

---

## SS-08: Vocabulary — Từ vựng cá nhân (Topic / TopicItem)

### Mô tả

Phân hệ quản lý từ vựng cá nhân của Learner theo mô hình `Collection (loại USER) → Topic → TopicItem`. UI "My Vocabulary / từ đã lưu" = danh sách TopicItem trong Topic của Learner. Không duy trì entity song song `Deck`/`Note`/`Card`/`SavedWord`/`UserWord`.

### Entities

| Entity                         | Mô tả                                                                         |
| ------------------------------ | ----------------------------------------------------------------------------- |
| `Collection`                   | Bộ sưu tập chủ đề (type USER hoặc SYSTEM)                                    |
| `Topic`                        | Chủ đề học tập cá nhân của Learner, có thể phân cấp cha-con                  |
| `TopicItem`                    | Đơn vị từ vựng lưu vào Topic (wordId, text, phonetic, audio, meaning...)     |
| `TopicItemAttributeValue`      | Giá trị thuộc tính động EAV của TopicItem                                     |

### Chức năng chính

- Tạo/xem/xóa Topic trong Collection cá nhân (owner-only)
- Lưu từ → tạo TopicItem (từ scan, dictionary, hoặc topic hệ thống) + tự động khởi tạo FsrsRecord (SS-09/SS-11)
- Unique per Topic: không lưu từ trùng trong cùng Topic
- Xem danh sách từ (My Vocabulary)
- Lọc/sắp xếp theo UI state (new/learning/reviewing/mastered) suy từ FSRS, ngày lưu, độ khó, ngày ôn
- Xóa/archive TopicItem (FsrsRecord tương ứng bị xóa/ẩn, Word gốc trong từ điển không bị xóa)
- Gắn nguồn (source): SCAN, DICT, TOPIC

### API Endpoints

| Method | Endpoint                    | Mô tả                                      | Auth    |
| ------ | --------------------------- | ------------------------------------------ | ------- |
| GET    | `/collections`              | Danh sách Collection của Learner           | Learner |
| POST   | `/collections`              | Tạo Collection mới                         | Learner |
| GET    | `/topics`                   | Danh sách Topic của Learner                | Learner |
| POST   | `/topics`                   | Tạo Topic mới                              | Learner |
| PUT    | `/topics/{id}`              | Cập nhật Topic                             | Learner |
| DELETE | `/topics/{id}`              | Xóa Topic                                  | Learner |
| GET    | `/topics/{id}/items`        | Danh sách TopicItem trong Topic (lọc/sắp xếp) | Learner |
| POST   | `/topics/{id}/items`        | Lưu từ mới (tạo TopicItem + FsrsRecord)    | Learner |
| GET    | `/topic-items/{id}`         | Chi tiết TopicItem                         | Learner |
| DELETE | `/topic-items/{id}`         | Xóa TopicItem                              | Learner |

### Trace

- FR: FR-04, FR-05.01
- BF: BF-07

### Milestone: M1 (cơ bản), M2 (từ scan)

---

## SS-09: Flashcard & Template — Thẻ học & Topic Template

### Mô tả

Quản lý cấu hình hiển thị thẻ học thông qua `Template` thuộc `Schema`; `Topic` chọn template qua `active_template_id` (chi tiết: [decisions/custom_card.md](../decisions/custom_card.md)). Template gồm các phần tử `TemplateElement` (mặt thẻ `side`: `CardSide` `FRONT`/`BACK`) và trường dữ liệu `TemplateField` với vai trò ngữ nghĩa `SemanticRole` (`TARGET_WORD`, `DEFINITION`, `NATIVE_TRANSLATION`, `EXAMPLE_SENTENCE`, `AUDIO`, `IMAGE`). Phiên học flashcard nạp các TopicItem và cập nhật FsrsRecord theo đánh giá của Learner.

### Entities

| Entity            | Mô tả                                                                             |
| ----------------- | ---------------------------------------------------------------------------------- |
| `Template`        | Mẫu thẻ học thuộc Schema (`schema_id`, `code`, `is_default`); Topic chọn qua `active_template_id` |
| `TemplateElement` | Phần tử bố cục (type: `FIELD`, `SECTION_BREAK`, `COLUMN_BREAK`; `position`; `side`: `CardSide`) |
| `TemplateField`   | Trường dữ liệu ánh xạ `SchemaAttribute` với `SemanticRole` và cấu hình hiển thị    |
| `FsrsRecord`      | Trạng thái và tham số SRS của từ học (card_state, due, stability, difficulty...)  |

### Chức năng chính

- Khởi tạo FsrsRecord (card_state=NEW) khi TopicItem được tạo trong Topic
- System Templates: đã seed `STANDARD`, `LISTENING`, `REVERSE` (theo `code`); các template khác trong backlog (Spelling, Image Vocab...) là PLANNED
- Custom Templates: Cấu hình phần tử giao diện (TemplateElement) và trường dữ liệu (TemplateField) với SemanticRole gắn cho Topic
- Render thẻ học linh hoạt theo cấu hình template của Topic (ẩn field thiếu dữ liệu, không vỡ layout)
- Study session: hiển thị TopicItem theo template → Learner tương tác → submit FSRS rating
- Cập nhật trực tiếp thông số FSRS trên FsrsRecord (card_state, due, stability, difficulty, reps, lapses)
- Hỗ trợ học hàng loạt và sync queue cục bộ (batch rating)

### API Endpoints

| Method | Endpoint                                  | Mô tả                                        | Auth    |
| ------ | ----------------------------------------- | -------------------------------------------- | ------- |
| Method | Endpoint                                              | Mô tả                                        | Auth    | Trạng thái |
| ------ | ----------------------------------------------------- | -------------------------------------------- | ------- | ---------- |
| PUT    | `/topics/{topicId}/active-template/{templateId}`      | Đổi template (chế độ học) cho Topic          | Learner | Đã implement |
| POST   | `/topics/{topicId}/schema/fork`                       | Fork Schema + Templates cho Topic            | Learner | Đã implement |
| GET/PUT | `/templates/{id}`, `/schemas/{schemaId}/templates`   | Xem / cập nhật layout template               | Learner | PLANNED |
| GET    | `/topics/{topicId}/study-session`                     | Lấy TopicItem cần học (new + due)            | Learner | PLANNED |
| POST   | `/fsrs-records/{id}/review`                           | Submit FSRS rating                           | Learner | PLANNED |
| POST   | `/reviews/batch`                                      | Sync batch rating từ local queue             | Learner | PLANNED |
| GET    | `/admin/templates`                                    | Admin quản lý System Templates               | Admin   | PLANNED |

Chi tiết: [decisions/custom_card.md](../decisions/custom_card.md) §7.

### Sub-components

```text
Flashcard & Template
  ├── TemplateService         — Quản lý Template, TemplateElement, TemplateField (SemanticRole)
  ├── StudySessionService     — Build study queue (new + due), quản lý phiên học
  ├── FsrsService             — Thuật toán FSRS: card_state, due, stability, difficulty
  └── CardRendererConfig      — Ánh xạ SemanticRole sang UI elements cho mobile
```

### Trace

- FR: FR-05, FR-13.07
- BF: BF-08

### Milestone: M1 (flashcard cơ bản), M3 (template system)

---

## SS-10: Quiz — Kiểm tra từ vựng

> **Canonical:** [decisions/quiz.md](../decisions/quiz.md) · API: `QuizController` · DB: [database.md](../db/database.md) §Quiz.

### Mô tả

Sinh Quiz session từ TopicItem trong Topic, chấm **incremental** từng interaction (MCQ/FILL_BLANK: từng câu; MATCHING: từng cặp), finalize session khi complete và lưu lịch sử.

### Trách nhiệm

- **Generation:** resolve dữ liệu TopicItem qua `Topic.activeTemplate → TemplateField.semanticRole → SchemaAttribute → TopicItemAttributeValue`; không phụ thuộc tên `SchemaAttribute`. Sinh câu hỏi/cặp và đáp án nhiễu (cùng Topic, không trùng nghĩa); số câu ∈ {5, 10, 20}; item hợp lệ < số câu → lỗi `QUIZ_INSUFFICIENT_ELIGIBLE_ITEMS`, không tạo Quiz nhỏ hơn.
- **Grading:** chấm từng câu (MCQ, FILL_BLANK) và từng cặp (MATCHING) ngay khi nhận; ghi nhận kết quả; không tiết lộ đáp án trước khi chấm.
- **Finalize:** `complete` tổng hợp summary từ kết quả đã chấm, phát sự kiện cho Progress / Gamification; cập nhật progress Daily Mission đồng bộ trong cùng transaction ([daily_mission.md](../decisions/daily_mission.md) §6).
- **Idempotency:** check / pair attempt / complete dùng `Idempotency-Key`; retry không chấm hoặc cộng trùng.
- `QuizMode` = `MCQ | MATCHING | FILL_BLANK`; `QuizDirection` = `EN_VI | VI_EN`. `LISTENING` là Template flashcard, không phải Quiz Mode.
- **Duration (D15):** khi COMPLETED, tính `durationSeconds = completedAt - createdAt` server-side và trả trong `QuizResultDTO`; không nhận duration từ client.
- **Session TTL (D17):** `IN_PROGRESS` resume được 24h kể từ `createdAt`; quá hạn chuyển `EXPIRED` bằng lazy expiration (kiểm tra trong request, không cron) và trả `QUIZ_SESSION_EXPIRED` (HTTP 410) cho mọi resume/check/attempt/complete/cancel. History expire batch trước khi map DTO.

### Entities

PLANNED — tên entity/bảng chưa chốt; persistence contract ở [database.md](../db/database.md) §Quiz.

### API Endpoints

Xem `QuizController` (base `/api`: `/api/me/quizzes`, `/api/questions/{questionId}/check`, `/api/me/quizzes/{quizId}/rounds/{roundNo}/attempts`).

### Trace

- FR: FR-06
- BF: BF-09

### Milestone: M3

---

## SS-11: SRS — Spaced Repetition System (FSRS)

### Mô tả

Quản lý hàng đợi ôn tập theo thuật toán FSRS (Free Spaced Repetition Scheduler). Tính toán lịch ôn dựa trên kết quả recall của FsrsRecord, ưu tiên từ quá hạn.

### Chức năng chính

- Tính Daily Review Queue: FsrsRecord có `due <= now`, ưu tiên overdue
- Learner đánh giá recall (Again, Hard, Good, Easy)
- Cập nhật FSRS trên FsrsRecord: card_state, due, stability, difficulty, reps, lapses
- Recall tốt → interval tăng; recall kém → interval giảm hoặc đưa về LEARNING/RELEARNING theo FSRS
- Hiển thị số từ cần ôn trên Home (daily due count)
- Reset/archive từ vựng (Could)

### API Endpoints

| Method | Endpoint                             | Mô tả                                       | Auth    |
| ------ | ------------------------------------ | -------------------------------------------- | ------- |
| GET    | `/reviews/queue`                     | Daily review queue (due FsrsRecords)         | Learner |
| GET    | `/reviews/summary`                   | Tổng quan: due count, overdue count          | Learner |
| POST   | `/topic-items/{id}/review`           | Submit rating (shared with SS-09)            | Learner |
| POST   | `/reviews/batch`                     | Sync batch rating từ local queue             | Learner |
| POST   | `/topic-items/{id}/reset`            | Reset SRS về NEW (Could)                     | Learner |

### Ghi chú

- SRS logic tích hợp chặt với SS-09 (FsrsRecord entity + FsrsService). Tách SS vì trách nhiệm nghiệp vụ khác nhau: SS-09 quản lý study session / template, SS-11 quản lý review scheduling.
- FSRS parameters: card_state (NEW/LEARNING/REVIEW/RELEARNING/SUSPENDED), due, stability, difficulty, reps, lapses.
- UI/progress state dùng map chuẩn FR-04: NEW→new; LEARNING/RELEARNING→learning; REVIEW `stability` <21 ngày→reviewing; REVIEW `stability` ≥21 ngày→mastered.

### Trace

- FR: FR-07
- BF: BF-10

### Milestone: M3

---

## SS-12: Progress — Tiến độ học tập

### Mô tả

Tổng hợp và hiển thị tiến độ học tập cá nhân: số từ, streak, accuracy, lịch sử hoạt động. Dữ liệu aggregate từ FsrsRecord, Quiz session đã complete, TopicItem count.

### Entities

| Entity             | Mô tả                                                                     |
| ------------------ | -------------------------------------------------------------------------- |
| `LearningProgress` | DTO aggregate (không phải bảng): totalWords, learnedCount, reviewingCount, masteredCount, dueCount, accuracy — query trực tiếp từ `fsrs_records` + `topic_items` |
| `LearningEvent`    | Bảng `learning_events` (append-only): sự kiện học hợp lệ (type, learningDate, metadata) — nguồn cho activity history ([database.md](../db/database.md) §3B) |

### Chức năng chính

- Tổng quan: số từ đã lưu, đã học, đang ôn, mastered theo learning-state map
- Streak: chuỗi ngày học liên tiếp (tăng khi hoàn thành điều kiện tối thiểu/ngày)
- Accuracy: tỷ lệ chính xác quiz/review
- Lịch sử hoạt động: ngày/tuần/tháng
- Home summary widget (progress ngắn gọn)
- Goal tracking (Could)
- Cập nhật sau mỗi hoạt động: lưu từ, flashcard review, quiz complete

Quy tắc aggregate (theo learning-state map, [specs.md](./specs.md) FR-04):

- `learnedCount` = số FsrsRecord có `state <> NEW` (`learning + reviewing + mastered`).
- `reviewingCount` = số FsrsRecord có UI state `reviewing` (`REVIEW`, `stability` < 21 ngày). UI label "Đang ôn" **chỉ** dùng số này.
- `masteredCount` = số FsrsRecord có UI state `mastered` (`REVIEW`, `stability` ≥ 21 ngày).
- `dueCount` = số FsrsRecord có `due <= now` — là **workload hiện tại**, không phải learning state; UI label "Cần ôn hôm nay".
- Ngày học tính theo `Asia/Ho_Chi_Minh` (GMT+7), cùng quy ước với Daily Mission.

Source of truth theo số liệu (không tính lại streak từ event khi gọi API):

| Số liệu | Source of truth |
| ------- | --------------- |
| Tổng số từ / learning state / due | `topic_items` + `fsrs_records` |
| Streak hiện tại / dài nhất | `users.streak_days`, `users.longest_streak_days`, `users.last_studied_at` |
| Activity chart ngày/tuần/tháng, lịch ngày học | `learning_events` (group theo `learning_date`) |
| Accuracy, số quiz đã hoàn thành | Quiz session đã complete + review event |

### API Endpoints

| Method | Endpoint                      | Mô tả                                     | Màn hình | Auth    |
| ------ | ----------------------------- | ------------------------------------------ | -------- | ------- |
| GET    | `/progress/summary`           | Learning state counts, dueCount, accuracy, số quiz đã hoàn thành | MH-STATS-01 | Learner |
| GET    | `/progress/streak`            | Streak hiện tại + dài nhất + `lastStudiedDate` | MH-STATS-01 | Learner |
| GET    | `/progress/history`           | Activity theo ngày/tuần/tháng (`?period=day\|week\|month&from&to`) | MH-STATS-01 | Learner |
| GET    | `/progress/home-widget`       | Summary ngắn gọn: saved/learned/mastered, dueCount, streak | MH-MAIN-01 | Learner |

XP và Level **không** thuộc Progress — xem `/gamification/xp` (SS-13).

### Trace

- FR: FR-08
- BF: BF-11

### Milestone: M3

---

## SS-13: Gamification — XP, Coin, Mission, Badge, Leaderboard

### Mô tả

Hệ thống tăng động lực học tập: điểm kinh nghiệm (XP), tiền ảo (Coin), nhiệm vụ (Mission), huy hiệu (Badge) và bảng xếp hạng (Leaderboard). Tất cả reward phải idempotent (event key).

### Entities

| Entity            | Mô tả                                                        |
| ----------------- | ------------------------------------------------------------- |
| `MissionTemplate` | Template nhiệm vụ ngày trong Mission Pool (category, triggerEvent, target, reward, weight, eligibility) |
| `UserDailyMission` | Nhiệm vụ ngày đã cấp cho Learner (slot 1–5, progress, status, claimedAt) |
| `UserDailyMissionProgressLog` | Dedupe progress theo `(mission, sourceKey)` |
| `UserDailyMissionClaim` | Claim reward từng mission (idempotencyKey, reward thực cấp) |
| `UserWordCredit` | Từ (hash chuẩn hóa) đã được tính cho `ADD_5_WORDS`, một lần trọn đời |
| `Badge`           | Định nghĩa huy hiệu (code, metric, threshold, iconKey, isActive) — [badges.md](../decisions/badges.md) §7.1 |
| `UserBadge`       | Huy hiệu Learner đã đạt (earnedAt = createdAt, seenAt)       |
| `UserBadgeWordCredit` | Từ khác nhau (hash chuẩn hóa) Learner từng tự thêm, cho metric `DISTINCT_WORDS_ADDED`; tách khỏi `UserWordCredit` |
| `ExperienceLog`   | Lịch sử cộng XP (baseAmount, bonusAmount, source, eventKey, boosterActivationId, timestamp) |
| `CoinTransaction` | Ledger coin (amount có dấu, balanceAfter, sourceType, referenceId, eventKey unique) |
| `LeaderboardEntry`| Bản ghi xếp hạng — **chưa thiết kế** (database.md chưa có bảng) |

### Chức năng chính

- **XP:** Cộng XP khi hoàn thành hoạt động học (idempotent — event key)
- **Coin:** Cộng coin khi claim reward nhiệm vụ ngày; trừ coin khi mua item
- **Mission:** Đúng 5 nhiệm vụ ngày (reset 00:00 GMT+7); progress cập nhật đồng bộ trong transaction của hành động (quiz complete, thêm từ, purchase, activate booster); manual claim reward từng nhiệm vụ. Không Chest, không thưởng tuần/tháng, không notification khi hoàn thành
- **Badge:** 12 badge cố định theo 4 metric; ghi nhận khi app gọi sync, nhận một lần, không thu hồi, không thưởng XP/Coin, không notification ([badges.md](../decisions/badges.md))
- **Leaderboard:** Xếp hạng theo Weekly XP; Redis sorted set / snapshot cache
- Admin cấu hình missions, XP rules. Badge catalog qua seed/migration trong release đầu (PD-BDG-10); release tiếp theo có Admin xem, sửa hiển thị, Bật/Tắt (PD-BDG-13a)

### API Endpoints

| Method | Endpoint                              | Mô tả                                       | Auth    |
| ------ | ------------------------------------- | -------------------------------------------- | ------- |
| GET    | `/gamification/xp`                    | Tổng XP, level hiện tại (derive từ `users.exp` + `levels`), XP tới level kế, recent `ExperienceLog` — phục vụ MH-STATS-02 và Home. Không có endpoint `/levels/current` riêng | Learner |
| GET    | `/me/wallet`                      | Balance coin và lịch sử giao dịch (cursor)   | Learner |
| GET    | `/me/daily-missions`                  | 5 nhiệm vụ hôm nay + progress + reward       | Learner |
| POST   | `/me/daily-missions/{id}/claim`       | Claim reward 1 nhiệm vụ (`Idempotency-Key`); contract: [daily_mission.md](../decisions/daily_mission.md) §8 | Learner |
| GET    | `/me/badges`                          | Danh sách badges (earned + progress), chỉ đọc; contract: [badges.md](../decisions/badges.md) §8.1 | Learner |
| POST   | `/me/badges/sync`                     | Ghi nhận badge đủ điều kiện + trả danh sách (§8.2) | Learner |
| POST   | `/me/badges/seen`                     | Đánh dấu badge mới đã xem (§8.3)             | Learner |
| GET    | `/leaderboards`                       | Bảng xếp hạng (period, type)                | Learner |
| GET/POST/PATCH | `/admin/mission-templates` | Admin quản lý Mission Pool; không PUT/DELETE (tắt bằng `isActive`); contract: [daily_mission.md](../decisions/daily_mission.md) §8.3 | Admin   |

Response `GET /gamification/xp` (level = bản ghi `levels` có `required_exp` lớn nhất ≤ `users.exp`):

```json
{
  "totalXp": 2450,
  "level": { "levelNumber": 7, "title": "Explorer", "minXp": 2000, "nextLevelXp": 3000, "progress": 0.45 },
  "recentEvents": [{ "sourceType": "QUIZ", "amount": 30, "createdAt": "2026-10-02T08:00:00+07:00" }]
}
```

Level cao nhất: `nextLevelXp = null`, `progress = 1`.

### Sub-components

```text
Gamification
  ├── XpService             — Tính, cộng XP (idempotent event key)
  ├── CoinService           — Cộng/trừ coin, balance tracking (balance ≥ 0)
  ├── MissionService        — Cấp 5 nhiệm vụ/ngày, MissionProgress.apply (gọi đồng bộ từ producer), claim từng nhiệm vụ
  ├── BadgeService          — Sync: tính metric, cấp badge còn thiếu (gọi từ `POST /me/badges/sync`, không hook vào producer)
  ├── LeaderboardService    — Redis sorted set / snapshot cache, ranking
  └── (không có RewardEventHandler: Daily Mission gọi đồng bộ trong transaction, Badge ghi nhận khi sync)
```

### Trace

- FR: FR-09
- BF: BF-11, BF-12
- Detail: [daily_mission.md](../decisions/daily_mission.md), [shop.md](../decisions/shop.md) (CoinTransaction, XP Booster bonus)

### Milestone: M4

---

## SS-14: Shop — Cửa hàng vật phẩm

### Mô tả

Cửa hàng vật phẩm ảo trong ứng dụng. Learner dùng Coin mua `THEME`, `AVATAR_FRAME`, `XP_BOOSTER`. Không xử lý thanh toán tiền thật. Canonical: [decisions/shop.md](../decisions/shop.md).

### Entities

| Entity              | Mô tả                                                                                                   |
| ------------------- | ------------------------------------------------------------------------------------------------------- |
| `ShopItem`          | Vật phẩm (code, type, name, iconKey, status DRAFT/PUBLISHED/ARCHIVED, purchasable, price, sale window, field theo type) |
| `UserItem`          | Sở hữu: 1 row/(Learner, ShopItem) — itemType, quantity, equipped, acquiredAt                            |
| `BoosterActivation` | Một lần kích hoạt XP Booster (startedAt, expiresAt, idempotencyKey)                                     |

"Inventory" là API resource/màn hình, không phải entity.

### Chức năng chính

- Duyệt catalog đang bán (trạng thái sở hữu, `canPurchase`, `blockReason` do server tính)
- Mua 1 đơn vị bằng Coin, idempotent (`Idempotency-Key`), kiểm tra `expectedPrice`
- Trang bị/bỏ Theme, Avatar Frame (tối đa 1/type)
- Kích hoạt XP Booster (×2 XP Review/Quiz, tối đa 1 active)
- Cấp item từ reward (fallback Coin khi không cấp được)
- Admin: tạo DRAFT, sửa, publish, archive, xóa DRAFT

### API Endpoints

| Method    | Endpoint                                  | Mô tả                                     | Auth    |
| --------- | ----------------------------------------- | ----------------------------------------- | ------- |
| GET       | `/shop/items`                         | Catalog + trạng thái theo Learner         | Learner |
| POST      | `/shop/items/{itemId}/purchase`       | Mua (header `Idempotency-Key`)            | Learner |
| GET       | `/me/items`                           | Inventory + equipped + activeBooster      | Learner |
| PUT/DELETE | `/me/equipment/{type}`               | Trang bị / bỏ Theme, Avatar Frame         | Learner |
| POST      | `/me/items/{itemId}/activate`         | Kích hoạt XP Booster (`Idempotency-Key`)  | Learner |
| GET       | `/admin/shop/item-types`              | Metadata dynamic form                     | Admin   |
| GET/POST  | `/admin/shop/items`                   | Danh sách / tạo DRAFT                     | Admin   |
| GET/PATCH/DELETE | `/admin/shop/items/{id}`       | Chi tiết / sửa (có `version`) / xóa DRAFT | Admin   |
| POST      | `/admin/shop/items/{id}/publish`      | DRAFT → PUBLISHED                         | Admin   |
| POST      | `/admin/shop/items/{id}/archive`      | PUBLISHED → ARCHIVED                      | Admin   |

### Sub-components

```text
Shop
  ├── ShopCatalogService    — catalog, trạng thái theo Learner
  ├── PurchaseService       — lock user → idempotency → validate → trừ Coin → cấp UserItem
  ├── InventoryService      — inventory, equip/unequip, grant từ reward (fallback Coin)
  ├── BoosterService        — activate, tra booster active cho XpService
  └── AdminShopItemService  — DRAFT/PUBLISHED/ARCHIVED, validation, field khóa
```

### Trace

- FR: FR-09.06, FR-09.07
- BF: BF-12, BF-14
- Detail: [shop.md](../decisions/shop.md)

### Milestone: M4 (Could)

---

## SS-15: Notification — Hệ thống thông báo

### Mô tả

Gửi thông báo đẩy (Push) và thông báo trong ứng dụng (In-app) cho Learner: nhắc nhở ôn SRS, tin hệ thống. Badge mới hiện bằng modal riêng, không qua Notification trong MVP ([badges.md](../decisions/badges.md) PD-BDG-08).

### Entities

| Entity         | Mô tả                                                                   |
| -------------- | ------------------------------------------------------------------------ |
| `Notification` | Thông báo in-app (userId, title, body, type, readAt, createdAt)          |
| `DeviceToken`  | Token thiết bị cho push notification (userId, token, platform, updatedAt) |

### Chức năng chính

- **Push Notification:** Gửi qua Expo Push hoặc Firebase FCM
- **In-app Notification:** Lưu database, Learner xem lại khi mở app
- Đánh dấu đã đọc
- Cấu hình thông báo: Learner bật/tắt push trong Settings
- Đăng ký/cập nhật device token
- Tối đa 1 push nhắc SRS/ngày khung 19–21h; tuân thủ giờ nhận (nếu cấu hình)

### API Endpoints

| Method | Endpoint                                | Mô tả                                    | Auth    |
| ------ | --------------------------------------- | ----------------------------------------- | ------- |
| GET    | `/notifications`                        | Danh sách in-app notifications            | Learner |
| PUT    | `/notifications/{id}/read`              | Đánh dấu đã đọc                          | Learner |
| POST   | `/notifications/device-token`           | Đăng ký device token                      | Learner |
| PUT    | `/notifications/settings`               | Cấu hình thông báo                        | Learner |

### Sub-components

```text
Notification
  ├── PushNotificationService   — Gửi push qua Expo Push / FCM
  ├── InAppNotificationService  — CRUD in-app notification
  ├── DeviceTokenService        — Quản lý device token
  ├── NotificationScheduler     — Job nhắc SRS daily review
  └── NotificationPreferences   — Cấu hình bật/tắt, giờ nhận
```

### Trace

- FR: FR-10
- BF: BF-13

### Milestone: M3

---

## SS-16: Storage — Object Storage & Media

### Mô tả

Quản lý lưu trữ media (ảnh scan, avatar, tài nguyên vật phẩm) qua S3-compatible Object Storage. Cung cấp presigned upload/download URL. Bucket private.

### Công nghệ

| Môi trường | Công nghệ                                 |
| ---------- | ------------------------------------------ |
| Dev/Local  | Kho tương thích S3 qua Docker Compose       |
| Production | MinIO trên máy chủ Oracle Cloud            |

### Chức năng chính

- Presigned upload: backend cấp URL để mobile upload trực tiếp
- Upload complete: client báo → backend validate MIME/size + lưu metadata
- Presigned download/access: URL tạm thời (TTL ≤ 15 phút)
- Avatar upload flow (≤ 5MB)
- Scan image storage (≤ 10MB, optional — tuân thủ privacy)
- Tài nguyên vật phẩm gamification
- Object key do backend sinh (không dùng tên file user)
- Orphan cleanup job (chỉ xóa object type=CROP, state=TEMP đã tạo quá 24h)

### API Endpoints

| Method | Endpoint                          | Mô tả                                         | Auth    |
| ------ | --------------------------------- | ---------------------------------------------- | ------- |
| POST   | `/storage/upload-init`            | Khởi tạo upload, trả presigned PUT URL         | Learner |
| POST   | `/storage/upload-complete`        | Xác nhận upload xong, validate + lưu metadata  | Learner |
| GET    | `/storage/access-url/{objectKey}` | Lấy presigned GET URL (TTL ≤ 15m)              | Learner |

### Sub-components

```text
Storage
  ├── S3StorageService         — Ký presigned PUT/GET URL, HEAD/delete object
  ├── UploadValidationService  — Validate MIME allowlist, kích thước
  ├── StorageMetadataService   — Lưu object key, owner, MIME, size, type, state (TEMP/PERMANENT), timestamp
  └── OrphanCleanupJob         — Scheduled job xóa object type=CROP, state=TEMP quá 24h
```

### Trace

- FR: FR-11
- BF: BF-04 (avatar), BF-06 (scan image)

### Milestone: M1 (avatar), M2 (scan), M4 (MinIO production)

---

## SS-17: Admin — Dashboard quản trị backend

### Mô tả

API backend phục vụ CMS/Dashboard quản trị. Cung cấp các endpoint quản lý user, dictionary, gamification, template và thống kê hệ thống. Tất cả yêu cầu `ROLE_ADMIN`.

### Chức năng chính

- Quản lý người dùng: list, search, detail + tiến độ, ban/unban, reset password
- Quản lý từ điển: CRUD Word/Definition (soft-delete)
- Quản lý Collection/Topic
- Import dữ liệu hàng loạt
- Quản lý Topic Template hệ thống
- Quản lý gamification config
- Xem Feedback/báo lỗi từ Learner
- Dashboard thống kê: users active, AI usage, storage

### API Endpoints

| Method | Endpoint                              | Mô tả                                 | Auth  |
| ------ | ------------------------------------- | -------------------------------------- | ----- |
| GET    | `/admin/users`                        | Danh sách users                        | Admin |
| GET    | `/admin/users/{id}`                   | Chi tiết user + tiến độ                | Admin |
| POST   | `/admin/users/{id}/ban`               | Khóa tài khoản                        | Admin |
| POST   | `/admin/users/{id}/unban`             | Mở khóa                                | Admin |
| POST   | `/admin/users/{id}/reset-password`    | Reset mật khẩu                         | Admin |
| GET    | `/admin/dashboard/summary`            | Thống kê tổng quan                     | Admin |
| GET    | `/admin/dashboard/ai-usage`           | Mức sử dụng AI service                 | Admin |
| GET    | `/admin/dashboard/storage`            | Dung lượng object storage              | Admin |
| GET    | `/admin/feedback`                     | Danh sách báo lỗi từ người dùng       | Admin |

### Ghi chú

- Admin không can thiệp tiến độ học tập cá nhân cụ thể của Learner.
- CRUD từ điển, topic, template, gamification config → delegate sang SS-04, SS-05, SS-09, SS-13, SS-14.
- Thống kê có thể dùng aggregate queries hoặc materialized view.

### Trace

- FR: FR-13
- BF: BF-14

### Milestone: M4 (parallel, không block M1–M3)

---

## SS-18: API Documentation — Tài liệu hóa API

### Mô tả

Cung cấp Swagger/OpenAPI tự động cho toàn bộ backend API, phục vụ kiểm thử và tích hợp mobile ↔ backend ↔ AI service.

### Chức năng chính

- Swagger UI (env-gated: off hoặc restrict trên production)
- API grouping theo tags: auth, user, word, storage, recognition, learning, gamification, admin
- DTO schema rõ trong OpenAPI spec
- Error response format thống nhất (`success/data/error/requestId`)
- Endpoint nội bộ (backend ↔ AI) tách rõ với endpoint public/mobile

### Trace

- FR: FR-12

### Milestone: M1 (bắt đầu), ongoing

---

## Dependency Graph — Quan hệ phụ thuộc

```text
                              ┌────────────────┐
                              │    SS-01:       │
                              │  MOBILE APP     │
                              └───────┬────────┘
                                      │ HTTP / REST API
                              ┌───────▼────────┐
                              │    SS-03:       │
                              │   IDENTITY      │◄─────────── SS-02: ADMIN CMS
                              │  (Auth/JWT)     │
                              └───┬──┬──┬──┬───┘
           ┌──────────────────────┘  │  │  └──────────────────────┐
           ▼                         ▼  ▼                          ▼
    ┌───────────────┐       ┌──────────────────┐          ┌────────────────┐
    │   SS-04:      │       │    SS-06:         │          │   SS-08:       │
    │  DICTIONARY   │◄──────│  RECOGNITION     │─────────►│  VOCABULARY    │
    │               │       │  (Orchestrator)   │          │  (Topic/Item)  │
    └───────┬───────┘       └────────┬──────────┘          └──┬──────┬─────┘
            │                        │                         │      │
    ┌───────┴───────┐       ┌────────▼──────────┐     ┌───────▼──┐  ┌▼────────────┐
    │   SS-05:      │       │    SS-07:         │     │ SS-09:   │  │ SS-10:      │
    │   TOPIC       │       │  AI SERVICE      │     │ FLASHCARD│  │ QUIZ        │
    │               │       │  (Florence-2)     │     │ &TEMPLATE│  │             │
    └───────────────┘       └───────────────────┘     └──┬───────┘  └──┬──────────┘
                                                          │             │
                                                     ┌────▼─────────────▼──┐
                                                     │       SS-11:        │
                                                     │    SRS (FSRS)       │
                                                     └─────────┬───────────┘
                                                               │
                                                     ┌─────────▼───────────┐
                                                     │       SS-12:        │
                                                     │    PROGRESS         │
                                                     └─────────┬───────────┘
                                                               │
                               ┌────────────────┐    ┌─────────▼───────────┐
                               │    SS-14:       │◄───│       SS-13:        │
                               │    SHOP         │    │   GAMIFICATION      │
                               └────────────────┘    └─────────┬───────────┘
                                                               │
                               ┌────────────────┐    ┌─────────▼───────────┐
                               │    SS-16:       │    │       SS-15:        │
                               │    STORAGE      │    │   NOTIFICATION      │
                               └────────────────┘    └─────────────────────┘

    Crosscutting: SS-16 (Storage) ← SS-03, SS-06, SS-09, SS-14
                  SS-17 (Admin) → SS-03, SS-04, SS-05, SS-09, SS-13, SS-14
                  SS-18 (API Docs) → All backend SS
```

### Mermaid Dependency Diagram

```mermaid
graph TD
    SS01["SS-01: Mobile App"] --> SS03["SS-03: Identity"]
    SS02["SS-02: Admin CMS"] --> SS03
    SS03 --> SS04["SS-04: Dictionary"]
    SS03 --> SS05["SS-05: Topic"]
    SS03 --> SS06["SS-06: Recognition"]
    SS03 --> SS08["SS-08: Vocabulary"]
    SS06 --> SS07["SS-07: AI Service"]
    SS06 --> SS04
    SS06 --> SS08
    SS05 --> SS08
    SS04 --> SS08
    SS08 --> SS09["SS-09: Flashcard & Template"]
    SS08 --> SS10["SS-10: Quiz"]
    SS09 --> SS11["SS-11: SRS"]
    SS10 --> SS11
    SS11 --> SS12["SS-12: Progress"]
    SS10 --> SS12
    SS09 --> SS12
    SS12 --> SS13["SS-13: Gamification"]
    SS13 --> SS14["SS-14: Shop"]
    SS13 --> SS15["SS-15: Notification"]
    SS11 --> SS15
    SS03 --> SS16["SS-16: Storage"]
    SS06 --> SS16
    SS09 --> SS16
    SS17["SS-17: Admin"] --> SS03
    SS17 --> SS04
    SS17 --> SS05
    SS17 --> SS09
    SS17 --> SS13
    SS17 --> SS14
```

---

### Quy tắc phụ thuộc chi tiết

| Từ (Source)            | Đến (Target)          | Quan hệ                                                                                   |
| ---------------------- | --------------------- | ------------------------------------------------------------------------------------------ |
| Mobile App → Identity  | SS-01 → SS-03         | Mọi API call đều qua JWT authentication                                                   |
| Admin CMS → Identity   | SS-02 → SS-03         | CMS dùng JWT với ROLE_ADMIN                                                                |
| Recognition → AI       | SS-06 → SS-07         | Recognition worker gửi presigned URL cho FastAPI AI service (đồng bộ `detect-url`, hoặc `detect-async` + webhook; timeout 120s); mobile theo dõi job bằng requestId |
| Recognition → Dictionary | SS-06 → SS-04       | Ánh xạ label AI → Word qua ObjectWordMappingService                                        |
| Recognition → Vocabulary | SS-06 → SS-08       | Learner lưu kết quả scan → tạo TopicItem (`source_scan_id` = lượt scan)                    |
| Recognition → Storage  | SS-06 → SS-16         | Upload/access ảnh scan qua Object Storage                                                  |
| Dictionary → Vocabulary | SS-04 → SS-08       | Từ dictionary tra cứu → lưu thành TopicItem                                                |
| Topic → Vocabulary     | SS-05 → SS-08         | Từ topic hệ thống → sao chép/lưu thành TopicItem cá nhân (source=TOPIC)                    |
| Vocabulary → Flashcard | SS-08 → SS-09         | TopicItem là nguồn nạp thẻ học; Topic gán Template cấu hình render                         |
| Vocabulary → Quiz      | SS-08 → SS-10         | TopicItem là nguồn câu hỏi quiz                                                           |
| Flashcard → SRS        | SS-09 → SS-11         | Review session cập nhật trực tiếp FsrsRecord (card_state, due, stability, difficulty)      |
| Quiz → SRS             | SS-10 → SS-11         | Kết quả quiz không cập nhật thông số FSRS (chỉ ghi nhận kết quả Quiz, progress, XP)         |
| SRS → Progress         | SS-11 → SS-12         | FsrsRecord state/due → aggregate progress                                                  |
| Quiz → Progress        | SS-10 → SS-12         | Quiz complete (finalize) → aggregate accuracy, XP                                          |
| Flashcard → Progress   | SS-09 → SS-12         | Study session → cập nhật streak, learned count                                             |
| Progress → Gamification | SS-12 → SS-13       | Daily Mission progress gọi đồng bộ trong transaction của hành động; Badge đọc `users.longest_streak_days`, `quizzes`, `user_badge_word_credits` khi sync |
| Gamification → Shop    | SS-13 → SS-14         | Coin balance; item purchase                                                                |
| Gamification → Notification | SS-13 → SS-15   | Không có trong MVP: không notification khi hoàn thành Daily Mission hay đạt badge |
| SRS → Notification     | SS-11 → SS-15         | Due review → push notification nhắc nhở                                                   |
| Identity → Storage     | SS-03 → SS-16         | Avatar upload/access                                                                       |
| Flashcard → Storage    | SS-09 → SS-16         | Ảnh minh họa của thẻ (URL lưu trong giá trị EAV)                                            |
| Admin → All domains    | SS-17 → SS-03..14     | CRUD user, dictionary, topic, template, gamification, shop                                 |
| API Docs → All backend | SS-18 → All           | OpenAPI spec cho tất cả endpoint                                                           |

### Ghi chú coupling

- **Loose coupling qua events:** Các phân hệ nên dùng domain event nội bộ (VD: `TopicItemCreated`, `ReviewCompleted`, `QuizCompleted`) để tránh coupling trực tiếp. Ngoại lệ: Daily Mission cập nhật progress đồng bộ trong transaction của producer để không mất progress ([daily_mission.md](../decisions/daily_mission.md) §6); không có event `MissionCompleted`.
- **Shared entities:** `TopicItem` và `FsrsRecord` được chia sẻ giữa SS-05/SS-08 (Topic & Item), SS-09 (Flashcard & Template) và SS-11 (SRS). Trách nhiệm tách rõ qua service layer.
- **AI Service tách deploy:** SS-07 là service độc lập (Python FastAPI), giao tiếp HTTP. Không chia sẻ database với backend Spring Boot.
- **Storage crosscutting:** SS-16 là infrastructure service, được nhiều domain sử dụng qua cùng interface.

---

## Mapping SS → FR → Milestone

| SS    | Tên phân hệ               | FR chính                     | Milestone     |
| ----- | -------------------------- | ---------------------------- | ------------- |
| SS-01 | Mobile App                 | FR-01 → FR-12 (consumer)    | M1 → M4      |
| SS-02 | Admin CMS                  | FR-13                        | M4            |
| SS-03 | Identity                   | FR-01                        | M1            |
| SS-04 | Dictionary                 | FR-03, FR-13.02              | M1            |
| SS-05 | Topic                      | FR-14                        | M1            |
| SS-06 | Recognition (Orchestrator) | FR-02                        | M2            |
| SS-07 | AI Service                 | FR-02.05, FR-02.06           | M2            |
| SS-08 | Vocabulary (Topic/Item)    | FR-04, FR-05.01              | M1–M2         |
| SS-09 | Flashcard & Template       | FR-05, FR-13.07              | M1, M3        |
| SS-10 | Quiz                       | FR-06                        | M3            |
| SS-11 | SRS (FSRS)                 | FR-07                        | M3            |
| SS-12 | Progress                   | FR-08                        | M3            |
| SS-13 | Gamification               | FR-09.01–05                  | M4            |
| SS-14 | Shop                       | FR-09.06–07                  | M4            |
| SS-15 | Notification               | FR-10                        | M3            |
| SS-16 | Storage                    | FR-11                        | M1, M2, M4    |
| SS-17 | Admin (Backend)            | FR-13                        | M4            |
| SS-18 | API Documentation          | FR-12                        | M1 (ongoing)  |

---

## Mapping với Package Structure (Backend — Spring Boot)

```text
vn.ptit.snapvocab
├── config/                         (SecurityConfig, ApplicationProperties, MinioProperties, CorsConfig...)
├── controller/                     (AuthenticationController, CollectionController, TopicController, WordController, ScanController, StorageController...)
├── domain/                         (Entity definitions & mappings)
│   ├── Authority, User, RefreshToken
│   ├── Word, Definition, Translation, Pronunciation, WordDefinition, WordRelation
│   ├── Collection, Topic, TopicItem, Schema, SchemaAttributeGroup, SchemaAttribute, TopicItemAttributeGroup, TopicItemAttributeValue
│   ├── Template, TemplateElement, TemplateField
│   ├── FsrsRecord, Level, ShopItem, UserItem, BoosterActivation, Notification, UserNotification
│   ├── common/                    (BaseTimeEntity, BaseCreatedAtEntity)
│   ├── enumeration/               (CardState, ReviewRating, SemanticRole, CardSide, TemplateElementType, CollectionType...)
│   └── mapper/                    (Entity mappers & DTO converters)
├── repository/                    (JPA Repositories cho 25 entity tables)
├── security/                      (JwtTokenProvider, CustomUserDetailsService, SecurityUtils)
├── service/                       (AuthenticationService, CollectionService, TopicService, WordService, ScanService, StorageService...)
│   ├── dto/                       (Request/Response DTOs)
│   └── impl/                      (Service implementations)
└── util/                          (StringUtil, HeaderUtil, PaginationUtil...)
```

---

## Checklist tài liệu

- [x] 18 phân hệ bao phủ toàn bộ FR-01 → FR-14 trong [specs.md](./specs.md).
- [x] Mỗi SS có: mô tả, entities, chức năng chính, API endpoints, trace, milestone.
- [x] Actor đúng canonical: Guest, Learner, Admin.
- [x] Canonical model: Collection → Topic → TopicItem + Template + FsrsRecord. Không `SavedWord`/`UserWord`/`Deck`/`Note`/`Card`.
- [x] AI pipeline: Florence-2-large zero-shot, OD + Tiled OD + Self-grounding. Không SAM, không CLIP; YOLOv8s chỉ là đường cơ sở khi đánh giá ([ai_recognition.md](../decisions/ai_recognition.md)).
- [x] SRS: FSRS trên FsrsRecord gắn cặp (user_id, topic_item_id).
- [x] SS-07 (AI Service) tách deploy trên RunPod Serverless, giao tiếp HTTP có service token.
- [x] Dependency graph + coupling notes.
- [x] Package structure mapping.
- [x] Milestone mapping M1–M4.
