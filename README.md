# gh-lakehouse

> 🚧 Đang xây dựng (tuần 3–8 của lộ trình). README này sẽ được viết lại hoàn chỉnh theo chuẩn portfolio ở tuần 8.

Lakehouse batch phân tích hoạt động open-source từ **GitHub Archive** (toàn bộ event public của GitHub, cập nhật theo giờ).

## Kiến trúc dự kiến
```
GH Archive (hourly) ─► Airflow ─► GCS bronze (Parquet)
                                 ─► Spark ─► GCS silver (Iceberg, catalog: BigLake metastore)
                                 ─► dbt-bigquery ─► gold marts (BigQuery) ─► Looker Studio
Terraform (GCP) · GitHub Actions CI · dbt tests + data quality
Đối soát với public dataset githubarchive.day.* trên BigQuery
```

## Cấu trúc
| Thư mục | Tuần | Nội dung |
|---|---|---|
| `ingest/` | 3 | Package Python `gh_ingest` (uv, pytest, ruff) |
| `spark_jobs/` | 4, 6 | Bronze → silver (Iceberg) |
| `infra/` | 5 | Terraform: GCS, service account/IAM, BigQuery dataset, BigLake metastore |
| `dbt/` | 7 | staging → intermediate → marts, tests, snapshots |
| `dags/` | 8 | Airflow DAG theo giờ, backfill |
| `.github/workflows/` | 8 | CI: ruff, pytest, sqlfluff, dbt build, terraform validate |
| `dashboards/` | 8 | Looker Studio (link + ảnh chụp) |
| `docs/` | 8 | Sơ đồ kiến trúc, quyết định thiết kế (ADR), chi phí |

## Câu hỏi business cần trả lời
- Ngôn ngữ/repo nào đang tăng trưởng nhanh nhất theo tuần?
- Hoạt động của contributor phân bố theo giờ/ngày trong tuần ra sao?
- Tỉ lệ event do bot sinh ra là bao nhiêu và đang thay đổi thế nào?
- _(bổ sung thêm câu hỏi của bạn)_

## Checklist
- [ ] W3: ingest có test, Parquet partition theo ngày
- [ ] W5: Terraform apply/destroy sạch, có Budget alert + BigQuery custom quota
- [ ] W6: silver Iceberg trên GCS, BigQuery query được, MERGE idempotent, compaction
- [ ] W7: dbt marts, ≥ 15 test, incremental, snapshot
- [ ] W8: DAG + backfill 1 tháng, CI xanh, dashboard, README hoàn chỉnh
