# Tech Stack — SnapVocab

> Tài liệu tổng hợp công nghệ sử dụng trong SnapVocab, được xây dựng dựa trên [specs.md](../spec/specs.md), [sa.md](./sa.md), [server.md](./server.md), [phan_ra_phan_he_he_thong.md](../spec/phan_ra_phan_he_he_thong.md), [phan_ra_tinh_nang.md](../spec/phan_ra_tinh_nang.md) và [phan_ra_man_hinh.md](../spec/phan_ra_man_hinh.md).

>
> **Canonical sync (2026-12-18):** Source = [`../spec/specs.md`](../spec/specs.md). AI = Florence-2-large zero-shot, ba nhánh OD + Tiled OD + Self-grounding; không SAM, không CLIP (xem [ai_recognition.md](../decisions/ai_recognition.md)) · Learning = Collection/Topic/TopicItem + Template + FsrsRecord · SRS = FSRS · Actors = Guest/Learner/Admin · FR: Game=09, Noti=10, Storage=11, OpenAPI=12, Admin=13 · 4 milestones.

---

## 1. Tổng quan stack

SnapVocab sử dụng kiến trúc mobile-first cho Learner, web admin riêng cho CMS/quản trị, backend API tách biệt, AI service riêng cho nhận diện hình ảnh, database quan hệ làm source of truth, Redis cho cache/ranking và object storage cho media binary.

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│                              TECH STACK OVERVIEW                            │
│                                                                             │
│  ┌─────────────────┐     ┌───────────────────────────────────────────┐     │
│  │ React Native    │     │ Java 17 + Spring Boot                     │     │
│  │ Expo            │────▶│ Spring Security + JWT                     │     │
│  │ TypeScript      │ API │ JPA/Hibernate + MapStruct                 │     │
│  │ Expo Router     │     │ Springdoc OpenAPI                         │     │
│  └─────────────────┘     └──┬──────┬──────┬──────┬──────────────────┘     │
│  ┌─────────────────┐        │      │      │      │                        │
│  │ React+Vite Admin│────────┘      │      │      │                        │
│  │ React + TS      │  API          │      │      │                        │
│  │ Tailwind CSS    │              │      │      │                        │
│  └─────────────────┘              │      │      │                        │
│          ┌───────────────────┘      │      │      └──────────────┐        │
│          ▼                          ▼      ▼                     ▼        │
│  ┌──────────────┐  ┌──────────────┐ ┌──────────────┐ ┌─────────────────┐ │
│  │ MySQL/MariaDB│  │ Redis        │ │ MinIO (prod) │ │ Python FastAPI  │ │
│  │ JPA/Hibernate│  │ Redisson     │ │ S3 API       │ │ Florence-2      │ │
│  │              │  │              │ │ S3-compatible│ │ 3 nhánh, 4 lượt │ │
│  │ Source of    │  │ Cache,       │ │ Private      │ │ RunPod GPU      │ │
│  │  Truth       │  │ Leaderboard  │ │  Bucket      │ │ Zero-shot       │ │
│  └──────────────┘  └──────────────┘ └──────────────┘ └─────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────┘
```

| Lớp | Công nghệ chính | Vai trò |
| --- | --- | --- |
| Mobile App | React Native, Expo, TypeScript, Expo Router | Ứng dụng iOS/Android: camera, learning, gamification, profile |
| Web Admin CMS | React 19, Vite, TypeScript, Tailwind CSS, TanStack Query | Web quản trị cho Admin: dashboard, user management, dictionary/topic/content, gamification, moderation |
| Backend API | Java 17, Spring Boot, Spring Security, JPA/Hibernate | REST API nghiệp vụ: auth, dictionary, recognition, learning, gamification, admin CMS |
| Security | Spring Security, JWT (access + refresh), OTP/email, SecureStore/biometric, WebAuthn optional | Xác thực, phân quyền, bảo vệ API, mở khóa cục bộ an toàn |
| Database | MySQL/MariaDB, JPA/Hibernate | Source of truth cho toàn bộ dữ liệu nghiệp vụ |
| Cache | Redis, Redisson | Cache dictionary, leaderboard sorted set, rate limiting |
| AI Service | Python, FastAPI, Florence-2-large, RunPod Serverless | Pipeline nhận diện vật thể zero-shot từ ảnh |
| Object Storage | MinIO (prod), kho tương thích S3 (dev) | Avatar, ảnh scan, tài nguyên vật phẩm |
| Dictionary Data | SQLite (minhqnd/dictionary) → import vào MySQL | Nguồn dữ liệu từ vựng Anh-Việt (357K+ từ, 443K+ định nghĩa) |
| API Docs | Swagger/OpenAPI (Springdoc) | Tài liệu hóa và kiểm thử backend API |
| Design | Figma, Design System | Thiết kế UI/UX, chuẩn hóa component |
| Build/Ops | Maven, Expo/EAS, Docker (tùy triển khai) | Build, test, deploy, vận hành |

---

## 2. Mobile App Stack

### 2.1 Công nghệ

| Công nghệ | Vai trò | Ghi chú |
| --- | --- | --- |
| **React Native** | Framework UI mobile đa nền tảng | iOS + Android từ cùng codebase |
| **Expo** | Tooling, runtime, native capabilities | Dev nhanh, camera/gallery, build pipeline, OTA update |
| **TypeScript** | Type safety | Kiểm soát kiểu cho API response phức tạp, giảm runtime error |
| **Expo Router** | File-based routing/navigation | Phù hợp app nhiều tab/nested: auth, learn, camera, profile |
| **Axios** (hoặc tương đương) | HTTP client | Gắn JWT interceptor, xử lý refresh token, error handling |
| **TanStack Query** (React Query) | Server state/cache | Cache API data: words, progress, leaderboard; background refetch |
| **Zustand** / **MMKV** | Client state/persistence | UI state, preferences, queue rating offline & sync batch; secret ưu tiên SecureStore |
| **Zod** | Form/input validation | Auth forms, profile, quiz, search validation |
| **Expo SecureStore** | Secure token storage | Lưu refresh token/secret nhỏ trong Keychain/Keystore thay vì plain storage |
| **Expo Local Authentication** | Biometric unlock | Mở khóa nhanh bằng vân tay/Face ID sau khi đã login; không gửi biometric data lên backend |
| **React Native MMKV** | Local persistence hiệu năng cao | Preferences, cache nhẹ; không dùng cho secret nếu chưa mã hóa/thiết kế rõ |
| **Expo Image Picker** | Chọn ảnh từ thư viện | Gallery picker cho recognition flow |
| **Expo Camera** | Camera capture | Chụp ảnh trực tiếp cho scan-to-learn |
| **expo-speech** | TTS on-device | Phát âm từ vựng khi `Pronunciation.audioUrl = null` — fallback không cần server; xem ARC-12 |
| **expo-speech-recognition** | STT on-device (Voice Search) | Capture giọng nói tiếng Việt → text → gửi lên `/words/search` reverse-lookup bảng Translation; xem ARC-12 |
| **i18n** (optional) | Đa ngôn ngữ UI | UI tiếng Việt chính, có thể mở rộng |

### 2.2 Cấu trúc module mobile

| Module | Màn hình chính (MH) | API backend tương ứng | Milestone |
| --- | --- | --- | --- |
| **Auth** | Onboarding, Login, Signup, OTP Verify, Forgot/Reset Password | Auth API (SS-03) | M1 |
| **Home** | Home Dashboard, Learn Hub | Progress, SRS, Gamification API | M1 |
| **Recognition** | Camera Scan, Detection Result | Recognition, Storage, Word API (SS-06) | M2 |
| **Dictionary** | Search, Word Detail, Voice Search | Dictionary API (SS-04) | M1 |
| **Topic** | Collections, Topic Items | Topic API (SS-05) | M1 |
| **Vocabulary** | My Vocabulary (Personal Topics), Topic Detail | Vocabulary API (SS-08) | M1–M2 |
| **Learning** | Flashcards, Quiz Setup/Play/Result, SRS Review, Template Management | Flashcard, Quiz, SRS API (SS-09/10/11) | M1, M3 |
| **Progress** | Stats, Level Progress | Progress API (SS-12) | M3 |
| **Gamification** | Missions, Achievements, Leaderboard | Gamification API (SS-13) | M4 |
| **Economy** | Wallet, Shop, Inventory | Shop/Wallet API (SS-14) | M4 |
| **Profile** | Profile, Edit Profile, Settings, Notifications | User, Storage, Notification API (SS-03/15/16) | M1, M3 |
| **System UI** | Design System, Empty/Error/Loading States | Cross-cutting, không phụ thuộc API cụ thể | Ongoing |

### 2.3 Navigation architecture

```text
App Root
├── (auth)                          ← Guest-only screens
│   ├── onboarding
│   ├── login
│   ├── signup
│   ├── otp-verify
│   ├── forgot-password
│   └── reset-password
│
└── (tabs)                          ← Learner screens (JWT required)
    ├── home                        ← Home Dashboard
    │   ├── srs-review
    │   ├── missions
    │   └── stats
    ├── learn                       ← Learn Hub
    │   ├── topics/[topicId]        ← Topic Detail
    │   ├── flashcards/[topicId]    ← Flashcard Session
    │   ├── quiz/setup
    │   ├── quiz/play
    │   ├── quiz/result
    │   ├── srs-review
    │   └── templates
    ├── camera                      ← Camera Scan
    │   └── detection-result
    ├── search                      ← Dictionary Search
    │   ├── word/[wordId]           ← Word Detail
    │   ├── voice-search
    │   ├── collections
    │   └── topics/[topicId]
    └── profile                     ← Profile
        ├── edit
        ├── settings
        ├── notifications
        ├── achievements
        ├── wallet
        ├── shop
        └── inventory
