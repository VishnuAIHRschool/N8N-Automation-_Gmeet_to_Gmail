# Assignment 9 - n8n Automation: Google Sheets to Gmail

This n8n workflow reads student data from Google Sheets, prepares a structured email summary, and sends it through Gmail.

## Nodes Used
1. Manual Trigger
2. Google Sheets - Get Row(s)
3. Code Node - Prepare Email
4. Gmail - Send Message

## Features
- Reads data from Google Sheets
- Creates readable email subject and body
- Sends email using Gmail
- Handles empty sheet safely
- Keeps credentials inside n8n