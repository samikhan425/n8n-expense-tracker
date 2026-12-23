# n8n Telegram Expense Tracker

An automated workflow that logs daily expenses from Telegram directly into Google Sheets using Google Gemini AI.

## Tools Used
- n8n
- Telegram Bot API
- Google Gemini API
- Google Sheets

## How to Use / Setup
1. Download the `My workflow.json` file from this repository.
2. Open your n8n account (Cloud or self-hosted) and create a new workflow.
3. Click the three dots (`...`) menu at the top and select **Import from File**, then upload `My workflow.json`.
4. Connect your own credentials in each node:
   - **Telegram Trigger**: Add your Telegram Bot Token (from @BotFather).
   - **Google Gemini**: Add your Google Gemini API key.
   - **Google Sheets**: Connect your Google account and select your sheet with columns: `Date`, `Item`, `Category`, `Amount`.
5. Click **Publish** (or set the workflow to **Active**) and send any expense message (e.g., `Biryani 250`) to your Telegram bot!