```

### 2.4 API client pattern

```text
API Client Layer:
  ├── axiosInstance                  ← Base URL, timeout, request/response interceptors
  │   ├── Request interceptor       ← Gắn JWT access token vào Authorization header
  │   └── Response interceptor      ← Catch 401 → auto refresh token → retry original request
  ├── TanStack Query hooks          ← useQuery / useMutation per API group
  │   ├── useWords()                ← Dictionary search/detail
  │   ├── useTopics()               ← Vocabulary / Topics CRUD
  │   ├── useFlashcards()           ← Flashcard/SRS (TopicItem + Template)
  │   ├── useQuiz()                 ← Quiz lifecycle
  │   ├── useProgress()             ← Stats/summary
  │   ├── useRecognition()          ← Scan flow
  │   └── ...                       ← Gamification, notification, storage
  └── Error handling                ← Map error.code → user-friendly message + CTA
```

### 2.5 Lý do chọn

| Quyết định | Lý do |
| --- | --- |
| React Native / Expo | Đa nền tảng iOS/Android; phù hợp thời gian đồ án; Expo hỗ trợ camera/image picker nhanh |
| TypeScript | Type safety cho API response phức tạp (Word, TopicItem, Template, Quiz); giảm lỗi runtime |
| Expo Router | File-based routing tự nhiên cho app nhiều màn hình (30 MH); deep linking dễ |
| TanStack Query | Phù hợp dữ liệu remote: words, progress, leaderboard — cache, background refetch, pagination |
| Zustand + MMKV | Client state nhẹ; MMKV nhanh hơn AsyncStorage cho preferences/cache; secret ưu tiên SecureStore |
| Expo SecureStore + Local Authentication | Cho phép biometric unlock thuận tiện mà không biến vân tay/Face ID thành credential backend |
| expo-speech (TTS) | Dataset minhqnd/dictionary hầu như không có file audio; `audioUrl` nullable; TTS on-device không phát sinh thêm cost/API/server; xem ARC-12 |
| expo-speech-recognition (STT) | Voice Search on-device: không cần STT API cloud, không phát sinh credential/billing; text kết quả gửi thẳng lên `/words/search`; xem ARC-12 |

---

## 3. Web Admin CMS Stack

Web Admin CMS là frontend riêng dành cho `ROLE_ADMIN`, chạy trên browser và gọi cùng Backend API qua các endpoint admin/domain đã phân quyền. Web admin không thay thế mobile app; mục tiêu là quản trị dữ liệu, theo dõi vận hành và thao tác nội dung nhanh hơn so với làm trực tiếp trên database.

### 3.1 Công nghệ

| Công nghệ / thư viện | Vai trò | Ghi chú |
| --- | --- | --- |
| **Vite** | Dev server + build | SPA tĩnh, build bằng `tsc -b && vite build`, đóng gói Docker và triển khai qua Jenkins |
| **React 19** | UI library | Component-based; điều hướng giữa các trang quản trị do router nội bộ của dự án |
| **TypeScript** | Type safety | Đồng bộ type với backend DTO, giảm lỗi khi gọi API admin |
| **Tailwind CSS** | Styling utility-first | Bộ token và component UI tự xây (bảng, drawer, modal, form) |
| **TanStack Query** | Server state/cache | Cache danh sách user/word/topic/stats, pagination, invalidation sau mutation |
| **fetch wrapper** | HTTP client | Gắn JWT, refresh token, đọc envelope `{statusCode, data, error}` |
| **Lucide React** | Icon set | Icon nhất quán |
| **node:test (tsx) + happy-dom** | Kiểm thử | Test logic và DOM giả lập cho từng màn hình quản trị |

### 3.2 Module web admin

| Module | Màn hình / chức năng | API backend tương ứng | Milestone |
| --- | --- | --- | --- |
| **Admin Auth** | Login admin, logout, refresh session, đổi mật khẩu | Auth API + Admin role guard | M4 |
| **Dashboard** | Tổng quan user, học tập, scan, quiz, hệ thống | Admin stats API, Progress/Gamification aggregate | M4 |
| **User Management** | Danh sách user, xem hồ sơ, khóa/mở khóa, reset trạng thái cần thiết | Admin User API | M4 |
| **Dictionary CMS** | Tìm kiếm, xem/sửa word, definition, translation, pronunciation | Dictionary/Admin API | M4 |
| **Topic CMS** | Quản lý collection/topic/topic item/attributes | Topic/Admin API | M4 |
| **Object Mapping** | Mapping AI label/synonym → Word, xử lý dictionary miss | Recognition/Dictionary Admin API | M4 (Ngoài MVP) |
| **Learning Content** | Topic template (elements/fields), quiz rule cơ bản | Flashcard/Quiz Admin API | M4 (Ngoài MVP) |
| **Gamification CMS** | Mission, badge, shop item, item asset | Gamification/Economy/Storage Admin API | M4 |
| **Notification CMS** | Gửi/thử nghiệm thông báo, xem log gửi | Notification Admin API | M4 (Ngoài MVP) |
| **Storage Management** | Xem metadata media, cleanup orphan, kiểm tra upload lỗi | Storage Admin API | M4 (Ngoài MVP) |
| **Audit/Logs** | Tra cứu hành động admin và lỗi hệ thống cơ bản | Admin Audit/Observability API | M4 (Ngoài MVP) |

### 3.3 Routing architecture

```text
Admin App Root
├── (public)
│   └── login
│
└── (admin)                         ← ROLE_ADMIN required
    ├── dashboard
    ├── users
    │   └── [userId]
    ├── dictionary
    │   └── [wordId]
    ├── topics
    │   ├── collections
    │   └── items/[topicItemId]
    ├── recognition
    │   └── object-mappings (ngoài MVP)
    ├── learning
    │   ├── card-templates
    │   └── quiz-rules (ngoài MVP)
    ├── gamification
    │   ├── missions
    │   ├── badges
    │   └── shop-items
    ├── notifications (ngoài MVP)
    ├── storage (ngoài MVP)
    └── audit-logs (ngoài MVP)
```

### 3.4 Admin API client pattern

```text
Admin API Client Layer:
  ├── httpClient                         ← Base URL, timeout, Authorization header
  │   ├── Request interceptor            ← Gắn admin JWT access token
  │   └── Response interceptor           ← 401 refresh/logout; 403 hiển thị forbidden state
  ├── TanStack Query hooks
  │   ├── useAdminUsers()                ← User list/detail/actions
  │   ├── useAdminWords()                ← Dictionary CMS
  │   ├── useAdminTopics()               ← Topic CMS
  │   ├── useAdminMissions()             ← Gamification CMS
  │   └── useAdminDashboardStats()       ← Dashboard aggregates
  └── Form schemas                       ← React Hook Form + Zod per create/update DTO
