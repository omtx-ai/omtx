# Export the highest-scoring rows from a LULA batch

For a global ranking, use the batch owner's Om MCP connection in the environment where scoring ran. The export ranks the full published scores from one completed batch. A completed export costs **500 Wallet Credits ($5)** for up to **150 scoring jobs**. Reopening the result is free.

1. Once every scoring job has succeeded, use the batch ID from the launch response. If you have a member job ID, `jobs_status` exposes the batch ID at `result.batch.batch_id`. Confirm the requested row count (1–50,000) and the caller's approval for the charge.
2. Call `lula_batch_top_hits` with `batch_id` and `top_n`. Alternatively, supply the complete list of distinct scoring `job_ids` in place of `batch_id`. Keep the **export job ID** from the response.
3. Call `jobs_wait` with the export job ID. If the wait times out, continue with the same ID. After success, check `jobs_merged`, `rows_scored`, and `returned_rows` in the result.
4. Call `jobs_get_artifact_url` with the export job ID and `artifact_name="batch_top_hits/ranked.csv"`. Return the download link and the counts. If the link expires, request a fresh one for the same file.

For example, a customer who asks for the top 10,000 across a completed batch needs one export with `top_n=10000`. If that export already exists, use its job ID to retrieve the CSV again.

The CSV ranks score rows in descending order. Each row carries its source job ID and batch input index. Equal scores follow input order within the batch. If a customer asks for unique molecules or compounds that meet additional criteria, specify those criteria separately from the number of ranked rows requested.
