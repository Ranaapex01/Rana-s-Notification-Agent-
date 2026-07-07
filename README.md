# Rana's Notification Agent

## Description

**Rana's Notification Agent** is an AI-powered workflow built with n8n that automates email notifications and reminders based on data stored in an Excel spreadsheet. The agent continuously checks task records and sends personalized email alerts to users according to their task status.

### Features

* 📧 Automatically sends reminder emails to people who have not completed their assigned work.
* ⚠️ Sends warning notifications when tasks remain incomplete.
* ⏰ Sends final-day reminder emails before the task deadline.
* 📊 Reads all task details, deadlines, and recipient email addresses from an Excel sheet.
* 🤖 Fully automated workflow with no manual intervention after setup.
* 🔄 Helps improve task completion rates and ensures timely communication.

### How It Works

1. Reads task information from an Excel spreadsheet.
2. Identifies pending or incomplete tasks.
3. Checks the deadline for each task.
4. Sends the appropriate email notification:

   * Reminder email for pending tasks.
   * Warning email for overdue or long-pending tasks.
   * Final-day alert on the deadline day.
5. Repeats the process automatically based on the configured schedule.

### Tech Stack

* n8n
* Excel Spreadsheet
* Email Service (SMTP/Gmail)
* AI-powered workflow automation

### Use Cases

* Employee task management
* Student assignment reminders
* Project deadline notifications
* Team productivity tracking
* Automated workflow reminders

This workflow reduces manual follow-ups by automatically notifying users about pending tasks, helping teams stay organized and meet deadlines efficiently.
