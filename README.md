Deep Research & Digest Agent (n8n Workflow)
This n8n workflow is a specialized autonomous research system designed to scan for news, analyze content, and deliver structured competitive intelligence reports. It specifically monitors developments around Phexibit and AI Research Agents.

🚀 Overview
The agent operates on a daily schedule, performing the following end-to-end process:

Trigger: Activates every morning at 8:00 AM.

Discovery: Scans Google News RSS for specific keywords including "Phexibit" and "AI Research Agents".

Extraction: Fetches full article HTML and extracts the core text content.

Analysis: Uses an AI Agent powered by GPT-5 Mini to perform deep analysis across strategic dimensions.

Formatting: Transforms raw AI analysis into a professional "Morning Intelligence Report".

Delivery: Posts the finalized report directly to a designated Slack channel.

🛠 Tech Stack
Automation Platform: n8n.

AI Model: OpenAI GPT-5 Mini via LangChain integration.

Data Sources: Google News RSS.

Tools: LangChain Agent, Web Scraper Tool, and Structured Output Parser.

Communication: Slack API.

📋 Key Features
1. Advanced Research Analysis
The workflow acts as a Research Analyst to extract specific actionable data:

Concise summaries of key developments.

Tech stacks and tools mentioned in the articles.

Potential competitors in the AI agent space.

Collaboration opportunities and strategic insights.

2. Structured Intelligence
Utilizes a Structured Output Parser to ensure the AI output follows a strict JSON schema for consistency:

summary: Brief overview of all articles.

techStack: Array of identified technologies (e.g., LangChain, OpenAI).

competitors: List of identified market rivals.

keyInsights: Bulleted strategic takeaways.

3. Automated Web Scraping
Beyond the RSS feed, the workflow includes a dedicated Web Scraper tool that the Research Agent can use to dive deeper into specific URLs for more granular data extraction.

⚙️ Configuration & Setup
Prerequisites
An n8n instance (v1.0+).

OpenAI API Key configured in n8n credentials.

Slack Bot Token with chat:write permissions.

Installation
Copy the JSON content of the workflow.

In your n8n instance, click Workflows > Import from File or paste the JSON into the canvas.

Update Credentials:

Link your OpenAI API credentials to the OpenAI GPT-5 Mini node.

Link your Slack API credentials to the Send to Slack node.

Channel ID: In the Send to Slack node, ensure the Channel parameter is set to your desired destination channel ID.
