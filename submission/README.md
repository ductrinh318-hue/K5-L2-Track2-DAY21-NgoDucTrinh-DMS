# Day 21 · DMS Annotation & Quality Lab — Submission (`day21-g01`)

## Phiên bản công cụ & guideline
- **CVAT:** Community `2.74.1` (cục bộ qua Docker Compose)
- **Toolkit:** `dms_lab 1.1.0`
- **Guideline:** `dms-lab-v1.1`
- **Gói nhóm:** `day21-g01` (`driver_id=drv-g01`, `clips.csv` sha256 `68483fe04394`)

## Đóng góp thành viên

| Thành viên | Đóng góp |
|---|---|
| Đức | Gán c1, sửa cờ sai biên sự kiện. |
| Gia | Gán c2, gom ZIP và chạy kiểm. |
| Trinh | Gán c3, viết báo cáo ca khó. |
| Bách | Gán độc lập c1 và phân xử bất đồng. |

## Lệnh tái lập kết quả (`python -m dms_lab`)

```powershell
# 0. Chuẩn bị media và kiểm tra môi trường
python -m dms_lab prepare --manifest data/manifests/clips.csv --out data/prepared --seed 21
python -m dms_lab preflight --config config/lab.yaml --cvat on

# 1. Tạo task CVAT (ví dụ cho clip c2 của Gia)
python -m dms_lab create-tasks --clips c2 --apply

# 2. Export và kiểm tra Lượt 1 (before — gom 6 ZIP của Đức, Gia, Trinh)
python -m dms_lab export --out exports/before
python -m dms_lab normalize --input exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before

# 3. Export và kiểm tra Lượt 2 (after — sau khi sửa flag trên CVAT)
python -m dms_lab export --out exports/after
python -m dms_lab normalize --input exports/after --out work/after
python -m dms_lab check --input work/after --out reports/after

# 4. Chuẩn hóa bản gán độc lập (-r2) và đo đồng thuận trên phần giao
python -m dms_lab export --replica 2 --out exports/overlap
python -m dms_lab normalize --input exports/overlap --out work/overlap
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json

# 5. Xuất quyết định QC theo từng tầng và mẫu phiếu QC
python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json
python -m dms_lab qc --form-template qc/qc_form.csv
```
