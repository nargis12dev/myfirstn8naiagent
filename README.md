# 🤖 AI News & Weather Agent (n8n + Gemini)

This project is an intelligent automation workflow built using **n8n**, powered by the **Google Gemini 1.5 Flash** model. It serves as a personal assistant that can fetch real-time weather and the latest global news through external APIs and RSS feeds.

## 🚀 Key Features

* **Dynamic Weather Tool:** Integrated with **OpenWeatherMap API**. Unlike static workflows, this agent can extract city names from user queries (e.g., "Lahore ka weather kya hai?") and fetch live data dynamically.
* **Live News Feed:** Uses **BBC World RSS Feed** to provide users with the top 3 global headlines on demand.
* **LLM Reasoning:** Utilizes **Gemini 1.5 Flash** to decide whether to use a tool or answer from its internal knowledge.
* **Conversation Memory:** Equipped with a Window Buffer Memory node, allowing the agent to remember the user's name and previous context.

## 🛠️ Technical Stack

* **Platform:** n8n (Workflow Automation)
* **AI Model:** Google Gemini 1.5 Flash
* **Languages/Formats:** JSON (Workflow Export), JavaScript (Expressions)
* **APIs:** OpenWeatherMap API, RSS Feed Parser

## 📂 Installation & Setup

1.  **Clone the Repo:**
    ```bash
    git clone [https://github.com/nargis12dev/myfirstn8naiagent.git](https://github.com/nargis12dev/myfirstn8naiagent.git)
    ```
2.  **Import to n8n:**
    * Open your n8n instance.
    * Click on **Import from File** and select `My workflow 2.json`.
3.  **Configure Credentials:**
    * Add your **Google Gemini API Key** in the Chat Model node.
    * Add your **OpenWeatherMap API Key** in the Weather HTTP Request node.
4.  **Activate:** Click the 'Execute Workflow' button and start chatting!

## 🎓 About Me
I am a **BSc Software Engineering Technology** student at **Sir Syed University of Engineering & Technology (SSUET)**. This project demonstrates my skills in:
* API Integration & Management
* Generative AI & LLM Orchestration
* Low-code Workflow Automation

---
Developed with ❤️ by Nargis Aziz.
