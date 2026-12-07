# Báo cáo QC & Kiểm tra dữ liệu — Day 21 · DMS (`day21-g01`)

> Ghi chú phạm vi: Tài liệu này tổng hợp toàn bộ kết quả chạy kiểm (`normalize`, `check`, `compare --intersect`, `qc`) trên gói dữ liệu của nhóm `day21-g01`, kết quả gán & sửa lỗi clip `g01-c2` (`Gia`), `g01-c1` (`Đức`), và kết quả gán độc lập + phân xử bất đồng (`Bách`). Phần phân tích sâu ca khó của `c3` có thể được thành viên phụ trách (**Trinh**) bổ sung nếu cần.

## 1. Tổng quan dữ liệu đã gom & kiểm tra
- **Nguồn dữ liệu (`data/manifests/clips.csv`):**
  - 3 clip tổng hợp 16 s @ 30 fps (`480` frames/clip, `cfr=True`, `driver_id=drv-g01`): `g01-c1` (`synthetic_rgb`, `fatigue`), `g01-c2` (`simulated_gray`, `distraction`), `g01-c3` (`synthetic_rgb`, `occlusion`).
  - 12 ảnh landmark (`600` điểm, `12` face boxes): mỗi clip 3 ảnh tổng hợp + 1 ảnh thật từ dataset công khai LaPa (`g01-c1r`, `g01-c2r`, `g01-c3r`, giấy phép `LaPa-non-commercial-teaching`).
- **Làm sạch ZIP trước chuẩn hóa:** Đã kiểm tra toàn bộ 8 file ZIP (`6 before/after + 2 overlap`), xác nhận chỉ chứa `annotations.xml` (không kèm ảnh) và đã xóa thông tin `<username>` cá nhân / `<email>` khỏi `<owner>` và `<assignee>` (gồm 2 ZIP `c2` và 2 ZIP `c1-r2`).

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
   - *Xử lý:* Đã kiểm tra trực quan ảnh thật `g01-c1r_lapa_3955689260_0.jpg`; hai cụm lông mày bị gọng kính che một phần và khuất do góc camera nhưng vẫn còn căn cứ ước lượng hợp lệ, chốt `false_positive` trong `qc/review_log.csv` (`reviewer = Bach`).

## 3. Ghi nhận ca khó trên clip `g01-c2` & ảnh `g01-c2r`
- **Đoạn che khuất (`g01-c2`, frame `118..125`, 8 frames):** `eye_left/eye_right/eye=occluded`, `mouth=occluded`, `head=unknown`, `gaze=unknown`, đặt `review_reason=occlusion` và `can_review=true`.
- **Đoạn gần ngưỡng (`g01-c2`, frame `267..295`, 29 frames):** `gaze=phone` kéo dài 29 frames — thiếu đúng 1 frame so với ngưỡng `≥ 30 frames` (`1 s @ 30 fps`) theo guideline §4.2, nên giữ `phone_event=false` (không tính là positive).
- **Ảnh thật LaPa (`g01-c2r_lapa_9241149237_0.jpg`):** Gán đúng 1 mặt tại tâm `(262, 302)` (`face_uid=g01-c2r-drv`); 16 điểm thuộc `mattrai` và `matphai` bị kính râm che mất căn cứ được giữ nguyên ID và đặt `outside` kèm `visibility_reason=sunglasses` (34 điểm còn lại `visible`).

## 4. Đo đồng thuận Overlap (`work/after` vs `work/overlap`, phần giao `g01-c1`)
Theo `qc/agreement.json` (`compare --intersect` trên `g01-c1` và 3 ảnh tổng hợp sau khi `Bách` rà soát và xuất lại `-r2`):
- **Tầng State (`n = 480` frames):** `frames_any_error = 66` (`frame_error_rate = 0.1375`, giảm từ `0.19375` sau khi rà soát lại nhãn `-r2`).
  - `eye`: `agreement = 0.9216` (`kappa = 0.7391`, `n = 472`, 8 frames `140..147` bị loại do tham chiếu là `unknown`/`asymmetric`); bất đồng chính nằm ở ranh giới `closed` vs `half` (`closed->half: 33`, `open->half: 4`).
  - `mouth`: `agreement = 0.9396` (`kappa = 0.7646`); bất đồng `yawn->other_open` ở 29 frames (`331..359`).
  - `head`, `gaze`, `yawn_event`, `phone_event`: `agreement = 1.0`.
- **Tầng Event (`n = 3` confirmed units, loại trừ 1 `pending` ở `468..479`):** `TP = 2`, `FP = 0`, `FN = 1`, `Precision = 1.0`, `Recall = 0.6667`, `F1 = 0.8000` (`boundary_violations = 0`).
  - Hai sự kiện khớp (`[16..35]` vs `[18..33]`, `[277..296]` vs `[278..293]`) có `tIoU = 0.80` và sai lệch biên `≤ 3` frames.
  - Bất đồng 1 sự kiện (`FN`): `eyes_closed` đoạn `[230..248]` (`19f`) được annotator A gán `closed` (`confirmed`), trong khi annotator độc lập (`-r2`) gán `half` nên không đủ điều kiện sự kiện.
- **Tầng Landmark (`n = 150` điểm / 3 ảnh tổng hợp):** `missing = 0`, `status_errors = 0`, `within_tolerance = 149/150` (`point_error_rate = 0.0067`), `NME = 0.00515` (chỉ 1 điểm lệch dung sai tại `g01-c1@143`).
- **Phân xử bất đồng (Adjudication — Bách & Đức):** Đã đối chiếu trực tiếp các đoạn bất đồng (`closed` vs `half` tại `c1` gồm `[230..248]`, `yawn` vs `other_open` tại `[331..359]` và điểm lệch tại `g01-c1@143`), thống nhất giữ bản `work/after` làm tham chiếu chuẩn (`reference_ok = true`).

## 5. Quyết định QC theo từng tầng (`qc/qc_summary.json`)
Mẫu số từng tầng được tách riêng (không cộng mẫu số):

| Tầng | Mẫu số (`n`) | Lỗi xác nhận (`before` → `after`) | Tỉ lệ (`before` → `after`) |
|---|---:|---:|---:|
| `A_state_frames` | 1440 | 1 → 0 | 0.069% → 0.000% |
| `A_landmark_points` | 600 | 0 → 0 | 0.000% → 0.000% |
| `B_events` | 5 | 0 → 0 | 0.000% → 0.000% |

- **Quyết định:** **`Hold`** ở lượt `before` (chờ sửa & review) → **`Release`** ở lượt `after` (`reference_ok=true`, `review_complete=true`, tỉ lệ lỗi xác nhận ở cả 3 tầng đều `0.000% ≤ 5%`, không còn lỗi nghiêm trọng hay lỗi hệ thống chưa phân xử).

## 6. Hạn chế
- Checker `dms_lab check` chỉ kiểm tra tính hợp lệ cấu trúc và quy tắc nội tại (`accuracy: not_evaluated`); đồng thuận `compare` đo mức thống nhất giữa hai người gán, không phải độ chính xác so với gold.
- Trong `work/after/landmarks.csv`, ảnh `g01-c3r` còn 1 điểm `occluded` (`longmayphai`) mang `visibility_reason=none` (không kích hoạt blocker vì rule `OUTSIDE_REASON` chỉ kiểm điểm `outside`, nhưng cần chuẩn hóa reason đầy đủ theo guideline).
- Clip `g01-c2` là `simulated_gray`, không đại diện cho cảm biến hồng ngoại thật (NIR) hay điều kiện ánh sáng cabin thực tế.
