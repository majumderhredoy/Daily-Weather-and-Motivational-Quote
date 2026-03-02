# 🌤️ Daily Weather & Inspirational Quote Email Automation (n8n)

An automated **n8n workflow** that delivers a daily email containing
real-time weather information and a motivational quote.\
Designed to demonstrate API integration, data transformation, and
scheduled automation using n8n.

------------------------------------------------------------------------

## 📌 Overview

This workflow runs at a predefined time each day and performs the
following actions:

-   Retrieves current **temperature** and **wind speed** from a weather
    API\
-   Fetches a random **inspirational quote** with author details\
-   Formats the data into a clean email template\
-   Sends the final report via **Gmail**

The project showcases practical automation using multiple API
integrations within n8n.

------------------------------------------------------------------------

## ⚙️ Workflow Architecture

**Trigger** - Schedule Trigger (Daily at fixed time)

**Data Collection** - HTTP Request Node -- Weather API\
- HTTP Request Node -- Quote API

**Data Processing** - Edit Fields Node -- Format and structure response
data

**Output** - Gmail Node -- Send structured email notification

------------------------------------------------------------------------

## 🛠️ Technologies Used

-   n8n (Workflow Automation)
-   REST APIs (Weather & Quotes)
-   Gmail Integration
-   Cron-based Scheduling

------------------------------------------------------------------------

## 🚀 Setup Instructions

1.  Clone this repository or download the workflow JSON file.
2.  Import the workflow into your n8n instance.
3.  Configure the following credentials:
    -   Weather API credentials
    -   Quote API endpoint (if required)
    -   Gmail OAuth credentials
4.  Adjust the schedule time if needed.
5.  Activate the workflow.

------------------------------------------------------------------------

## 📧 Sample Email Output

**Subject:** Daily Weather & Inspiration 🌤️

Temperature: 28°C\
Wind Speed: 12 km/h

"Stay hungry, stay foolish."\
--- Steve Jobs

------------------------------------------------------------------------

## 🔐 Security Note

Credentials are not included in the exported workflow file for security
reasons.\
All API keys and Gmail authentication must be configured directly within
your n8n environment.

------------------------------------------------------------------------

## 🎯 Use Case

This workflow is ideal for: - Personal productivity automation -
Learning API integration in n8n - Demonstrating workflow orchestration -
Showcasing automation projects in a portfolio

------------------------------------------------------------------------

## 📄 License

This project is open-source and available under the MIT License.
