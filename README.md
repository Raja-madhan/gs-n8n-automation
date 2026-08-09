# Google Sheets to Gmail Automation Workflow

An n8n automation workflow that reads data from a Google Sheet, filters rows based on specified conditions, formats the content, and automatically sends emails using Gmail.

---

## 🛠️ Tech Stack & Integration
* **n8n** (Automation Platform)
* **Google Sheets API**
* **Gmail API**
* **JavaScript** (Data transformation)

---

## 🚀 Workflow Steps

1. **When clicking 'Execute workflow'**: Manual trigger to start the process.
2. **Get row(s) in sheet**: Fetches data rows from the connected Google Sheet.
3. **If**: Filters rows to process only those that meet defined conditions (`true` branch).
4. **Edit Fields**: Selects and renames necessary fields from the sheet data.
5. **Code in JavaScript**: Transforms, formats, or aggregates the data before sending.
6. **Send a message (Gmail)**: Sends the processed email alert/notification via Gmail.

---

## 📝 How to Setup

1. **Import Workflow**: Import the provided JSON file into your n8n canvas.
2. **Configure Credentials**:
   * Connect your **Google Sheets OAuth2 / Service Account** credential.
   * Connect your **Gmail OAuth2** credential.
3. **Set Sheet Details**: Select your document and specific sheet inside the **Get row(s) in sheet** node.
4. **Run**: Click **Execute workflow** to process rows and send out the emails.