```

### 3.5 Quy tắc bảo mật web admin

1. Tất cả route admin phải yêu cầu `ROLE_ADMIN`; frontend guard chỉ để UX, backend guard là bắt buộc.
2. Không lưu JWT trong `localStorage` nếu có thể tránh; ưu tiên httpOnly cookie hoặc access token ngắn hạn trong memory + refresh token được bảo vệ.
3. Form CMS phải validate ở cả frontend (Zod) và backend (`@Valid`).
4. Dashboard/log không hiển thị secret, token, OTP hoặc thông tin nhạy cảm.
6. Production admin nên giới hạn origin/domain, bật HTTPS, CSRF protection nếu dùng cookie.

### 3.6 Lý do chọn

| Quyết định | Lý do |
| --- | --- |
| Vite + React + TypeScript | Trang quản trị là SPA nội bộ, không cần render phía server; build nhanh, type-safe khi tích hợp API |
| Tailwind CSS | Nhanh có UI admin nhất quán, dễ tùy biến theo design token của dự án |
| TanStack Query + Table | Phù hợp màn hình quản trị nhiều dữ liệu, pagination/filter/sort/invalidation rõ ràng |
| React Hook Form + Zod | Form CMS nhiều field nhưng vẫn nhẹ, validate rõ, dễ map với backend DTO |
| Tách web admin khỏi mobile app | Admin có UX/table/form/security khác Learner; tránh làm nặng mobile bundle |

---

## 4. Backend API Stack

### 4.1 Công nghệ

| Công nghệ | Vai trò | Ghi chú |
| --- | --- | --- |
| **Java 17** | Runtime | Ổn định, LTS, phù hợp Spring Boot hiện đại |
| **Spring Boot** | Framework API | REST API, dependency injection, validation, config, auto-configuration |
| **Spring Web MVC** | HTTP layer | Mobile/CMS gọi backend qua JSON REST |
| **Spring Security** | Auth/security | JWT filter chain, role/authority, request protection |
| **Spring Data JPA / Hibernate** | ORM/persistence | Entity mapping, repository pattern, transaction management |
| **Spring Validation** | Request validation | `@Valid` + jakarta.validation trên request DTOs |
| **Spring Mail** | Email/OTP | Signup verification, forgot password |
| **Springdoc OpenAPI** | API docs | Swagger UI + OpenAPI 3.0 spec tự động từ controller/DTO |
| **Lombok** | Giảm boilerplate | Entity/DTO/Service: getter/setter/builder/constructor |
| **MapStruct** | DTO ↔ Entity mapping | Tách domain khỏi response model, compile-time mapping |
| **Maven** | Build/dependency | Build JAR artifact, dependency management |

### 4.2 Module backend (mapping SS → package)

| Module | Package / Layer | SS | Công nghệ/Service chính | Milestone |
| --- | --- | --- | --- | --- |
| **Identity** | `vn.ptit.snapvocab.service` | SS-03 | Spring Security, JWT, Mail/OTP (AuthService, UserService) | M1 |
| **Dictionary** | `vn.ptit.snapvocab.service` | SS-04 | JPA repositories, indexed queries, Redis cache (WordService) | M1 |
| **Topic** | `vn.ptit.snapvocab.service` | SS-05 | JPA, EAV model (CollectionService, TopicService, TopicItemService) | M1 |
| **Recognition** | `vn.ptit.snapvocab.service` | SS-06 | Spring @Async queue, HTTP client → FastAPI, RecognitionService | M2 |
| **Vocabulary** | `vn.ptit.snapvocab.service` | SS-08 | JPA transaction, Topic cá nhân & TopicItem CRUD | M1–M2 |
| **Flashcard** | `vn.ptit.snapvocab.service` | SS-09 | FlashcardStudyService, TemplateService | M1, M3 |
| **Quiz** | `vn.ptit.snapvocab.service` | SS-10 | Quiz generation (SemanticRole), incremental check, complete — NOT IMPLEMENTED | M3 |
| **SRS** | `vn.ptit.snapvocab.service` | SS-11 | FsrsService, ReviewQueueService (dùng FsrsRecord) | M3 |
| **Progress** | `vn.ptit.snapvocab.service` | SS-12 | Aggregate service, LearningEvent processing (ProgressService) | M3 |
| **Gamification** | `vn.ptit.snapvocab.service` | SS-13+14 | XP/Coin/Mission/Badge/Leaderboard/ShopService | M4 |
| **Notification** | `vn.ptit.snapvocab.service` | SS-15 | PushService (Expo/FCM), InAppService, DeviceTokenService | M3 |
| **Storage** | `vn.ptit.snapvocab.service` | SS-16 | S3StorageService, UploadValidation, OrphanCleanup | M1, M2, M4 |
| **Admin** | `vn.ptit.snapvocab.controller` | SS-17 | Admin controllers delegating to domain services | M4 |
| **Common** | `vn.ptit.snapvocab.config / util` | — | ApiResponse envelope, GlobalExceptionHandler, JwtUtils | M1 (ongoing) |

### 4.3 Kiến trúc layer

```text
Controller Layer
  ├── @RestController                   ← Nhận HTTP request
  ├── Request DTO + @Valid              ← Validate input
  ├── @PreAuthorize / SecurityContext   ← Kiểm tra quyền
  └── Return ResponseEntity<ApiResponse<T>>

Service Layer
  ├── Business logic                    ← Orchestration, validation, rules
  ├── Transaction boundary (@Transactional)
  ├── Domain events (publish TopicItemCreated, ReviewCompleted, QuizCompleted...)
  └── Integration calls (AI client, S3 client, mail client, Redis client)

Repository Layer
  ├── JpaRepository<Entity, ID>         ← CRUD + custom queries
  ├── @Query (JPQL / native SQL)        ← Complex queries
  └── Specification / QueryDSL (optional)

DTO / Mapper Layer
  ├── Request DTOs                      ← Input validation
  ├── Response DTOs                     ← Output shaping
  └── MapStruct @Mapper                 ← Entity ↔ DTO compile-time mapping

Security Layer
  ├── JwtAuthenticationFilter           ← Extract + validate JWT from header
  ├── SecurityConfig                    ← Route protection rules
  ├── CurrentUser                       ← Inject authenticated user context
  └── RoleGuard                         ← ROLE_LEARNER / ROLE_ADMIN checks
