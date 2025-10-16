# n8n Workflow: Google Sheets & PostgreSQL Integration

This workflow automates the management of inventory and form submissions by connecting **Google Sheets** and a **PostgreSQL** database. It verifies product availability, updates stock levels, and sends notifications when a new form submission is received.

---

##  Workflow Overview

### Trigger
- **Google Sheets Trigger (rowAdded):**  
  Activates the workflow each time a new row is added to the connected Google Form response sheet.

---

##  Workflow Logic

1. **Read and Filter Requests**
   - Reads the new entries from Google Sheets.
   - Filters out records without an email address to avoid incomplete data.

2. **Iterate Through New Requests**
   - Processes each new submission individually.
   - Checks product availability in the PostgreSQL inventory table using a SQL query.

3. **Inventory Verification**
   - Executes a SQL query to validate if the requested items exist and are in stock.
   - If available, continues to update inventory.
   - If not available, updates the Google Sheet with a "no inventory" status.

4. **Inventory Update**
   - Reduces stock levels in the PostgreSQL database.
   - Updates Google Sheets with confirmation of successful stock update.

5. **Email Notification**
   - Combines all processed flows and sends an email summary notification.

6. **End of Cycle**
   - Marks the process as completed after updating all responses.

---

##  Databases & Integrations

### Google Sheets
Used to:
- Capture form responses.
- Track the status of each request.
- Update processed results in real-time.

### PostgreSQL
Used to:
- Store and manage inventory records.
- Execute SQL queries for validation and stock reduction.

### Email Integration
Used to:
- Send notifications once the workflow finishes processing each batch.

---

## Technologies

- **n8n** (Self-hosted workflow automation)
- **PostgreSQL**
- **Google Sheets API**
- **SQL Queries**
- **Email (SMTP or Gmail Node)**

---

##  Execution Options

- **Manual Run:** Start from n8n UI with “Execute Workflow”.
- **Automated Trigger:** Automatically triggered when a new row is added to the linked Google Sheet.

---

## Example Use Case

> Each time an employee fills a Google Form to request new items (e.g., T-shirts), this workflow:
> - Reads the submission from Google Sheets.
> - Checks the inventory in PostgreSQL.
> - Updates stock levels.
> - Notifies the requester via email.
> - Logs the result back in Google Sheets.

---

## Author
Developed by **Anselmo Pelcastre**  
Automation built with ❤️ using **n8n** and **PostgreSQL**.

