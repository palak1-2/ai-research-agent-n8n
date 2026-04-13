# 🔍 Deep Research & Digest Agent

The **Deep Research & Digest Agent** is a specialized autonomous research workflow built using n8n. It is designed to continuously scan news sources, analyze content, and generate structured competitive intelligence reports.  

It specifically tracks developments around **AI Research Agents**, providing daily insights in a structured and actionable format.

---

## 🚀 Features

- 🕗 **Daily Intelligence Automation**
  - Runs automatically at 8:00 AM daily via scheduled trigger

- 🌐 **Deep Content Extraction**
  - Scrapes full article content from Google News RSS feeds
  - Uses advanced HTML selectors for accurate extraction

- 🤖 **AI-Powered Analysis**
  - Uses a Research Analysis Agent powered by OpenAI
  - Extracts:
    - Tech stacks
    - Competitor insights
    - Strategic intelligence

- 📊 **Structured Reporting**
  - Converts raw analysis into clean JSON format
  - Ensures consistent and structured outputs

- 💬 **Slack Integration**
  - Sends automated “Morning Intelligence Report” to Slack channel
  - Fully formatted and ready for team consumption

---

## 🛠️ Technical Stack

- ⚙️ Automation: n8n Workflow Engine  
- 🤖 AI Model: OpenAI GPT (via LangChain integration)
- 💬 Communication: Slack API for automated report delivery. 
- 🔗 Tools: LangChain Agent, Web Scraper, Structured Output Parser  
- 📡 APIs: Slack API, RSS Feed Reader  

---

## 📁 Project Structure

- ⏰ **Daily Morning Trigger**
  - Scheduled node running every 24 hours at 08:00 AM

- 🧠 **Research Analysis Agent**
  - Core AI logic for processing aggregated articles

- 📦 **Structured Analysis Output**
  - Defines schema:
    - Summary
    - Tech Stack
    - Competitors
    - Key Insights

- 📝 **Format Intelligence Report**
  - Formats final output into Markdown for Slack delivery

---

## ⚙️ Installation & Setup

### 📌 Prerequisites
- Active n8n instance
- OpenAI API key
- Slack workspace with API access

---

### 📥 Import Workflow
1. Copy the JSON file: `Deep Research & Digest Agent.json`
2. In n8n:
   - Go to **Workflows → Import**
   - Paste or upload the JSON file

---

### 🔐 Configure Credentials
- Connect OpenAI API key to the AI node
- Connect Slack API credentials to Slack node

---

### 📢 Set Channel
- In the Slack node, set your target channel ID for reports

---

## 🎮 How to Use

### ▶️ Manual Execution
Run the workflow manually using:
> Execute Workflow

This will immediately fetch and analyze the latest news.

---

### ⏳ Automated Mode
Once activated:
- Workflow runs daily at **8:00 AM**
- Sends intelligence report automatically to Slack

---

### ⚙️ Customization
- Modify the **Fetch News Feed node**
- Change keywords (e.g., competitors, AI agents, research topics)

---

## 📈 Output Example

- Daily summarized intelligence report
- Competitor tracking insights
- Tech stack breakdown
- Strategic recommendations

---
