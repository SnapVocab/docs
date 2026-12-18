# Decision Record — AI nhận diện từ vựng từ ảnh

> **Trạng thái:** ACTIVE · cập nhật 2026-12-18 · nguồn: mã nguồn `snap-vocab-ai` (nhánh `master`), backend `scan/*`, báo cáo đồ án `DoAnTotNghiep26` (mục 2.2 và 3.3.2).
>
> Tài liệu này là nguồn canonical cho phần AI. Các mô tả AI trong [sa.md](../sa/sa.md), [server.md](../sa/server.md), [techstack.md](../sa/techstack.md) và [specs.md](../spec/specs.md) phải khớp với file này.

---

## 1. Bài toán

- **Đầu vào:** ảnh người học chụp hoặc chọn từ thư viện (JPEG, PNG, WEBP, ≤ 10 MB).
- **Đầu ra:** danh sách vật thể, mỗi vật thể gồm nhãn từ vựng tiếng Anh, từ chính (`headword`) để tra từ điển và khung giới hạn trên ảnh.
- **Yêu cầu chính:** nhận diện theo **từ vựng mở** (open-vocabulary). Mô hình tập lớp đóng như YOLO trên COCO chỉ có 80 lớp, bỏ sót nhiều đồ vật đời thường.
- **Tiêu chí chọn giải pháp** (theo thứ tự ưu tiên): (1) chất lượng từ vựng, (2) chất lượng định vị khung, (3) chi phí thời gian và bộ nhớ GPU.

## 2. Phương án đã khảo sát

| Hướng | Mô hình | Ưu điểm | Hạn chế |
| --- | --- | --- | --- |
| Tập lớp cố định | YOLOv8s (80 lớp COCO), YOLO-FT (YOLOv8s tinh chỉnh lên 120 lớp) | Rất nhanh (~0,016 s/ảnh), có confidence thật | Bỏ sót vật ngoài tập lớp; muốn thêm lớp phải gán nhãn và huấn luyện lại |
| Từ vựng lớn nhúng sẵn | YOLOE prompt-free (4.585 lớp) | Nhanh, nhiều từ | Vẫn giới hạn trong danh sách; nhiều nhãn quá chi tiết, Precision thấp |
| Sinh nhãn dạng văn bản | Florence-2 (zero-shot) | Không bị giới hạn danh sách lớp | Chậm hơn; có thể sinh nhãn không có trong ảnh; không có confidence từng khung |

Kỹ thuật hỗ trợ đã thử trong thực nghiệm: Tiled OD, Self-grounding, Dense Region Caption, Targeted grounding, lọc bằng CLIP, lọc bằng SAM, WordNet/NLTK và NMS.

## 3. Cách đánh giá

- **Dữ liệu:** 200 ảnh COCO val2017 và 140 ảnh nhóm tự chụp (171 lớp). Chia ngẫu nhiên (seed 7) thành **Development** 40 ảnh (thử và chọn cấu hình) và **Final** 300 ảnh (180 COCO + 120 cá nhân, chỉ dùng so sánh cuối).
- **Ghép nhãn:** *Strict* (giống nhau sau chuẩn hóa) và *Semantic* (thêm đồng nghĩa WordNet và bảng cặp cố định, vd. mug ↔ cup).
- **Chỉ số chính:** **Word Semantic F1**: so tập từ dự đoán với tập từ thật của từng ảnh, ghép một–một, bỏ qua vị trí. **Box F1** (Strict, IoU ≥ 0,5) đánh giá định vị.
- **Gộp:** Final dùng micro-average (cộng TP/FP/FN cả tập). Ablation và Hybrid dùng trung bình có trọng số theo số khung của hai tập Development (201 và 412); vì P, R, F1 được gộp độc lập nên F1 không bằng 2PR/(P+R) của cùng dòng.
- **Độ bất định:** bootstrap ghép cặp cấp ảnh, 10.000 lần lấy mẫu, khoảng tin cậy 95%.
- **Môi trường đo:** Google Colab, Tesla T4, sau 2 ảnh khởi động, có đồng bộ CUDA, không tính thời gian nạp mô hình.

## 4. Kết quả chính

**Ablation trên Development** (Word Semantic F1, %; hai cột cuối là từng tập):

