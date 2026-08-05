VirtuEase Email Automation System

An n8n workflow that automatically welcomes new leads and follows up with them — no manual work required.

What it does
A lead fills out a Google Form
The response lands in a connected Google Sheet
n8n detects the new row and:
Validates the email address
Sends a personalized welcome email via Gmail
Logs Welcome Sent = true in the sheet
Waits 1 hour
Sends a check-in follow-up email
Logs Follow Up sent = true in the sheet

Every lead gets a consistent, timely touchpoint — instantly on signup, and again an hour later — without anyone manually sending emails.

Architecture
Google Sheets Trigger (Row Added)
   → Edit Fields (clean name/email/phone)
   → IF (valid email?)
       → Gmail (send welcome email)
       → Google Sheets (mark Welcome Sent = true)
       → Wait (1 hour)
       → Gmail (send follow-up email)
       → Google Sheets (mark Follow Up sent = true)
Setup
Prerequisites
An n8n instance (cloud or self-hosted)
A Google Form with responses linked to a Google Sheet
A Google Cloud project with the Sheets API and Gmail API enabled
OAuth2 credentials configured in n8n for both Google Sheets and Gmail
Sheet structure

Your response sheet needs these columns:

Timestamp	Name	Email	Phone	Welcome Sent	Follow Up sent	Replied

The first four are populated by the Google Form. Welcome Sent and Follow Up sent are written by the workflow.

Import the workflow
Download workflow.json from this repo
In n8n: Workflows → Import from File
Reconnect the Google Sheets and Gmail credentials (these are not included in the export for security)
Update the Document and Sheet fields in each Google Sheets node to point to your own spreadsheet
Set the Wait node to your desired follow-up delay (default: 1 hour)
Activate the workflow
Notes
Row matching for updates is done by Email, not row number, for reliability
The Gmail nodes have n8n's default attribution footer disabled
This is a v1 — leads are not currently expected to reply, so there's no reply-detection or conditional skip logic on the follow-up email
Roadmap
 Swap the manual welcome template for AI-generated content (Gemini)
 Add reply-detection to skip the follow-up if a lead has already responded
 Expand lead tracking with additional status fields
