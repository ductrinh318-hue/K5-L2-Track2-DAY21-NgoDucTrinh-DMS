# Báo cáo QC & Kiểm tra dữ liệu — Day 21 · DMS (`day21-g01`)

> Ghi chú phạm vi: Tài liệu này tổng hợp toàn bộ kết quả chạy kiểm (`normalize`, `check`, `compare --intersect`, `qc`) trên gói dữ liệu của nhóm `day21-g01`, cùng kết quả gán & sửa lỗi clip `g01-c2` của thành viên

## 1. Tổng quan dữ liệu đã gom & kiểm tra
- **Nguồn dữ liệu (`data/manifests/clips.csv`):**
  - 3 clip tổng hợp 16 s @ 30 fps (`480` frames/clip, `cfr=True`, `driver_id=drv-g01`): `g01-c1` (`synthetic_rgb`, `fatigue`), `g01-c2` (`simulated_gray`, `distraction`), `g01-c3` (`synthetic_rgb`, `occlusion`).
  - 12 ảnh landmark (`600` điểm, `12` face boxes): mỗi clip 3 ảnh tổng hợp + 1 ảnh thật từ dataset công khai LaPa (`g01-c1r`, `g01-c2r`, `g01-c3r`, giấy phép `LaPa-non-commercial-teaching`).
- **Làm sạch ZIP trước chuẩn hóa:** Đã kiểm tra toàn bộ 8 file ZIP (`6 before/after + 2 overlap`), xác nhận chỉ chứa `annotations.xml` (không kèm ảnh) và đã xóa thông tin `<username>` cá nhân / `<email>` khỏi `<owner>` của 2 ZIP `c2`.

## 2. Kết quả kiểm tra Trước / Sau (`reports/before` → `reports/after`)

| Chỉ số kiểm tra | Lượt 1 (`before`) | Lượt 2 (`after`) | Ghi chú |
|---|---:|---:|---|
| Clip / State frames hợp lệ | 3 / 1440 | 3 / 1440 | `issues=0` khi `normalize`, không thiếu export |
| Landmark images / points | 12 / 600 | 12 / 600 | Đủ 7 cụm 50 điểm cùng `group_id` mỗi ảnh |
| Events (`confirmed` / `pending`) | 4 / 1 | 4 / 1 | `g01-c1`: 3 confirmed + 1 pending; `g01-c3`: 1 confirmed |
| Tổng flag (`blocker` / `error` / `review`) | **4** (`0 / 0 / 4`) | **3** (`0 / 0 / 3`) | Giảm 1 flag sau khi sửa `g01-c2` trên CVAT |

### Chi tiết xử lý các flag (`qc/review_log.csv`)
`qc/review_log.csv` ghi nhận **15 dòng** gồm 11 flag lượt đầu trên riêng `g01-c1` đã được thành viên A (`Đức`) sửa trước khi bàn giao ZIP cho nhóm (`BAD_GROUP`, `EVENT_STATE_CONFLICT`, `UNKNOWN_NO_REASON`, `EVENT_UNKNOWN`), và 4 flag ở bản gộp toàn nhóm (`before` → `after`):
1. **`REVIEW_FLAG-9fc2b81365` (`g01-c2`, frame `118..125`, `Gia`):**
   - *Phát hiện:* Đã đặt `review_reason=occlusion` cho đoạn bị che mắt/miệng/đầu/hướng nhìn nhưng thiếu `can_review=true`.
   - *Xử lý:* Đã mở `tasks/20/jobs/24?frame=118` trên CVAT, bật `can_review=true`, lưu và xuất lại vào `exports/after/`. Flag đã biến mất hoàn toàn trong `reports/after/`.
2. **`EVENT_DURATION-af1e991e14` (`g01-c1`, frame `468..479`):**
   - *Phát hiện:* `eyes_closed` kéo dài 12 frames ở cuối clip (`partial_end=1`), ngắn hơn ngưỡng 16 frames (`> 0,5 s`).
   - *Đánh giá:* Trong `states.csv` và `events.csv`, nhãn đã đặt `eyes_closed_event=true`, `review_reason=partial_event`, `can_review=true`, được normalizer đánh dấu `status=pending` đúng guideline §4.2 (`false_positive` đối với lỗi).
3. **`VISIBILITY_MIN-158a07e797` & `VISIBILITY_MIN-dc3e47d839` (`g01-c1r_lapa_3955689260_0.jpg`):**
   - *Phát hiện:* Cụm `longmaytrai` (5 điểm `occluded`, `reason=pose`) và `longmayphai` (5 điểm `occluded`, `reason=glasses`) đều có `0 visible < min 3`.
   - *Trạng thái:* Ghi nhận `unresolved` trong `qc/review_log.csv`, chờ kiểm tra trực quan và xác nhận của chủ clip (`Đức`) / người phân xử (`Bách`).

