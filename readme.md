# 🤖 AI Support Assistant

A Streamlit-powered web application that uses [CrewAI](https://github.com/joaomdmoura/crewAI) to provide intelligent support answers by scraping a website (or reading uploaded documents) and responding using AI agents.

---

## 🚀 Features

- 🌐 **Website Scraping**: Fetch content from any public website.
- 🧠 **Agent-Based Reasoning**: Uses CrewAI with two agents (Support & QA Reviewer) to generate accurate responses.
- 📄 **File Upload Support**: (Optional) Users can upload `.txt`, `.pdf`, or `.md` files for the assistant to analyze.

- 💬 **Chat Interface**: Modern chat UI using Streamlit’s `st.chat_input` and `st.chat_message`.
- 📋 **Step-by-Step Progress**: Visual feedback of agent actions with expandable progress tracker.
- 🎨 **Custom UI Styling**: Clean and professional design using custom CSS.

---

## 🛠️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/ai-support-assistant.git
cd ai-support-assistant

python -m venv .venv
source .venv/bin/activate    # On Windows: .venv\Scripts\activate

pip install -r requirements.txt

📦 Requirements
Listed in requirements.txt. Key packages include:

streamlit

crewai

beautifulsoup4

requests

If you're using PDF support (optional), also install:

pip install pymupdf


streamlit run main.py

Once started:

Enter your OpenAI API Key.

Enter a Website URL (or upload a file, if supported).

Ask your support question in the chat.

Get instant responses based on the site’s/document's content.


.
├── .venv/                # Optional virtual environment
├── main.py               # Main Streamlit application
├── requirements.txt      # Python dependencies
└── README.md             # You're here!


```
