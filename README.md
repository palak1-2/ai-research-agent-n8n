Deep Research & Digest Agent
This n8n workflow is a specialized autonomous research system designed to scan for news, analyze content, and deliver structured competitive intelligence reports. It specifically monitors developments around Phexibit and AI Research Agents.

🚀 Features
Daily Intelligence: Automates news discovery with a 8:00 AM morning trigger.

Deep Content Extraction: Scrapes full article text from Google News RSS feeds using advanced HTML selectors.

AI-Powered Analysis: Leverages a Research Analysis Agent to extract tech stacks, competitor data, and strategic insights.

Structured Reporting: Utilizes an output parser to ensure data is organized into clean, actionable JSON schemas.

Slack Integration: Automatically formats and delivers a "Morning Intelligence Report" to a designated Slack channel.

🛠️ Technical Stack
Automation: n8n Workflow Engine.

AI Model: OpenAI GPT-5 Mini (via LangChain).

Tools: LangChain Agent, Web Scraper, and Structured Output Parser.

API Integration: Slack API and RSS Feed Reader.

📁 Project Structure
Daily Morning Trigger: Schedule node set to run every 24 hours at 08:00.

Research Analysis Agent: The core logic node that prompts the AI to analyze aggregated articles.

Structured Analysis Output: Defines the schema for summary, techStack, competitors, and key insights.

Format Intelligence Report: A Set node that builds the final Markdown string for Slack.

⚙️ Installation & Setup
Prerequisites: Ensure you have an active n8n instance and an OpenAI API key.

Import Workflow: * Copy the JSON content from Deep Research & Digest Agent.json.

In n8n, click Workflows > Import from File or paste directly onto the canvas.

Configure Credentials: * Add your OpenAI API credentials to the GPT-5 Mini node.

Add your Slack API credentials to the Slack node.

Set Channel: Update the Channel ID in the Slack node to point to your desired reporting channel.

🎮 How to Use
Manual Run: Click "Execute Workflow" to pull current news for Phexibit and AI Agents immediately.

Automated Digest: Once set to "Active," the workflow will autonomously send a report to Slack every morning.

Customization: Modify the "Fetch News Feed" URL to change the keywords or search topics for your research.
