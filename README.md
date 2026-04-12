# Lead Segregation Automation 🚀

A robust n8n workflow designed to automate lead generation, prioritization, and notification. This system streamlines the sales funnel by automatically scoring leads from Google Sheets and alerting the sales team via Slack.

## 📋 Table of Contents
- [Overview](#-overview)
- [Workflow Architecture](#-workflow-architecture)
- [System Flow](#-system-flow)
- [Lead Scoring Logic](#-lead-scoring-logic)
- [Setup Instructions](#-setup-instructions)

## 🌟 Overview
This project automates the intake and prioritization of business leads. It captures data from a Google Sheets-linked form, processes it using a custom Python scoring algorithm, and routes notifications based on lead quality.

## 🏗 Workflow Architecture
The system is built entirely on **n8n** and utilizes the following components:
- **Google Sheets Trigger**: Polls for new form submissions.
- **Python Code Node**: Executes the "Lead Prioritizer" logic.
- **Conditional Routing**: Segregates leads into Hot, Warm, and Cold categories.
- **Slack Nodes**: Sends immediate notifications for high-priority leads and logs all leads in a general channel.

### 🖥️ Project Interfaces
### Figure 1: n8n Workflow
![Workflow snapshot](assets/Workflow%20snapshot.PNG)

### Figure 2: Lead Capture Form
![Google Form snapshot](assets/Google%20Form%20snapshot.png)

## 🔄 System Flow
1. **Intake**: Client fills out a Google Form/Survey.
2. **Sync**: Form updates a Google Sheet automatically.
3. **Trigger**: n8n workflow detects the new row in Google Sheets.
4. **Analysis**: The **Lead Prioritizer** (Python code node) flags the lead as **Hot**, **Warm**, or **Cold** based on:
   - Estimated Monthly Order Volume
   - Organizational Level (Job Title)
   - Specific Business Needs
5. **Action**: 
   - **Hot Leads**: Immediate notification sent to a dedicated Slack channel (`#hot_leads`).
   - **All Leads**: Recorded in a general Slack channel (`#all-leads`) for tracking.

### 🎬 Demo Video

[![Watch Demo](assets/Workflow%20snapshot.PNG)](https://github.com/shre-yes/Lead-Segregation-Workflow/releases/download/v.1.0/lead-segrigation.mp4)

## 🧠 Lead Scoring Logic
The **Lead Prioritizer** node uses a point-based system:
- **Order Volume**: Up to 4 points for high-volume accounts (10K+).
- **Authority**: 2 points for Owners, Executives, or Directors.
- **Needs Complexity**: 1 point for multiple business needs.

**Priority Thresholds:**
- 🔥 **HOT**: Score ≥ 6
- 🟡 **WARM**: Score ≥ 4
- ❄️ **COLD**: Score < 4

## 🚀 Setup Instructions

### Prerequisites
- An active **n8n** instance.
- A **Google Cloud** project with Google Sheets API enabled.
- A **Slack** App with incoming webhooks or bot tokens.

### Installation
1. Download the `Lead Segregation System.json` file.
2. Import the JSON into your n8n workspace.
3. **Credential Setup**:
   - Link your Google Sheets OAuth2 credentials.
   - Link your Slack API credentials.
4. **Configuration**:
   - Open the **Google Sheets Trigger** and select your specific spreadsheet and worksheet.
   - Update the **Slack Nodes** with your desired channel IDs.
5. Activate the workflow!
