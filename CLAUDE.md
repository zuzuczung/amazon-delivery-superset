# Amazon Delivery: Power BI → Superset

Ba dashboard: chính (5 tab, 28 chart, 6 bộ lọc), A (giao kéo dài), B (so sánh phương tiện).
Chi tiết: `docs/superset-migration.md`, `docs/dashboard-a.md`, `docs/dashboard-b.md`. Quy tắc chung nằm ở `../CLAUDE.md` nếu repo đặt trong thư mục `DA`.

## Lệnh

Cần Python 3.11+, Superset 6.0.0 và bảng `public.amazon_delivery` đã nạp sẵn. Repo không có script nạp bảng này.

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements-superset.txt
.venv/bin/python -m unittest discover -s migration/tests -v   # không cần database
.venv/bin/python migration/scripts/run_migration.py           # chạy hết, ghi lên Superset
```

- Script không tự đọc `.env`. Đặt biến môi trường trong shell, hoặc để script hỏi mật khẩu.
- Mặc định dùng container `postgres-local`, database `tunglocaldb`, Superset database ID `2`. Sang máy khác phải kiểm tra lại cả ba.

## Dữ liệu và KPI

- Một dòng là một đơn. Đọc qua view `amazon_bi.delivery_orders`, không sửa bảng nguồn.
- Giao kéo dài là trên 160 phút (`long_delivery_flag`).
- Median và P90 dùng `PERCENTILE_CONT`. Không cộng hoặc lấy trung bình các percentile.
- Mốc: 43.648 đơn, trung bình 124,91 phút, median 125, P90 195, kéo dài 23,1%.
- Nguồn chuẩn là `reports/amazon_delivery_dashboard.pdf` (5 trang). `amazon_delivery_report.pdf` có KPI khác, chỉ để tham khảo.
- Không có DAX gốc. Không khẳng định giống hệt Power BI ở mọi trạng thái lọc.
- Dashboard B: không thêm bộ lọc ngày, phương tiện hay danh mục lên bảng đã tổng hợp. Không cộng `pooled_n` giữa hai phương tiện.

## Sửa ở đâu

- Dashboard chính: `migration/scripts/spec.py`, bố cục ở `migrate.py`.
- Dashboard A: `risk_spec.py`. Dashboard B: `vehicle_spec.py` và `migration/sql/003_vehicle_strata.sql`.
- `docs/visual-mapping.*` do `document.py` sinh ra, không sửa tay.
- Giữ nguyên `NAMESPACE` và `MARKER` trong `common.py`.
- `migration/retired/` là bộ dashboard con đã gỡ. Không dựng lại.
