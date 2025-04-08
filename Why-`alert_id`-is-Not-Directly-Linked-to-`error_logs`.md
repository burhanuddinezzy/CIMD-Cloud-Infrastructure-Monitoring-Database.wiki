### 🧾 Decision: Why `alert_id` is Not Directly Linked to `error_logs`

While it’s true that some system errors may be triggered by resource threshold violations (which are captured in `alert_history`), not all errors stem from alerts — and not all alerts result in errors. To keep the schema clean and avoid unnecessary nullable foreign keys, we chose **not to directly connect `alert_id` to `error_logs`**.

Instead, we rely on **timestamp-based correlation** for flexible diagnostics:
- Errors and alerts occurring within close timeframes (e.g., within 30–60 seconds) can still be programmatically associated.
- This approach supports root cause analysis without adding rigid foreign key dependencies that may not always apply.
- It also prevents schema bloat while enabling deeper insight through cross-table timeline queries.

This method maintains **clarity, flexibility, and performance** in the schema while still allowing for rich analytical use cases.

---

### 📌 Example (SQL correlation via timestamp):

```sql
SELECT e.error_id, e.timestamp AS error_time, a.alert_id, a.timestamp AS alert_time
FROM error_logs e
JOIN alert_history a
  ON e.timestamp BETWEEN a.timestamp - INTERVAL '1 minute' AND a.timestamp + INTERVAL '1 minute';
```