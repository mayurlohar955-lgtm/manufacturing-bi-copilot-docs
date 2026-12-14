# Data Ingestion & Upload Wizard

## Overview
Users can bulk-import production, inventory, and order data via CSV/Excel files. The system uses a 3-step wizard to ensure data integrity.

## 1. The Upload Wizard

1. **Select File:** Drag and drop a CSV/Excel file.
2. **Map Columns:** The system reads the CSV headers. The user maps their raw headers (e.g., `tx_date`) to the database schema (e.g., `Transaction Date`).
3. **Import:** The file is processed.

## 2. Plant-Scoping During Upload
*   **CRITICAL:** When a file is uploaded, the `/api/upload/ingest` route reads the `active_plant_id` cookie.
*   Every row inserted into the database is stamped with `companyId` AND `plantId`.
*   This ensures that when the user switches to the Chennai Plant, the Pune data does not leak into the dashboard.

## 3. Upload History
*   Below the wizard, users see a table of **Recent Data Imports**.
*   **View Data:** Clicking the Eye icon opens a modal showing the exact rows imported from that specific file (via `/api/upload/data`).
*   **Delete:** Clicking the Trash icon deletes the `DataUpload` record, allowing users to clean up accidental uploads.