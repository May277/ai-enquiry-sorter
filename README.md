# AI Enquiry Sorter (n8n)

A form collects an enquiry, AI labels it as Sales, Support or Other and drafts a reply for review, the result is saved to Google Sheets and the sender gets a fixed confirmation email. The AI draft is never sent automatically.

**Flow:** Enquiry Form -> AI Sort -> Read AI Answer -> Save to Sheet -> Send Reply

## Setup
1. Create a Google Sheet. In `Sheet1`, put these headers in row 1: `Name`, `Email`, `Message`, `Received`, `Category`, `Draft`.
2. Create a Gemini API key in [Google AI Studio](https://aistudio.google.com). Check the current free limits there.
3. Open n8n (cloud, or locally with `npx n8n`, which needs Node.js).
4. Create a new workflow, open the menu, choose **Import from file** and pick `ai-enquiry-sorter.json`.
5. In **AI Sort**, create a **Header Auth** credential with name `x-goog-api-key` and your key as the value.
6. In **Save to Sheet**, connect your Google account and paste your Sheet URL.
7. In **Send Reply**, connect your Gmail account.
8. Test with a sales question and a support question, using your own email. Check the row and the email, then activate the workflow.

If the AI call fails, the enquiry is still saved as `Unsorted`.

## Before pushing changes
If you export the workflow again, remove your Sheet URL from the file first. Never commit API keys, passwords or `.env` files.

## Privacy and limits
Enquiry messages are sent to Google's Gemini API, so use made-up data for testing. This demo has no spam protection. Do not share the live form publicly.