```

### 4.4 API response envelope

```json
{
  "statusCode": 200,
  "data": {},
  "error": null
}
```

```json
{
  "statusCode": 503,
  "data": null,
  "error": "AI_TIMEOUT"
}
```

`error` là mã lỗi dạng chuỗi (vd. `QUOTA_EXCEEDED`, `AI_QUEUE_FULL`, `VERSION_CONFLICT`); thông tin bổ sung, nếu có, nằm trong `data` (vd. hết quota trả `data = {limit, used, remaining, resetAt}`). Lỗi validation trả `error = "Validation failed"` và `data` là map `field → message`.

### 4.5 Lý do chọn

| Quyết định | Lý do |
| --- | --- |
| Spring Boot | Phù hợp backend nghiệp vụ nhiều module; ecosystem mạnh cho security, validation, JPA, OpenAPI |
| Spring Security + JWT | Stateless API cho mobile; role-based access; refresh token flow |
| JPA/Hibernate | Mô hình hóa domain phong phú (Word, Collection/Topic/TopicItem, Template, FsrsRecord, Quiz, Gamification); relationship mapping |
| Springdoc OpenAPI | Mobile/backend thống nhất contract qua Swagger UI tự động |
| MapStruct | Compile-time DTO mapping nhanh hơn reflection-based; type-safe |

---

## 5. Security Stack

### 5.1 Tổng quan

| Thành phần | Công nghệ / Cơ chế | Áp dụng | NFR tham chiếu |
| --- | --- | --- | --- |
| Authentication | JWT access token (short-lived) | API cá nhân Learner/Admin | §1 |
| Session continuation | Refresh token (rotate + revoke) | Làm mới access token | §1 |
| Mobile biometric unlock | Expo Local Authentication + SecureStore | Mở khóa app/token cục bộ bằng vân tay/Face ID sau khi đã login | §1 |
| Web admin strong login | WebAuthn/passkey (optional) hoặc OTP/MFA | Tăng bảo vệ tài khoản Admin nếu mở rộng beyond MVP | §1 |
| Password security | bcrypt / argon2 hash | Lưu mật khẩu an toàn | §1 |
| Email verification | OTP qua email (TTL ≤ 10m, max 5, cooldown ≥ 60s) | Signup, forgot password | §3 |
| Authorization | Role-based (ROLE_LEARNER, ROLE_ADMIN) + owner checks | Data isolation | §2 |
| Upload security | MIME allowlist + size validation (avatar ≤ 5MB, scan ≤ 10MB) | Media upload | §5 |
| Storage access | Presigned URL ngắn hạn (TTL ≤ 15m) | Upload/read private media | §6 |
| Service-to-service | Internal network hoặc service token | Backend → AI service | §1 |
| API docs | Swagger env-gated (off/restricted production) | Tránh lộ surface | §1 |
| Idempotency | Idempotency key cho reward/XP/coin, quiz check/complete | Retry không chấm/cộng trùng | §4 |
| Error safety | Generic auth error messages | Chống email enumeration | §10 |

### 5.2 Quy tắc bảo mật

1. **Không** lưu/log password, token, OTP, secret key — ở bất kỳ lớp nào.
2. Mobile **không** gọi trực tiếp database, Redis hoặc AI service.
3. Biometric trên mobile chỉ mở khóa secret/token cục bộ; backend vẫn xác thực bằng JWT/refresh token, không nhận/lưu dữ liệu vân tay/Face ID.
4. Learner chỉ truy cập dữ liệu cá nhân (`owner_id = currentUser.id`).
5. Admin chỉ truy cập qua CMS APIs với `ROLE_ADMIN`.
6. Object key do backend sinh (UUID); **không** dùng tên file user.
7. Presigned URL phải có TTL ngắn và gắn với object key cụ thể.
8. MVP **không** xử lý thanh toán tiền thật; nếu có payment cần stack riêng.
9. Secrets quản lý qua env/secret manager; **không** commit vào VCS.

---

## 6. Database Stack

### 6.1 Công nghệ

| Công nghệ | Vai trò | Ghi chú |
| --- | --- | --- |
| **MySQL / MariaDB** | Database chính | Source of truth cho toàn bộ dữ liệu nghiệp vụ |
| **JPA / Hibernate** | ORM | Truy cập dữ liệu, relationship mapping, lazy/eager loading |
| **SQL index / FULLTEXT** | Tối ưu tra cứu | Dictionary search, SRS queue, leaderboard |
| **Flyway / Liquibase** (nếu bổ sung) | Schema migration | Version control cho schema changes |

### 6.2 Nhóm dữ liệu

| Nhóm | Entity / Bảng tiêu biểu | SS | Milestone |
| --- | --- | --- | --- |
| **Identity** | `users`, `authorities`, `refresh_tokens`, `otp_tokens` | SS-03 | M1 |
| **Dictionary** | `words`, `definitions`, `translations`, `pronunciations`, `word_relations`, `object_word_mappings` | SS-04 | M1 |
| **Topic & Vocabulary** | `collections`, `topics`, `topic_items`, `schemas`, `schema_attribute_groups`, `schema_attributes`, `topic_item_attribute_groups`, `topic_item_attribute_values` | SS-05, SS-08 | M1 |
| **Recognition** | `scan_requests`, `scan_detections` | SS-06 | M2 |
| **Template & SRS** | `templates`, `template_elements`, `template_fields`, `fsrs_records` | SS-09, SS-11 | M1, M3 |
| **Quiz** | PLANNED — chưa chốt tên bảng ([database.md](../db/database.md) §3A) | SS-10 | M3 |
| **Progress** | `learning_events` (aggregate query trực tiếp từ `fsrs_records`, streak trên `users`) | SS-12 | M3 |
| **Gamification** | `mission_templates`, `user_daily_missions`, `user_daily_mission_progress_logs`, `user_daily_mission_claims`, `user_word_credits`, `badges`, `user_badges`, `user_badge_word_credits` ([badges.md](../decisions/badges.md) §7), `experience_logs`, `coin_transactions` (Leaderboard: chưa thiết kế schema) | SS-13 | M4 |
| **Economy** | `shop_items`, `user_items`, `booster_activations`, `coin_transactions`, `levels` | SS-14 | M4 |
| **Media** | `storage_metadata` | SS-16 | M1 |
| **Notification** | `notifications`, `user_notifications` | SS-15 | M3 |

### 6.3 Index quan trọng

| Use case | Index | Lý do |
| --- | --- | --- |
| Login | UNIQUE `users.email` | Lookup nhanh + chống trùng |
| Dictionary search | INDEX `words.word` normalized; FULLTEXT nếu phù hợp | Lookup p95 < 500ms |
| Personal vocabulary | UNIQUE `(topic_id, word_id)` trên `topic_items` | Chống trùng từ vựng trong cùng một Topic |
| SRS review queue | INDEX `(user_id, due_at, card_state)` trên `fsrs_records` | Daily review query |
| Quiz history | INDEX `(user_id, created_at)` trên bảng Quiz session (PLANNED) | Pagination |
| Learning events | INDEX `(user_id, event_type, created_at)` | Progress aggregate |
| Object-word mapping | INDEX `(label)` trên `object_word_mappings` | AI label → Word lookup |
| Media owner | INDEX `(owner_id, media_type)` trên `storage_metadata` | User media lookup |
| Notifications | INDEX `(user_id, is_read, created_at)` trên `user_notifications` | Notification list |
| Leaderboard | INDEX `(scope, score)` hoặc Redis sorted set | Ranking query |

### 6.4 Dictionary import

| Thuộc tính | Chi tiết |
| --- | --- |
| Nguồn | SQLite từ minhqnd/dictionary |
| Quy mô | ~357,729+ từ vựng, ~443,116+ định nghĩa |
| Xử lý | Chuẩn hóa, batch import → MySQL/MariaDB |
| Mapping | → `Word` / `Definition` / `Translation` / `Pronunciation` |
| Chất lượng | Xử lý trùng lặp, thiếu nghĩa, thiếu phiên âm, encoding issues |
| Quy trình | Test subset → validate quality → import full → create indexes |

### 6.5 Lý do chọn

| Quyết định | Lý do |
| --- | --- |
| MySQL/MariaDB | Ổn định, mature ecosystem, phù hợp Spring Data JPA; FULLTEXT search cho dictionary |
| JPA/Hibernate | Relationship mapping phong phú cho domain phức tạp (Word ↔ Definition ↔ Translation) |
| Index strategy | Dictionary lookup p95 < 500ms; SRS queue cần sorted index theo due_at |

---

## 7. Redis / Cache Stack

### 7.1 Công nghệ

| Công nghệ | Vai trò | Ghi chú |
| --- | --- | --- |
| **Redis** | In-memory data store | Cache, sorted set, counter |
| **Redisson** | Redis client cho Java | Distributed lock, advanced data structures |

### 7.2 Use cases

| Use case | Cơ chế Redis | TTL đề xuất | Ghi chú |
| --- | --- | --- | --- |
| Dictionary cache | Key-value (word detail/translation) | 1–24h | Cache từ phổ biến, giảm DB query |
| Leaderboard | Sorted set (ZADD/ZRANGEBYSCORE) | 5–15m | Ranking global/period — không full-scan aggregate |
| Home dashboard summary | Key-value aggregate cache | 1–5m | Giảm query nặng progress/stats |
| Mission state | Không cache (đọc thẳng DB, [daily_mission.md](../decisions/daily_mission.md) §9) | — | — |
| AI label → Word mapping | Key-value | 24h | Cache mapping label → Word ID |
| Rate limiting | Counter (INCR/EXPIRE) | Window-based | OTP, login, upload nếu triển khai |
| Distributed lock | Redisson lock | Auto-release | Tránh cộng reward trùng concurrent |

### 7.3 Quy tắc

1. Redis **không** là source of truth — mọi dữ liệu rebuild được từ database/events.
2. Key prefix theo môi trường: `snapvocab:{env}:{module}:{key}`.
3. TTL rõ ràng cho mọi cache tạm thời.
4. Redis unavailable → backend degrade gracefully (query DB trực tiếp), không crash.
5. Redis chỉ bắt buộc từ Milestone 3/4 (Leaderboard, Rate limiting, Gamification). Trong M1/M2, hệ thống hoàn toàn có thể chạy không cần Redis nhờ DB index cho tra cứu từ điển.
5. Cache tạm thời phải có TTL; không cache vĩnh viễn.

---

## 8. AI Service Stack

### 8.1 Công nghệ

| Công nghệ | Vai trò | Ghi chú |
| --- | --- | --- |
| **Python 3.10+** | Runtime | Ecosystem ML/AI phong phú |
| **FastAPI** | HTTP API framework | Async, OpenAPI tự động, lightweight |
| **Uvicorn** | ASGI server | 1 process; inference chạy trong thread riêng sau semaphore 1 slot để `/health` vẫn trả lời |
| **Florence-2-large** | Open-vocabulary detection (VLM) | Production (`.env.serverless`), zero-shot; `base` chỉ để chạy thử trên CPU |
| **CLIP (ViT-B/32)** | Vision-language matching | Có trong mã nhưng **không** được nạp ở production (chỉ dùng khi bật từ vựng nền) |
| **PyTorch** | Model runtime | CPU hoặc CUDA (fp16 trên GPU) |
| **Pillow** | Image preprocessing | Xoay EXIF, resize, vẽ box (tùy chọn) |
| **NLTK / WordNet** | Linguistic filter | Gán từ loại, lấy cụm danh từ, kiểm tra nhãn thuộc từ điển, đưa về dạng số ít (`headword`), xét đồng nghĩa khi khử trùng |
| **Docker + RunPod Serverless** | Triển khai | Image đóng sẵn trọng số; endpoint load balancing scale-to-zero, health check `/ping` |
| **NumPy** | Array operations | Bounding box math |

SAM chỉ dùng trong thực nghiệm (A0) và không có trong mã sản phẩm: app hiển thị ảnh gốc và tự vẽ box theo toạ độ. Lý do chọn và số liệu: [ai_recognition.md](../decisions/ai_recognition.md).

### 8.2 Pipeline chi tiết

```text
Input Image
  │
  ├── Xoay theo EXIF + resize (cạnh dài ≤ MAX_INPUT_SIZE)
  │
  ├── Florence-2
  │   ├── <OD> — Object Detection                         (luôn bật)
  │   ├── <MORE_DETAILED_CAPTION> → <CAPTION_TO_PHRASE_GROUNDING>
  │   │   — Self-grounding                                (mặc định bật)
  │   ├── Tiled OD — 4 ô chồng lấn (bắt vật nhỏ)          (mặc định tắt)
  │   ├── <DENSE_REGION_CAPTION>                          (mặc định tắt)
  │   └── Grounding bộ từ vựng nền + CLIP xác thực        (mặc định tắt)
  │
  ├── Loại box < 0,4% hoặc > 85% diện tích ảnh
  ├── Lọc nhãn theo từ điển (WordNet, kiểm tra từ cuối)
  ├── NMS 2 tầng (cùng nhãn / nhãn liên quan) + 1 box / nhãn
  │
  └── Output
      ├── label, headword (từ cuối, số ít)
      ├── source (od | od_tile | self | dense | base)
      ├── reliability (HIGH | MEDIUM | LOW, suy ra từ source)
      ├── box {x1, y1, x2, y2} trong hệ image_width × image_height
      └── [ảnh vẽ sẵn box — chỉ khi RETURN_ANNOTATED_IMAGE=true]
