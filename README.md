# AI-Powered Data Analysis Buddy | n8n Workflow

An AI-powered Data Analysis Assistant built using **n8n, OpenAI GPT, Google Sheets, and Gmail integration**. This workflow enables users to interact with spreadsheet data through a conversational chat interface and receive meaningful, data-driven insights without manually writing queries or performing calculations.

The workflow automatically retrieves Spotify Top 50 Rappers chart data from Google Sheets, processes and aggregates the information using JavaScript, and passes the summarized dataset to an OpenAI-powered AI Agent for analysis.

### Key Features

- **Conversational AI Interface:** Allows users to ask questions about the dataset using a chat interface.
- **Google Sheets Integration:** Automatically fetches Spotify Top 50 Rappers chart data.
- **Data Aggregation:** Uses JavaScript to calculate artist chart appearances, distinct songs, average popularity, and maximum popularity.
- **AI-Powered Analysis:** Uses OpenAI GPT to interpret summarized data and generate meaningful insights.
- **Email Automation:** Integrates Gmail to send analysis reports, summaries, and insights through email.
- **Conversation Memory:** Maintains conversational context using n8n Simple Memory.
- **Automated Workflow:** Connects data extraction, processing, AI analysis, and email delivery into one automated pipeline.

### Technologies Used

- n8n (Workflow Automation)
- OpenAI GPT (AI Agent)
- Google Sheets API
- JavaScript
- Gmail API
- LangChain
- AI Agent & Memory Integration

### Workflow Architecture

1. User sends a question through the n8n chat interface.
2. Google Sheets retrieves the Spotify chart dataset.
3. JavaScript processes and aggregates artist-level statistics.
4. The AI Agent receives the user's question and processed data.
5. OpenAI generates a contextual response based on the available dataset.
6. If requested, the Gmail integration sends the analysis or report through email.

### Project Objective

The goal of this project is to simplify data analysis by combining workflow automation with generative AI, allowing users to explore spreadsheet datasets, understand trends, extract insights, and receive reports through a conversational interface.
