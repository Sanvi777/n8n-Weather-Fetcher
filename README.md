# n8n-Weather-Fetcher
An automated weather notification system built using n8n workflow automation. This workflow fetches real-time weather data from an API, checks the temperature, and sends an email notification depending on whether the weather is cold or warm.
📌 Project Overview

This project demonstrates how workflow automation can be used to retrieve data from an external API and trigger actions automatically.

The workflow:

Runs on a scheduled trigger

Fetches weather data from an API

Checks the temperature using a condition

Sends an email notification via Gmail

This automation removes the need to manually check weather updates.

⚙️ Technologies Used

n8n – Workflow automation platform

Gmail – Email notifications

Open‑Meteo Weather API – Weather data source

🔄 Workflow Structure

The workflow consists of the following nodes:

1️⃣ Schedule Trigger

Runs the workflow automatically at a specific time.

2️⃣ HTTP Request

Calls the weather API:

https://api.open-meteo.com

3️⃣ IF Node

Checks temperature conditions.

Determines whether the weather is Cold or Warm.

4️⃣ Cold / Warm Nodes

Formats the message depending on the weather condition.

5️⃣ Send Message (Gmail Node)

Sends an email notification with the weather result.

📊 Workflow Diagram

Flow of the automation:
Schedule Trigger
       │
       ▼
HTTP Request (Weather API)
       │
       ▼
      IF
   ┌───────┐
   ▼       ▼
 Cold    Warm
   │       │
   └───▼───┘
 Send Email (Gmail)

 🚀 How to Run the Project

Install n8n locally

Start n8n

Import the workflow JSON file

Configure your Gmail credentials

Activate the workflow

The workflow will now automatically send weather updates.

📧 Example Output

Example email message:

Subject: Weather Update

The current temperature is 18°C.
The weather is Cold today.

🎯 Features

✔ Automated weather monitoring
✔ API integration
✔ Conditional logic automation
✔ Email notifications
✔ Easy to customize

📚 Learning Outcomes

From this project I learned:

Workflow automation using n8n

API integration with HTTP requests

Using conditional logic in workflows

Sending automated email notifications

👩‍💻 Author

Sanvi Sharma