```

### 8.3 Độ tin cậy (Reliability)

Florence-2 sinh chuỗi văn bản nên **không** có xác suất thật cho từng box. Trường `score` trong response chỉ là hằng số theo nguồn (dùng để xếp hạng khi khử trùng), **không** được hiển thị như độ tin cậy. Thay vào đó AI trả `reliability`:

| `source` | Nguồn | `reliability` mặc định |
| --- | --- | --- |
| `od`, `od_tile` | `<OD>` trên toàn ảnh / trên ô | `HIGH` |
| `self`, `dense` | Tự mô tả rồi ground / mô tả vùng | `MEDIUM` |
| `base` | Grounding bộ từ vựng nền (đã qua CLIP) | `LOW` |

Bảng map đổi được qua `RELIABILITY_BY_SOURCE`. Backend lọc lần cuối theo `scan.min-reliability`; mobile tô màu box theo `reliability`.

### 8.4 Hiệu năng

| Metric | Giá trị | Ghi chú |
| --- | --- | --- |
| Word Semantic F1, 120 ảnh tự chụp (Final) | 37,37% (P 37,61 / R 37,12) | Pipeline sản phẩm, Florence-2-large, Tesla T4 — YOLOv8s: 28,68% |
| Word Semantic F1, 180 ảnh COCO (Final) | 35,77% | YOLOv8s: 81,11% (tập lớp trùng COCO) |
| Từ đúng / ảnh · ảnh có ≥ 1 từ đúng | 3,075 · 95% | Bộ ảnh tự chụp |
| Thời gian · VRAM đỉnh | 5,565 s/ảnh · 2,86 GB | Tesla T4, không tính nạp mô hình |
| `<OD>` alone | 12s, 4 nhãn, 4/33 đúng | Florence-2-base, CPU, 1 ảnh bếp — số đo ghi trong `app/config.py`, chỉ để tham khảo |
| + self-grounding (mặc định) | 34s, 16 nhãn, 13/33 đúng | Như trên |
| + tiled OD | 64s, 17 nhãn, 14/33 đúng | Như trên |
| + từ vựng nền | 83s, 30 nhãn, 18/33 đúng (~40% sai) | Như trên |
| `num_beams` 3 → 1 | nhanh hơn 24%, mất 46% nhãn đúng | Giữ 3 |
| Hardware | Production: RunPod Serverless GPU 16–24 GB; CPU chỉ chạy được bản base để thử | |

### 8.5 Contract với backend

| Thuộc tính | Mô tả |
| --- | --- |
| Giao thức | HTTP, `POST /api/v1/detect-url` (đồng bộ) hoặc `POST /api/v1/detect-async` + webhook HMAC (bất đồng bộ); `POST /api/v1/detect` multipart chỉ còn cho endpoint cũ |
| Header | `X-Request-Id` (= `ScanRequest.id`), `X-Service-Token` (khi đặt `SERVICE_TOKEN`), `Authorization: Bearer` (API key của RunPod) |
| Output | `request_id`, `model_version`, `processing_time_ms`, `detections[]` (label, headword, score, source, reliability, box), `image_width`, `image_height` |
| Error | `{"error": {"code", "message"}}`: `INVALID_REQUEST`, `INVALID_IMAGE`, `UNAUTHORIZED`, `MODEL_NOT_READY`, `QUEUE_FULL`, `MODEL_ERROR`. Không có vật thể → danh sách rỗng, không phải lỗi |
| Timeout | Backend `ai-service.read-timeout-ms` (mặc định 120 s ở dev và prod), `cold-start-retries` khi worker đang khởi động |
| Logging | `request_id`, `model_version`, số object, `time_ms`, lỗi |

### 8.6 Lý do chọn

| Quyết định | Lý do |
| --- | --- |
| FastAPI | Nhẹ, async, OpenAPI tự động; phù hợp service AI độc lập |
| Florence-2 (zero-shot) | Open-vocabulary — gọi tên vật ngoài tập lớp đóng; đúng mục tiêu học từ mới |
| OD + Tiled OD + Self-grounding | Trên ảnh tự chụp, Tiled OD và Self-grounding là hai kỹ thuật làm tăng Word F1 trong Ablation; pipeline đạt Word F1 cao nhất trong 6 pipeline ở Final |
| Bỏ SAM | App tự vẽ box trên ảnh gốc (tương tác được, nhẹ hơn); SAM ViT-H tốn VRAM và thời gian |
| Không CLIP | Ablation A4: CLIP tăng Precision nhưng giảm Recall, F1 không cải thiện |
| Tách service | Backend Java không phải quản lý Python/GPU runtime; scale AI độc lập |
| Zero-shot MVP | Tránh vocabulary collapse khi fine-tune; fine-tune LoRA là hướng mở rộng |

---

## 9. Object Storage Stack

### 9.1 Công nghệ

| Môi trường | Công nghệ | Ghi chú |
| --- | --- | --- |
| Dev/Local | Kho tương thích S3 chạy bằng Docker Compose (`compose.dev.yml`) | Cùng code path với production |
| Production | MinIO (container Docker trên máy chủ Oracle Cloud) | Bucket private, truy cập qua presigned URL |
| Access protocol | S3-compatible API qua MinIO Java client | Backend dùng một `StorageService` cho mọi môi trường |
| Upload flow | Presigned URL (PUT) | Mobile upload trực tiếp, an toàn |
| Metadata | Database `storage_metadata` | owner, object key, MIME, size, type |

### 9.2 Media types

| Media | Source | Giới hạn | Milestone |
| --- | --- | --- | --- |
| Avatar | Edit profile | ≤ 5MB, image/* | M1 |
| Scan image | `POST /api/scan/upload-url` → `scans/{userId}/{uuid}.{ext}` | ≤ 10MB, jpeg/png/webp | M2 |
| Item asset | Admin upload (shop/gamification) | — | M4 |

### 9.3 Quy tắc

1. Bucket **private** — không public trực tiếp.
2. Object key do backend sinh (UUID) — **không** dùng tên file user.
3. Presigned URL TTL ngắn (upload: 10–15m, download: ≤ 15m).
4. Validate object ở upload-complete (MIME allowlist + size check).
5. Cleanup orphan objects (object không còn tham chiếu DB) định kỳ.
6. Không xóa binary trước khi DB transaction xác nhận.

### 9.4 Lý do chọn

| Quyết định | Lý do |
| --- | --- |
| MinIO trên máy chủ riêng | S3-compatible, chạy cùng máy chủ Oracle với backend, không phát sinh phí dịch vụ lưu trữ ngoài |
| MinIO (dev) | S3-compatible local — cùng code path với production |
| Presigned URL | Mobile upload trực tiếp — giảm tải backend; an toàn (TTL ngắn) |

---

## 10. API Documentation Stack

### 10.1 Công nghệ

| Công nghệ | Vai trò |
| --- | --- |
| **Swagger UI** | Kiểm thử API trực quan trên browser |
| **OpenAPI 3.0** | Chuẩn schema API (JSON/YAML) |
| **Springdoc OpenAPI** | Sinh docs tự động từ Spring Boot controller/DTO |

### 10.2 API groups (tags)

| Tag | Module | Mô tả |
| --- | --- | --- |
| `auth` | Identity | Register, login, OTP, refresh, logout, forgot/reset password |
| `user` | Identity | Profile view/edit |
| `word` | Dictionary | Search, word detail, pronunciation, translation |
| `topic` | Topic | Collections, topics, topic items |
| `storage` | Storage | Presigned upload, upload complete, access URL |
| `recognition` | Recognition | Submit scan, detection result |
| `vocabulary` | Vocabulary | Topic cá nhân, TopicItem CRUD |
| `flashcard` | Flashcard | Study session theo Template, recall rating |
| `quiz` | Quiz | Quiz setup, play, result, history |
| `srs` | SRS | Review queue, FSRS rating submit |
| `progress` | Progress | Stats, home summary, streak, accuracy |
| `gamification` | Gamification | Missions, badges, XP, leaderboard |
| `economy` | Shop | Wallet, shop, inventory |
| `notification` | Notification | Notification list/read, device token |
| `admin` | Admin | User management, dict CRUD, dashboard stats |

### 10.3 Quy tắc

- API groups rõ ràng theo tags.
- DTO schema trong OpenAPI spec.
- Error response format thống nhất (`success/data/error/requestId`).
- Endpoint nội bộ (backend ↔ AI) tách rõ với endpoint public/mobile.
- Swagger UI bật ở dev/staging; tắt hoặc restrict production.
- **Không** hardcode secrets hoặc thông tin môi trường thật vào docs.

---

## 11. Design / UI Stack

### 11.1 Công cụ

| Công cụ / Thành phần | Vai trò |
| --- | --- |
| **Figma** | Thiết kế màn hình, prototype, interactive flow |
| **Design System** (MH-SYSTEM-01) | Chuẩn hóa component, tokens, states trong app |

### 11.2 Design System components

| Category | Components |
| --- | --- |
| **Colors** | Primary, secondary, accent, semantic (success/warning/error/info) |
| **Typography** | Font family, sizes, weights, line height |
| **Buttons** | Primary, secondary, ghost, disabled, loading |
| **Inputs** | Text, password, OTP (digit), search, error state |
| **Cards** | Vocabulary card, quiz card, mission card, topic card |
| **Badges/Chips** | Learning state badge (new/learning/reviewing/mastered suy từ FSRS `state` + `stability`), source tag (SCAN/DICT/TOPIC), reliability badge |
| **Navigation** | Tab bar, header, back button |
| **Gamification** | XP bar, Coin badge, Streak flame, Level badge, Progress bar, Mission progress |
| **Leaderboard** | Leaderboard row, rank indicator, avatar |
| **Flashcard** | Front/back card, flip animation, FSRS rating buttons |
| **States** | Loading spinner/skeleton, empty state (illustration + CTA), error state (retry button), success |
| **Icons** | Icon set usage, semantic mapping |

### 11.3 Màn hình (30 tổng cộng)

| Trạng thái | Số lượng |
| --- | --- |
| Đã thiết kế (Figma) | 23 |
| Cần bổ sung / làm rõ | 7 |
| **Tổng** | **30** |

---

## 12. Thư viện mã nguồn mở đề xuất

Danh sách dưới đây ưu tiên thư viện phổ biến, dễ thay thế và phù hợp MVP đồ án. Khi triển khai thật cần pin version, kiểm tra license và quét lỗ hổng dependency trước khi release.

| Nhóm | Thư viện / dự án | Áp dụng | Vai trò |
| --- | --- | --- | --- |
| Mobile biometric | `expo-local-authentication` | Mobile | Vân tay/Face ID để mở khóa app hoặc xác nhận thao tác nhạy cảm sau login |
| Mobile secure storage | `expo-secure-store` | Mobile | Lưu refresh token/secret nhỏ trong Keychain/Keystore |
| Mobile camera/media | `expo-camera`, `expo-image-picker`, `expo-image-manipulator` | Mobile | Chụp/chọn/nén ảnh trước khi upload recognition |
| Mobile TTS | `expo-speech` | Mobile | Phát âm từ vựng on-device khi `audioUrl = null`; fallback cho AUDIO field trong flashcard/word detail; xem ARC-12 |
| Mobile STT (Voice Search) | `expo-speech-recognition` | Mobile | Capture giọng nói tiếng Việt → text → gửi `/words/search` reverse-lookup; không cần STT cloud API; xem ARC-12 |
| Mobile state/cache | `@tanstack/react-query`, `zustand`, `react-native-mmkv` | Mobile | Server state, client preferences, cache nhẹ |
| Mobile form/schema | `react-hook-form`, `zod` | Mobile/Web | Form validation thống nhất, giảm lỗi request DTO |
| Mobile UI utility | `react-native-reanimated`, `react-native-gesture-handler`, `lucide-react-native` | Mobile | Animation, gesture, icon |
| Web admin UI | `shadcn/ui`, `@radix-ui/*`, `tailwindcss`, `lucide-react` | Web Admin | Component accessible, style nhanh, icon nhất quán |
| Web admin data | `@tanstack/react-query`, `@tanstack/react-table` | Web Admin | API cache, bảng CMS có sort/filter/pagination |
| Web admin chart | `recharts` | Web Admin | Dashboard chart cho thống kê vận hành/sử dụng |
| Web admin passkey | `@simplewebauthn/browser`, `@simplewebauthn/server` | Web Admin optional | WebAuthn/passkey/MFA cho tài khoản Admin nếu cần hardening |
| Backend auth/security | Spring Security, `jjwt` hoặc `nimbus-jose-jwt`, bcrypt/Argon2 | Backend | JWT, password hashing, token validation |
| Backend mapping/docs | MapStruct, Lombok, Springdoc OpenAPI | Backend | DTO mapping, giảm boilerplate, API docs |
| Backend DB/migration | Hibernate, Flyway hoặc Liquibase, Testcontainers | Backend | ORM, schema migration, integration test với DB thật |
| Backend storage | MinIO Java client | Backend | Presigned URL, một `StorageService` cho mọi môi trường |
| AI service | FastAPI, PyTorch, Transformers, Pillow, NumPy | AI | API inference, model runtime, xử lý ảnh |
| AI models | Florence-2, CLIP (tùy chọn) | AI | Object detection zero-shot, semantic verification |
| Quality/test | Jest, React Native Testing Library, node:test + happy-dom, JUnit 5, Mockito, unittest | Multi-layer | Unit/component/E2E/integration test |

### 12.1 Nguyên tắc chọn thư viện

1. Ưu tiên thư viện mã nguồn mở có cộng đồng lớn, release đều, tài liệu rõ.
2. Không thêm thư viện chỉ để giải quyết việc có thể làm đơn giản bằng framework hiện có.
3. Với auth/storage/crypto, ưu tiên thư viện battle-tested thay vì tự viết.
4. Kiểm tra license tương thích đồ án/sản phẩm trước khi dùng dataset/model/library.
5. Pin version theo milestone; nâng cấp Expo/Next/Spring theo branch riêng và test đầy đủ.
6. Với biometric/passkey, phải phân biệt rõ: biometric là xác nhận cục bộ; passkey/WebAuthn là credential chuẩn phía web/backend.

---

## 13. Testing Stack

### 13.1 Công cụ theo lớp

| Lớp | Công cụ | Kiểm thử |
| --- | --- | --- |
| **Mobile unit/component** | Jest, React Native Testing Library | Component render, form validation, state management |
| **Mobile E2E** | Maestro hoặc công cụ E2E tương đương | Auth flow, biometric unlock mock, search, camera mock, quiz, profile |
| **Web admin unit/component** | Jest/Vitest, React Testing Library | Admin table/form/dialog, route guard, validation schema |
| **Web admin E2E** | Playwright | Admin login, user management, dictionary/topic CRUD, mission/shop CMS |
| **Backend unit** | JUnit 5, Mockito | Service logic, validators, FSRS algorithm, reward rules |
| **Backend integration** | Spring Boot Test, Testcontainers (nếu có) | Controller + DB + Security end-to-end |
| **API contract** | Swagger/OpenAPI + API client tests | Request/response schema validation |
| **AI service** | unittest (pipeline + API, mock mô hình) | Inference endpoint, no-object, invalid image, timeout |
| **Storage** | Integration smoke test | Presigned upload, upload-complete, private access |
| **System smoke** | Script/API tests | Auth, word search, upload, recognition, save word, quiz/SRS |

### 13.2 Test flows quan trọng

| # | Flow | Modules liên quan | Priority |
| --- | --- | --- | --- |
| 1 | Register → OTP verify → Login → Refresh → Logout | Identity | Critical |
| 2 | Search word → Word detail → Save to personal Topic | Dictionary, Vocabulary | Critical |
| 3 | Camera/detection → AI detect → Map word → Save TopicItem | Recognition, AI, Vocabulary | Critical |
| 4 | Flashcard session → FSRS rating → FsrsRecord update | Flashcard, SRS | Critical |
| 5 | Quiz setup → Play (check từng câu / từng cặp) → Complete → Result | Quiz | High |
| 6 | SRS due queue → Review → Rating → FsrsRecord update | SRS, Flashcard | High |
| 7 | Avatar upload (presigned) → Upload complete → Profile update | Storage, Identity | High |
| 8 | Topic browse → Save from topic → TopicItem created | Topic, Vocabulary | Medium |
| 9 | Reward idempotency (retry claim → no duplicate XP/coin) | Gamification | High |
| 10 | No-object / low-reliability / AI timeout → error state | Recognition, AI | High |
| 11 | Admin login → dashboard → dictionary/topic edit | Web Admin, Identity, Dictionary/Topic | High |
| 12 | Biometric unlock enabled → app restart → local auth success/fail → token access policy | Mobile, Identity | High |

### 13.3 Lý do chọn

| Quyết định | Lý do |
| --- | --- |
| Jest + RNTL | Standard cho React Native; component testing nhanh |
| Playwright | Phù hợp web admin E2E trên browser thật: login, table, form, route guard |
| JUnit + Mockito | Standard cho Spring Boot; mock dependencies dễ |
| Testcontainers | Integration test với DB thật trong container; không mock SQL |
| Maestro | Mobile E2E declarative, dễ viết flow test |
| unittest | Có sẵn trong Python; kiểm thử pipeline hậu xử lý và API mà không cần GPU |

---

## 14. Build & Deployment Stack

### 14.1 Công nghệ build

| Thành phần | Build tool | Artifact |
| --- | --- | --- |
| Mobile | Expo CLI / EAS Build | APK, IPA, OTA update |
| Web Admin | Vite build | Static SPA đóng trong Docker image, triển khai qua Jenkins |
| Backend | Maven | JAR (hoặc Docker container) |
| AI Service | Dockerfile (requirements.txt + trọng số Florence-2 + dữ liệu NLTK) | Docker image chạy trên RunPod Serverless |
| Database | SQL migration scripts | Schema + seed data |
| Redis | Managed Redis hoặc container | — |
| Storage | MinIO bucket (prod) / kho tương thích S3 (dev) | — |
| Docs | Markdown + Swagger/OpenAPI | — |

### 14.2 CI/CD pipeline

```text
┌─────────────────────────────────────────────────────────────────────┐
│                          CI/CD PIPELINE                              │
│                                                                     │
│  MOBILE                                                             │
│  commit → typecheck → lint → jest → build preview → test flows     │
│                                      → build release (milestone)    │
│                                                                     │
│  WEB ADMIN                                                          │
│  commit → typecheck → lint → component tests → Playwright smoke    │
│                                         → build/deploy admin site   │
│                                                                     │
│  BACKEND                                                            │
│  commit → mvn test → package JAR → deploy staging                  │
│                                   → smoke test (health/auth/word)   │
│                                   → deploy production (approved)    │
│                                                                     │
│  AI SERVICE                                                         │
│  commit → install deps → unittest (pipeline + API)                 │
│                        → package container → deploy staging         │
│                        → backend integration test                   │
│                        → deploy production (approved)               │
│                                                                     │
│  DATABASE                                                           │
│  schema change → migration script → apply staging → verify         │
│                                   → apply production                │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 15. Environment Configuration

### 15.1 Biến cấu hình theo nhóm

| Nhóm | Biến cấu hình | Ghi chú |
| --- | --- | --- |
| **Mobile** | `API_BASE_URL`, `APP_ENV`, feature flags | Theo môi trường (dev/staging/prod) |
| **Web Admin** | `NEXT_PUBLIC_API_BASE_URL`, `ADMIN_APP_ENV`, `ADMIN_BASE_URL`, feature flags | Theo môi trường; không đưa secret vào biến public |
| **Backend app** | `APP_ENV`, `API_BASE_PATH`, `APP_BASE_URL` | Server config |
| **Database** | `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USERNAME`, `DB_PASSWORD` | Không commit secret |
| **Redis** | `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD` | Password nếu yêu cầu |
| **JWT** | `JWT_SECRET`, `JWT_ACCESS_TTL`, `JWT_REFRESH_TTL` | Secret đủ mạnh, rotate được |
| **Mail** | `MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD`, `MAIL_FROM` | SMTP/API provider |
| **Storage** | `STORAGE_ENDPOINT`, `STORAGE_BUCKET`, `STORAGE_ACCESS_KEY`, `STORAGE_SECRET_KEY`, `STORAGE_REGION` | MinIO/S3-compatible |
| **AI Service** | `AI_SERVICE_BASE_URL`, `AI_SERVICE_TIMEOUT_MS`, `AI_SERVICE_TOKEN` | Timeout mặc định 60s |
| **Upload** | `MAX_AVATAR_SIZE`, `MAX_SCAN_SIZE`, `ALLOWED_IMAGE_TYPES` | Validate media |
| **OpenAPI** | `OPENAPI_ENABLED`, `SWAGGER_UI_ENABLED` | Env-gated |
| **OTP** | `OTP_TTL_MINUTES`, `OTP_MAX_ATTEMPTS`, `OTP_RESEND_COOLDOWN_SECONDS` | Safety rules |

### 15.2 Quy tắc

1. **Không** commit secrets vào VCS.
2. **Không** copy password/token thật vào tài liệu.
3. Tách config local/staging/production.
4. Production secrets quản lý bằng secret manager/env an toàn.
5. Mobile config tách biệt per build variant.
6. Web admin không expose secret qua `NEXT_PUBLIC_*`; mọi secret phải nằm ở backend/env server-side.

---

## 16. Observability Stack

### 16.1 Logging

| Hạng mục | Nội dung cần log |
| --- | --- |
| API request | `requestId`, method, path, status, latency, userId |
| Auth | Login fail/success, OTP fail/expire, refresh fail, registration, biometric unlock enable/disable event (không log biometric data) |
| Admin | Admin login/logout, forbidden access, user lock/unlock, dictionary/topic/gamification changes |
| Recognition | `requestId`, image metadata, modelVersion, processingTimeMs, object count, errors |
| Storage | upload-init, upload-complete, validation fail, orphan cleanup |
| Dictionary | Lookup latency, not-found rate, import job result |
| Learning | Save word, flashcard recall, quiz check / complete, SRS review |
| Gamification | XP/coin transaction, mission complete, badge sync (số badge cấp mỗi lần, lỗi 409/500), idempotent duplicate ignored |
| Notification | Push sent/fail, device token register/expire |
| System | DB/Redis/Storage/AI availability, exception rate, unhandled errors |

### 16.2 Health checks

| Check | Thành phần | Mục đích |
| --- | --- | --- |
| `/health` | Backend | Backend process sống |
| DB check | Backend | Kết nối database |
| Redis check | Backend | Kết nối Redis |
| Storage check | Backend | Bucket/presigned URL hoạt động |
| AI check | Backend/AI | AI model loaded + ready |
| Mail check | Backend | Mail provider config hợp lệ |

### 16.3 Alerts

| Alert | Severity |
| --- | --- |
| Backend error rate > 5% (5xx) | Critical |
| AI service unavailable | Critical |
| AI timeout rate > 20% | Warning |
| Database connection failure | Critical |
| Redis unavailable | Warning |
| Storage upload failure rate > 10% | Warning |
| Mail OTP gửi lỗi liên tục | Warning |

---

## 17. Tech Stack theo Milestone

| Milestone | Stack trọng tâm |
| --- | --- |
| **M1 — Core Auth & Vocabulary** | React Native/Expo, Expo SecureStore, Spring Boot, Spring Security/JWT, MySQL/MariaDB (dictionary import 357K+), MinIO/S3 (avatar), Spring Mail (OTP), Swagger |
| **M2 — Camera/Recognition** | Expo Camera/Image Picker/Image Manipulator, Storage scan image, FastAPI + Florence-2 (GPU), Recognition API (`/api/scan`, hàng đợi + poll), ObjectWordMapping |
| **M3 — Learning Engine** | Flashcard/Quiz/SRS backend services, Template management, Progress aggregate, Notification (Expo Push/FCM), TanStack Query learning screens, biometric unlock optional, tests SRS/quiz |
| **M4 — Gamification & Admin Production** | Redis leaderboard sorted set, Mission/Badge/Coin/Shop services, Admin CMS (React + Vite), node:test cho admin, MinIO + Jenkins trên Oracle Cloud, Observability hardening, CI/CD |

---

## 18. Rủi ro tech stack

| # | Rủi ro | Ảnh hưởng | Kiểm soát |
| --- | --- | --- | --- |
| 1 | Florence pipeline nặng (GPU T4, ~15–30s/ảnh) | AI service chậm, UX kém | Hàng đợi AI giới hạn worker/GPU, quota scan/ngày/Learner, timeout 60s, GPU T4+, scale AI riêng; dev có thể mock inference |
| 2 | Florence hallucination (label sai) | Từ sai trên flashcard | Lọc từ điển + loại box quá nhỏ/lớn; CLIP (sàn 0.23) khi bật từ vựng nền; hiển thị `reliability` |
| 3 | Vocabulary collapse nếu fine-tune | Mất khả năng gọi từ mới | MVP giữ zero-shot; fine-tune kèm phép đo word-F1 hai chiều |
| 4 | Dictionary lớn (357K+ từ) | Import/search chậm | Batch import, index, cache từ phổ biến (Redis) |
| 5 | Mobile camera permission phức tạp | Scan flow lỗi trên thiết bị | Test thiết bị thật, fallback chọn ảnh từ thư viện |
| 6 | JWT/refresh flow sai | User bị logout hoặc rủi ro bảo mật | Test auth lifecycle đầy đủ, revoke refresh token đúng |
| 7 | Redis bị dùng như DB chính | Mất dữ liệu khi Redis reset | Chỉ dùng Redis làm cache, rebuild từ DB/events |
| 8 | Reward cộng trùng (retry) | Sai coin/XP/leaderboard | Idempotency key + unique transaction + distributed lock |
| 9 | Kho S3 dev/prod khác biệt config | Upload lỗi giữa dev/prod | S3-compatible abstraction, smoke test upload per env |
| 10 | AI label không khớp dictionary Anh-Việt | Không tạo được TopicItem từ scan | ObjectWordMapping + synonym table, dictionary miss state UI |
| 11 | Expo SDK breaking changes | Mobile build fail | Pin Expo SDK version, test upgrade trên branch riêng |
| 12 | Web admin expose secret qua biến public hoặc bundle | Lộ credential/API config nhạy cảm | Chỉ dùng `NEXT_PUBLIC_*` cho cấu hình public; secret nằm backend/server env; review build env trước deploy |
| 13 | Biometric bị hiểu nhầm là xác thực backend | Thiết kế auth sai, khó audit | Biometric chỉ unlock local secret; backend vẫn dùng JWT/refresh; passkey/WebAuthn là optional riêng cho admin |
| 14 | Premium bị hiểu là payment thật | Vượt phạm vi đồ án | MVP không xử lý tiền thật; payment thật cần stack riêng |

---

## 19. Tài liệu liên quan

| Tài liệu | Đường dẫn | Vai trò |
| --- | --- | --- |
| Đặc tả yêu cầu (SRS) | [specs.md](../spec/specs.md) | Source of truth |
| System Architecture | [sa.md](./sa.md) | Kiến trúc tổng thể |
| Server & Deployment | [server.md](./server.md) | Môi trường, ops, smoke test |
| Luồng nghiệp vụ | [buss_mainflow.md](../spec/buss_mainflow.md) | BF — actor, bước, ngoại lệ |
| Phân rã phân hệ | [phan_ra_phan_he_he_thong.md](../spec/phan_ra_phan_he_he_thong.md) | SS — ranh giới module, entities, API |
| Phân rã tính năng | [phan_ra_tinh_nang.md](../spec/phan_ra_tinh_nang.md) | F — sub-feature + AC theo FR |
| Phân rã màn hình | [phan_ra_man_hinh.md](../spec/phan_ra_man_hinh.md) | MH — UI map, navigation, states |
---

## 20. Checklist nghiệm thu tech stack

- [x] Mobile stack: React Native/Expo/TypeScript hỗ trợ auth, biometric unlock, camera, detection, dictionary, topic, vocabulary, flashcard, quiz, SRS, progress, gamification, profile, notification.
- [x] Web admin stack: React/Vite/TypeScript + Tailwind + TanStack Query cho CMS quản trị Admin.
- [x] Backend stack: Spring Boot REST API + Spring Security/JWT + JPA/Hibernate + Spring Mail + Springdoc OpenAPI.
- [x] AI service stack: FastAPI + Florence-2-large zero-shot tách riêng, chạy trên RunPod Serverless GPU.
- [x] Database: MySQL/MariaDB source of truth; dictionary import (357K+ từ) chuẩn hóa; index chiến lược cho lookup/SRS/leaderboard.
- [x] Redis: cache dictionary/ranking, leaderboard sorted set, rate limiting — **không** source of truth.
- [x] Object storage: MinIO (S3-compatible), private bucket, presigned URL, MIME/size validation.
- [x] API docs: Swagger/OpenAPI đủ cho mobile tích hợp; error envelope thống nhất; env-gated.
- [x] Security: JWT + refresh, OTP safety, biometric local unlock, optional admin passkey/WebAuthn, upload validation, presigned TTL, idempotent rewards, no secret logging.
- [x] Testing: Jest + RNTL (mobile), node:test + happy-dom (web admin), JUnit 5 + Mockito (backend), unittest (AI), integration + smoke test.
- [x] Build/CI: Maven + Jenkins (backend), Expo/EAS (mobile), Vite + Jenkins (web admin), Docker (AI), migration scripts (DB).
- [x] Environment config: không chứa secrets trong repo/docs; tách config per env.
- [x] Design System: components cho gamification (XP, coin, badge, streak, progress bar, mission, leaderboard).
- [x] Stack chia theo milestone M1→M4 để triển khai tuần tự, không chặn MVP cốt lõi.
- [x] Thư viện mã nguồn mở đề xuất đã chia theo mobile/web admin/backend/AI/testing và có nguyên tắc chọn.
- [x] Rủi ro tech stack đã nhận diện và có phương án kiểm soát.
- [x] Canonical model: Collection → Topic → TopicItem + Template + FsrsRecord. Không dùng model cũ (Deck/Note/Card, ReviewLog, SavedWord).
- [x] AI pipeline: Florence-2-large zero-shot, OD + Tiled OD + Self-grounding. Không SAM, không CLIP.
- [x] SRS: FSRS trên FsrsRecord (theo topic_item_id).
- [x] Actors: Guest, Learner, Admin (CMS web riêng).