## 3. Ghi nhận ca khó trên clip `g01-c2` & ảnh `g01-c2r`
- **Đoạn che khuất (`g01-c2`, frame `118..125`, 8 frames):** `eye_left/eye_right/eye=occluded`, `mouth=occluded`, `head=unknown`, `gaze=unknown`, đặt `review_reason=occlusion` và `can_review=true`.
- **Đoạn gần ngưỡng (`g01-c2`, frame `267..295`, 29 frames):** `gaze=phone` kéo dài 29 frames — thiếu đúng 1 frame so với ngưỡng `≥ 30 frames` (`1 s @ 30 fps`) theo guideline §4.2, nên giữ `phone_event=false` (không tính là positive).
- **Ảnh thật LaPa (`g01-c2r_lapa_9241149237_0.jpg`):** Gán đúng 1 mặt tại tâm `(262, 302)` (`face_uid=g01-c2r-drv`); 16 điểm thuộc `mattrai` và `matphai` bị kính râm che mất căn cứ được giữ nguyên ID và đặt `outside` kèm `visibility_reason=sunglasses` (34 điểm còn lại `visible`).

## 3b. Ca khó trên clip `g01-c3` (occlusion) và ảnh `g01-c3r` — Trinh (annotator C)

### Video `g01-c3` (480 frame, 30 fps)
| Đoạn (frame, inclusive) | n | Hiện tượng | Cách gán theo guideline v1.1 |
|---|---:|---|---|
| 15–29 | 15 | Nhắm mắt 0,5 s | `eye=closed` nhưng `eyes_closed_event=false`: ngưỡng là > 0,5 s, tức ≥ 16 frame; 15 frame chưa đủ |
| 70–99 | 30 | Khẩu trang | `mouth=occluded`, `yawn_event=unknown`, `review_reason=occlusion`, `can_review=true`; mắt vẫn thấy rõ nên `eyes_closed_event=false`, `phone_event=false` |
| 164–177 | 14 | Tay che mắt trái (theo ảnh) | `eye_left=occluded` → `eye=occluded`, `eyes_closed_event=unknown`, `review_reason=occlusion` |
| 217–246 | 30 | Kính râm | `eye_left=eye_right=occluded`, `eyes_closed_event=unknown`, `review_reason=occlusion` |
| 282–311 | 30 | Ngáp | `mouth=yawn` đúng 30 frame (1,000 s) → đạt ngưỡng ≥ 30 frame: `yawn_event=true` ở f282, `false` ở f312; `events.csv` ghi `confirmed` |
| 349–381 | 33 | Khẩu trang lần 2 | như đoạn 70–99 |

Không nối sự kiện qua đoạn `unknown`. Hai ca biên (15 frame nhắm mắt và 30 frame ngáp) cho thấy cách tính inclusive n = end − start + 1 quyết định kết quả.

### Landmark (3 ảnh tổng hợp + 1 ảnh LaPa)
| Ảnh | Ca khó | Gán |
|---|---|---|
| `g01-c3_f00095` | Khẩu trang | `moingoai` (12) + `moitrong` (8) `outside` + `mask`; 2 điểm `songmui` sát mép khẩu trang `occluded` + `mask` |
| `g01-c3_f00170` | Tay che mắt trái | `mattrai` (8) `outside` + `hand` |
| `g01-c3_f00217` | Kính râm | `mattrai` + `matphai` (16) `outside` + `sunglasses` |
| `g01-c3r` (LaPa, cười há miệng) | Biểu cảm mạnh, gọng kính | Gán mặt có tâm gần (343, 394), `face_uid=g01-c3r-drv`; 2 điểm `matphai` `occluded` + `glasses` |

### Lỗi lượt đầu và cách sửa (clip c3)
Lượt đầu (`check` trên 2 ZIP của c3): **14 flag** — 4 `BAD_GROUP` (error), 7 `EVENT_UNKNOWN` và 3 `UNKNOWN_NO_REASON` (review). Lượt sau: **0 flag** trên c3.

- `BAD_GROUP` × 4: box `face` và 7 cụm chưa cùng group → gộp bằng Group (G) trên cả 4 ảnh.
- `EVENT_UNKNOWN` / `UNKNOWN_NO_REASON`: ba thuộc tính event để mặc định `unknown` cả clip. Đây là lỗi hệ thống do hiểu nhầm `unknown` là "chưa xảy ra". Sửa: `false` ở đoạn quan sát được; `unknown` + `occlusion` + `can_review` chỉ ở 4 đoạn bị che. Lần sửa đầu còn sót vì các keyframe cũ (f14, 15, 30, 33, 63, 65, 70) vẫn giữ `unknown` riêng: mỗi keyframe lưu giá trị của nó, sửa frame 0 không lan qua keyframe sau.
- `EVENT_STATE_CONFLICT` f282–311 (xuất hiện ở lượt sửa giữa): ban đầu đặt `yawn_event=false` vì nghĩ 30 frame chưa đủ; ngưỡng là ≥ 30 frame nên sửa thành `true`.