| Cấu hình | Thay đổi | Gộp | COCO dev | Cá nhân dev |
| --- | --- | --- | --- | --- |
| A0 | OD + Dense Caption + lọc danh từ + NMS + SAM | 41,48 | 58,44 | 33,21 |
| A1 | A0 + Tiled OD | 45,83 | 56,80 | 40,48 |
| A3 | A0 + Self-grounding | 37,92 | 41,44 | 36,21 |
| A4 | A0 + CLIP | 40,86 | 57,58 | 32,70 |
| A6 | A0 bỏ SAM | 41,79 | 59,39 | 33,21 |
| Pipeline đề xuất | OD + Tiled OD + Self-grounding | 39,92 | 44,04 | 37,91 |

Bỏ SAM (A6) không làm giảm F1, giảm thời gian 50,79% và bộ nhớ GPU đỉnh 74,93%. CLIP tăng Precision nhưng giảm Recall, F1 không cải thiện. Không cấu hình kết hợp YOLOE + Florence-2 nào vượt A6.

**Benchmark Final** (%):

| Pipeline | COCO Word F1 | Cá nhân Word P | Cá nhân Word R | Cá nhân Word F1 | Giây/ảnh (T4) |
| --- | --- | --- | --- | --- | --- |
| YOLOv8s | 81,11 | 58,33 | 19,01 | 28,68 | 0,016 |
| YOLO-FT | 78,54 | 60,58 | 16,70 | 26,18 | 0,017 |
| YOLOE-PF | 34,28 | 22,46 | 27,77 | 24,83 | 0,042 |
| Florence-2 Raw (`<OD>`) | 57,76 | 53,08 | 20,82 | 29,91 | 0,923 |
| Florence-2 (A6) | 52,26 | 43,19 | 24,25 | 31,06 | 2,243 |
| **Florence-2 đề xuất** | 35,77 | 37,61 | **37,12** | **37,37** | 5,565 |

Trên bộ ảnh cá nhân, pipeline đề xuất hơn YOLOv8s **+8,69** điểm F1 (CI 95% [5,35; 11,87]), trung bình **3,075 từ đúng/ảnh** và **95%** số ảnh có ít nhất một từ đúng; Novel Box Recall 11,01% (YOLO: 0%). Đổi lại Precision thấp hơn, khoảng 5,1 từ không khớp chú thích/ảnh, và chậm nhất (VRAM đỉnh 2,86 GB). Trên COCO, YOLOv8s tốt nhất vì được huấn luyện đúng 80 lớp đó.

## 5. Quyết định

1. Dùng **Florence-2-large zero-shot** cho chức năng quét ảnh; không tinh chỉnh trọng số.
2. Pipeline sản phẩm gồm ba nhánh **OD toàn ảnh + Tiled OD + Self-grounding**, tổng 4 lượt `generate` mỗi ảnh. **Không** dùng SAM, CLIP, Dense Caption hay từ vựng nền.
3. Ưu tiên Recall: ứng dụng hiển thị khung và mức tin cậy để **người học tự chọn** từ cần lưu, thay vì tự lưu toàn bộ. Cơ chế này hạn chế ảnh hưởng của từ sai tới bộ từ, nhưng không làm tăng Precision của mô hình.
4. YOLOv8s được giữ làm đường cơ sở trong đánh giá; nếu cần ưu tiên tốc độ, Florence-2 (A6) là phương án tham khảo nhanh hơn khoảng 2,48 lần.

## 6. Pipeline sản phẩm

Mã nguồn: `app/pipeline/pipeline.py` (`process_image`), `app/pipeline/florence.py` (`detect`, `dedup_detections`), `app/pipeline/labels.py`.

```text
Ảnh (JPEG/PNG/WEBP ≤ 10 MB)
  → Xoay theo EXIF, RGB, thu nhỏ cạnh dài ≤ 1.400 px (MAX_INPUT_SIZE)
  → Nhánh 1 · OD toàn ảnh        <OD>                                   score 0,90  source=od
  → Nhánh 2 · Tiled OD           <OD> trên 4 ô 0,6W×0,6H (1 batch)       score 0,88  source=od_tile
  → Nhánh 3 · Self-grounding     <MORE_DETAILED_CAPTION>
                                 → <CAPTION_TO_PHRASE_GROUNDING>          score 0,80  source=self
     (mỗi nhãn được làm sạch ngay bằng clean_label)
  → Lọc diện tích khung: 0,4% ≤ diện tích/ảnh ≤ 85%
  → Lọc từ điển: từ chính phải có trong WordNet hoặc kho từ NLTK
  → NMS hai mức: cùng nhãn IoU ≥ 0,5; nhãn liên quan nghĩa IoU ≥ 0,7
  → Unique-by-label: mỗi nhãn giữ một khung có score cao nhất
  → Gắn headword (từ cuối, số ít) và reliability (od/od_tile → HIGH, self → MEDIUM)
```

