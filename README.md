# my-learning-path-generator-n8n

### 1.n8n workflow canvas
<img width="1912" height="866" alt="LearningPathGeneratorWorkflow" src="https://github.com/user-attachments/assets/2a75ed69-9d04-42a3-9bbf-0b13869dcb3b" />

### 2. Generated Google Doc
<img width="1916" height="930" alt="DocumentContext" src="https://github.com/user-attachments/assets/f92fa395-153a-4751-89f8-6c5bcd085c8e" />

### 3. Generated Google Calender
<img width="1919" height="862" alt="CalenderContext" src="https://github.com/user-attachments/assets/3dac1830-1304-42a0-84f0-f300dcf063bb" />



An AI Agent built in n8n using Google Gemini, SerpAPI, Google Docs, and Google Calender to generate day-wise study plans.
#My Learning Path Generator (n8n AI Workflow)

An AI-powered workflow built in n8n that generates personalized learning roadmaps based on user goals, searches for up-to-date resources, documents the plan, and schedules study sessions automatically.

Key Features

• AI Roadmap Generation: Uses Google Gemini to create structured, step-by-step learning paths tailored to a user's topic and timeline.
• Live Resource Search: Integrates SerpApi (Google Search) to pull real-time articles, tutorials, and documentation.
• Automated Documentation: Saves the generated study guide directly into Google Docs.
• Smart Scheduling: Creates study reminders and events automatically in Google Calendar.

Tech Stack & Nodes

• Workflow Automation: n8n
• LLM: Google Gemini Chat Model
• Search Tool: SerpApi (HTTP Request Tool)
• Productivity Integrations: Google Docs, Google Calendar

How to Use This Workflow

1. Download the My-Learning-Path-Generator.json file from this repository.
2. Open your n8n workspace and create a new workflow.
3. Click the Menu (...) in the top-right corner and select Import from File.
4. Upload My-Learning-Path-Generator.json.
5. Update the nodes with your own credentials:
	• Add your Google Gemini API key.
	• Add your SerpApi key in the HTTP Request node.
	• Connect your Google Docs and Google Calendar OAuth credentials.
6. Toggle the workflow to Active and test it via the Chat Trigger!

Acknowledgments

Built using the foundational workflow template provided by NxtWave CCBP 4.0 Academy.