### Hạn chế còn lại của c3
- Ảnh `g01-c3_f00170`: guideline 4.3 lấy "tay che mắt" làm ví dụ cho `occluded` (vẫn ước lượng vị trí). Nhóm đang gán `outside` + `hand`; cần reviewer xác nhận.
- Ảnh `g01-c3r`: 1 điểm `longmayphai` (ID 9) `occluded` nhưng `visibility_reason=none`.
- Đoạn mờ quanh f120 không gắn `review_reason=blur` vì mắt và miệng vẫn phân biệt được; đây là quyết định chủ quan của người gán.

## 4. Đo đồng thuận Overlap (`work/after` vs `work/overlap`, phần giao `g01-c1`)
Theo `qc/agreement.json` (`compare --intersect` trên `g01-c1` và 3 ảnh tổng hợp):
- **Tầng State (`n = 480` frames):** `frames_any_error = 93` (`frame_error_rate = 0.19375`).
  - `eye`: `agreement = 0.8814` (`kappa = 0.6401`, `n = 472`, 8 frames `140..147` bị loại do tham chiếu là `unknown`/`asymmetric`); bất đồng chính nằm ở ranh giới `closed` vs `half` (`closed->half: 36`, `open->half: 20`).
  - `mouth`: `agreement = 0.9396` (`kappa = 0.7646`); bất đồng `yawn->other_open` ở 29 frames (`331..359`).
  - `head`, `gaze`, `yawn_event`, `phone_event`: `agreement = 1.0`.
- **Tầng Event (`n = 3` confirmed units, loại trừ 1 `pending` ở `468..479`):** `TP = 2`, `FP = 0`, `FN = 1`, `Precision = 1.0`, `Recall = 0.6667`, `F1 = 0.8000` (`boundary_violations = 0`).
  - Hai sự kiện khớp (`[16..35]` vs `[18..33]`, `[277..296]` vs `[278..293]`) có `tIoU = 0.80` và sai lệch biên `≤ 3` frames.
  - Bất đồng 1 sự kiện (`FN`): `eyes_closed` đoạn `[230..248]` (`19f`) được annotator A gán `closed` (`confirmed`), trong khi annotator độc lập (`-r2`) gán `half` nên không đủ điều kiện sự kiện.
- **Tầng Landmark (`n = 150` điểm / 3 ảnh tổng hợp):** `missing = 0`, `status_errors = 0`, `within_tolerance = 149/150` (`point_error_rate = 0.0067`), `NME = 0.00515` (chỉ 1 điểm lệch dung sai tại `g01-c1@143`).

## 5. Quyết định QC theo từng tầng (`qc/qc_summary.json`)
Mẫu số từng tầng được tách riêng (không cộng mẫu số):

| Tầng | Mẫu số (`n`) | Lỗi xác nhận (`before` → `after`) | Tỉ lệ (`before` → `after`) |
|---|---:|---:|---:|
| `A_state_frames` | 1440 | 1 → 0 | 0.069% → 0.000% |
| `A_landmark_points` | 600 | 0 → 0 | 0.000% → 0.000% |
| `B_events` | 5 | 0 → 0 | 0.000% → 0.000% |

- **Quyết định hiện tại:** **`Hold`** (cả `before` và `after`) do `reference_ok=false` và `review_complete=false`: vẫn còn bất đồng giữa `c1` và `c1-r2` (`frame_error_rate = 0.19375`, `1 FN` event) chờ người phân xử (`Bách`) chốt nhãn chuẩn, và 2 flag `VISIBILITY_MIN` trên `c1r` đang chờ xác nhận trực quan. Nếu nhóm hoàn tất phân xử và xác nhận review xong (`reference_ok=true`, `review_complete=true`), các tầng đều `≤ 5%` để chuyển sang `Release`.

## 6. Hạn chế
- Checker `dms_lab check` chỉ kiểm tra tính hợp lệ cấu trúc và quy tắc nội tại (`accuracy: not_evaluated`); đồng thuận `compare` đo mức thống nhất giữa hai người gán, không phải độ chính xác so với gold.
- Trong `work/after/landmarks.csv`, ảnh `g01-c3r` còn 1 điểm `occluded` (`longmayphai`) mang `visibility_reason=none` (không kích hoạt blocker vì rule `OUTSIDE_REASON` chỉ kiểm điểm `outside`, nhưng cần chuẩn hóa reason đầy đủ theo guideline).
- Clip `g01-c2` là `simulated_gray`, không đại diện cho cảm biến hồng ngoại thật (NIR) hay điều kiện ánh sáng cabin thực tế.