| Thành phần | Chi tiết | Lý do |
| --- | --- | --- |
| Tiền xử lý | `ImageOps.exif_transpose`, RGB, thu nhỏ khi cạnh dài > 1.400 px | Ảnh điện thoại lưu kèm cờ xoay; tọa độ trả về phải khớp ảnh app hiển thị |
| Tiled OD | 4 ô góc (0;0), (0,4W;0), (0;0,4H), (0,4W;0,4H), hai ô kề chồng 20%; bỏ khung cách mép trong < 8 px; cộng gốc ô để về tọa độ ảnh | Florence-2 đưa ảnh về 768×768 nên vật nhỏ mất chi tiết |
| Self-grounding | Sinh mô tả chi tiết rồi định vị các cụm danh từ trong chính mô tả đó; lỗi ở nhánh này được bỏ qua | Lấy thêm vật mô hình nhắc tới khi mô tả nhưng nhánh OD bỏ sót |
| `clean_label` | Cắt tại giới từ đầu tiên, bỏ hư từ, gán từ loại, lấy cụm danh từ cuối (giữ từ ghép nếu WordNet có), đưa về số ít; loại từ bối cảnh (`kitchen`, `room`), từ chung (`food`, `thing`) và danh từ không chỉ vật thể cụ thể | Nhãn có thể là cả câu; người học cần một từ tra được |
| Score theo nguồn | Hằng số 0,90 / 0,88 / 0,80 | Florence-2 không trả confidence từng khung; điểm này chỉ để xếp thứ tự, **không** phải xác suất |
| Unique-by-label | Một khung cho mỗi từ | Danh sách từ học không cần lặp; Word F1 không đổi, Box F1 giảm (32,22 → 21,27 trên bộ cá nhân) |

Ví dụ `clean_label`: `a white ceramic coffee mug on the wooden table` → `coffee mug` (headword `mug`); `a red car parked on the street` → `car`; `laptops` → `laptop`; `kitchen`, `food`, `happiness` bị loại.

## 7. Cấu hình

| Biến | Production (`.env.serverless`) | Ghi chú |
| --- | --- | --- |
| `FLORENCE_MODEL_ID` | `microsoft/Florence-2-large` (~0,77 tỷ tham số) | Trọng số được đóng sẵn trong image Docker |
| `ENABLE_TILED_OD` / `ENABLE_SELF_GROUNDING` | `true` / `true` | `model_version` = `Florence-2-large/od+tiled+self` |
| `ENABLE_DENSE_CAPTION`, `ENABLE_BASE_VOCAB`, `ENABLE_EXTRA_VOCAB` | `false` | CLIP không được nạp khi tắt từ vựng nền |
| `FLORENCE_NUM_BEAMS` | `3` | Hạ xuống 1 nhanh hơn ~24% nhưng mất gần nửa số nhãn đúng (đo trên một ảnh) |
| `FLORENCE_BATCH_SIZE` | `4` | Đủ cho 4 ô Tiled OD trong một lượt |
| `florence_max_new_tokens` | `1024` | `do_sample=false`, kết quả ổn định |
| `MAX_INPUT_SIZE` | `1400` | Phải khớp `ai-service.max-input-px` của backend và kích thước chụp của app |
| `MAX_CONCURRENT_REQUESTS` | `1` | Mỗi worker chỉ xử lý một ảnh, tránh tràn VRAM |
| `RETURN_ANNOTATED_IMAGE` | `false` | App tự vẽ khung từ tọa độ |
| Kiểu số | `float16` trên GPU | |

`.env.example` (Florence-2-base, chỉ OD + self-grounding) chỉ dùng để chạy thử trên máy không có GPU.

## 8. API nội bộ của AI service

Mọi endpoint nhận diện yêu cầu header `X-Service-Token` khi `SERVICE_TOKEN` được đặt; backend gửi thêm `X-Request-Id` (= `scan_requests.id`) và, với RunPod Serverless, `Authorization: Bearer <api key>`.

| Method | Endpoint | Mô tả |
| --- | --- | --- |
| POST | `/api/v1/detect-url` | Body `{image_url}` (presigned GET URL của MinIO). AI tự tải ảnh, trả kết quả trong cùng lời gọi |
| POST | `/api/v1/detect-async` | Body `{request_id, image_url, callback_url}`. Trả `202 {request_id, status: "QUEUED"}`; xử lý xong gọi `callback_url`. Hàng đợi tối đa `MAX_QUEUE_SIZE=4`, đầy → `503 QUEUE_FULL` |
| POST | `/api/v1/detect` | Multipart field `file`; chỉ còn cho endpoint đồng bộ cũ của backend |
| GET | `/health` | `status`, `device`, `gpu_available`, `model_version`, `florence_loaded`, `clip_loaded` |
| GET | `/ping` | Health check của RunPod load balancer: 200 sẵn sàng, 204 đang nạp model, 503 nạp lỗi |

