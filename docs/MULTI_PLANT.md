# Multi-Plant (Factory) Management

## Overview
Manufacturing BI Copilot uses a **Multi-Tenant, Multi-Location Architecture**. A Company can own multiple Plants (Factories). All operational data (Production, Inventory, Orders) is strictly isolated by `plantId`.

## 1. How to Add a Plant

1. Navigate to **Settings → Manage Plants**.
2. Enter the Plant Name (e.g., "Pune Unit 2") and a unique Code (e.g., "PUN-02").
3. Click **Add Plant**.
4. **Plan Limits:** The system checks `Company.extraPlants`. If the limit is exceeded, the creation is blocked, and an upgrade prompt appears.
5. Upon creation, the Admin is automatically added as the primary `PlantMember` of the new plant.

## 2. The Plant Switcher (Context Switching)

The Plant Switcher is located in the top navigation bar. 
*   **Security:** When a user selects a plant from the dropdown, a Server Action (`switchPlantAction`) verifies the user actually has a `PlantMember` record for that plant. 
*   **Cookie:** If verified, an HTTP-only cookie (`active_plant_id`) is set.
*   **Middleware:** Next.js middleware intercepts all requests, reads this cookie, and injects it into the request headers (`x-plant-id`).
*   **Data Isolation:** Every Server Component uses `getTenantContext()` which reads the header and ensures database queries are scoped: `where: { plantId: activePlantId }`.