**Kết quả** (`DetectResponse`): `request_id`, `model_version`, `processing_time_ms` (không tính thời gian chờ), `image_width`, `image_height`, `labels[]`, `detections[]` với `label`, `headword`, `score`, `source`, `reliability`, `box {x1, y1, x2, y2}` theo pixel của ảnh đã xoay EXIF và thu nhỏ.

**Lỗi:** `{"error": {"code", "message"}}`, gồm `INVALID_REQUEST` (400), `INVALID_IMAGE` (400/413/415), `UNAUTHORIZED` (401), `MODEL_NOT_READY` (503), `QUEUE_FULL` (503), `MODEL_ERROR` (500/502).

**Webhook** (chế độ bất đồng bộ): AI `POST` tới `/api/webhooks/scan` của backend với `X-Webhook-Timestamp` và `X-Webhook-Signature` = HMAC-SHA256(`timestamp + "." + rawBody`). Backend từ chối khi sai chữ ký hoặc lệch quá `ai-service.webhook-tolerance-seconds` (mặc định 300 s). Khóa ký là `WEBHOOK_SECRET`, để trống thì dùng `SERVICE_TOKEN`. AI thử gửi lại tối đa 3 lần khi lỗi mạng hoặc 5xx.

## 9. Tích hợp với backend

- Backend chọn chế độ theo `ai-service.callback-url` (`AI_WEBHOOK_CALLBACK_URL`): **để trống** → đồng bộ `/api/v1/detect-url`; **có giá trị** → bất đồng bộ `/api/v1/detect-async` + webhook.
- Ảnh không đi qua backend: app tải thẳng lên MinIO bằng presigned PUT (5 phút); worker gửi cho AI presigned GET (30 phút).
- Lỗi AI được đổi thành mã scan: `INVALID_IMAGE`, `AI_QUEUE_FULL`, `AI_UNAVAILABLE` (không kết nối được, đang nạp model, lỗi gateway RunPod), `AI_TIMEOUT` (quá `read-timeout-ms`), `AI_ERROR`.
- Với endpoint scale-to-zero, `ai-service.cold-start-retries` cho phép thử lại `AI_UNAVAILABLE`/`AI_TIMEOUT` cách nhau `retry-delay-ms`.
- Backend lưu box (không kèm dữ liệu từ điển) vào `scan_requests.result_json` và từng nhãn vào `scan_detections`; khi app đọc kết quả mới tra từ điển theo `label` rồi `headword`.

## 10. Triển khai

- Image Docker từ `Dockerfile` (PyTorch 2.5.1 CUDA 12.1, Transformers 4.49.0), **đóng sẵn trọng số Florence-2 và dữ liệu NLTK**, chạy `HF_HUB_OFFLINE=1` để worker mới không phải tải mô hình.
- Chạy trên **RunPod Serverless** (endpoint load balancing, GPU dòng Ampere 16–24 GB), số worker tối thiểu 0 nên chỉ tính tiền khi có yêu cầu; `/ping` báo trạng thái cho load balancer.
- Mỗi worker nạp mô hình một lần lúc khởi động và chạy một ảnh khởi động để tránh độ trễ CUDA ở yêu cầu đầu tiên.
- Thời gian thực tế đo thử (06/11/2026, vài lần): worker đang bật khoảng 4–8 s từ lúc gửi tới lúc có kết quả; worker phải khởi động lại khoảng 9–19 s.

## 11. Giới hạn đã biết

- Precision trên ảnh thật mới 37,61%; còn nhiều từ không khớp chú thích. Một phần có thể là vật thật chưa được gán nhãn, chưa kiểm tra thủ công.
- Tập Final cá nhân chỉ 120 ảnh, phân bố lớp không đều; tập Development 20 ảnh mỗi bộ chỉ cho thấy xu hướng.
- A1 (thêm Tiled OD) có F1 Development cao nhất nhưng thời gian chỉ là ước lượng và chưa được so trên Final.
- Benchmark tái lập pipeline trên Colab; chưa đo trực tiếp endpoint RunPod một cách có hệ thống.
- Chưa có job dọn ảnh `scans/` cũ; chưa đánh giá hiệu quả học tập trên người dùng.
