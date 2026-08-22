# 🤖 AutoGen Multi-Agent & Gemini Streamlit

<p align="center">
  <b>AI Multi-Agent Systems and Multimodal Image Analysis using Microsoft AutoGen, Google Gemini & Streamlit</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python">
  <img src="https://img.shields.io/badge/AutoGen-0.4+-purple?style=for-the-badge">
  <img src="https://img.shields.io/badge/Google-Gemini-orange?style=for-the-badge&logo=google">
  <img src="https://img.shields.io/badge/Streamlit-red?style=for-the-badge&logo=streamlit">
</p>

---

## 📌 About the Project

**AutoGen Multi-Agent & Gemini Streamlit** is a collection of AI applications built using **Microsoft AutoGen**, **Google Gemini**, and **Streamlit**.

The project demonstrates how modern Generative AI applications can use:

* 🤖 Multi-Agent collaboration
* 🧠 Gemini-powered AI reasoning
* 🖼️ Multimodal image analysis
* ⚡ Asynchronous AI workflows
* 💬 Agent-to-agent communication
* 🎨 Interactive Streamlit interfaces

---

# 🚀 Projects Included

## 1. 🤖 Multi-Agent Morning Coordinator

**File:** `ag_father.py`

This application demonstrates a multi-agent system for coordinating a father's morning schedule.

Three specialized AI agents work together:

### 🏫 School Agent 1

Responsible for taking **Kid 1 to School A** and ensuring arrival before **8:00 AM**.

### 🏫 School Agent 2

Responsible for taking **Kid 2 to School B** and ensuring arrival before **8:15 AM**.

### 💼 Office Agent

Responsible for coordinating the overall schedule and ensuring that the school and office deadlines are realistically satisfied.

The agents communicate through AutoGen's `RoundRobinGroupChat` mechanism and the workflow terminates when the required completion message is detected.

### Workflow

```text
                    Morning Task
                         │
                         ▼
              ┌────────────────────┐
              │    AutoGen Team    │
              └─────────┬──────────┘
                        │
          ┌─────────────┼─────────────┐
          ▼             ▼             ▼
     School Agent 1 School Agent 2 Office Agent
          │             │             │
          ▼             ▼             ▼
      School A       School B       Office
          │             │             │
          └─────────────┼─────────────┘
                        ▼
                Coordinated Plan
                        │
                        ▼
                 Task Completed
```

---

# 🖼️ 2. Gemini Vision Analyzer

**File:** `ag_multiagent.py`

This application demonstrates **multimodal AI image analysis** using AutoGen and Google Gemini.

Users can:

* 📤 Upload an image
* 🌐 Fetch a random sample image
* ✍️ Enter a custom prompt
* 🤖 Ask Gemini questions about the image
* 📋 Receive an AI-generated analysis

The application converts the selected PIL image into an AutoGen image and sends it together with the user's prompt to Gemini using an AutoGen `UserMessage`.

### Vision Workflow

```text
        User
         │
         ▼
   Select Image
         │
    ┌────┴────┐
    ▼         ▼
 Upload     Sample
 Image      Image
    │         │
    └────┬────┘
         ▼
     PIL Image
         │
         ▼
     AutoGen Image
         │
         ▼
      Gemini
         │
         ▼
   AI Image Analysis
```

---

# 🛠️ Technologies Used

| Technology           | Purpose                         |
| -------------------- | ------------------------------- |
| 🐍 Python            | Core programming language       |
| 🤖 Microsoft AutoGen | AI agent framework              |
| 💎 Google Gemini     | Generative AI model             |
| 🎨 Streamlit         | Interactive web interface       |
| 🖼️ Pillow           | Image processing                |
| 🌐 Requests          | Fetching sample images          |
| 🔐 python-dotenv     | Environment variable management |
| ⚡ AsyncIO            | Asynchronous AI execution       |

---

# 📂 Project Structure

```text
autogen-multiagent-gemini-streamlit/
│
├── README.md
│
├── ag_father.py
│   └── Multi-Agent Morning Coordinator
│
├── ag_multiagent.py
│   └── Gemini Vision Analyzer
│
├── ag_multimsg.py
│   └── Additional AutoGen application
│
└── .env
    └── Gemini API configuration
```

> ⚠️ Do not upload `.env` to GitHub.

---

# 🔑 API Key Setup

Create a `.env` file in the project directory:

```env
GEMINI_API_KEY=your_gemini_api_key
```

The applications load the API key using `python-dotenv`.

## You can also provide the Gemini API key through the Streamlit sidebar where supported.

# 📦 Installation

### 1. Clone the repository

```bash
git clone https://github.com/swati2064/autogen-multiagent-gemini-streamlit.git
```

### 2. Open the project

```bash
cd autogen-multiagent-gemini-streamlit
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the environment

### Windows

```bash
venv\Scripts\activate
```

### macOS / Linux

```bash
source venv/bin/activate
```

### 5. Install dependencies

```bash
pip install streamlit python-dotenv requests pillow autogen-agentchat autogen-core autogen-ext[openai]
```

---

# ▶️ Run the Applications

## 🤖 Run Multi-Agent Morning Coordinator

```bash
streamlit run ag_father.py
```

The Streamlit application will open in your browser.

Click:

**Start Planning**

The AutoGen agents will collaborate to create the coordinated morning schedule.

---

## 🖼️ Run Gemini Vision Analyzer

```bash
streamlit run ag_multiagent.py
```

Then:

1. Choose **Upload Image** or **Use Sample Random Image**
2. Select an image
3. Enter your prompt
4. Click **Analyze Image**
5. View Gemini's analysis

---

# ✨ Key Features

### Multi-Agent System

* 👥 Multiple specialized AI agents
* 🤝 Agent collaboration
* ⏰ Deadline-based planning
* 🔄 Round-robin communication
* 🛑 Automatic termination
* 💬 Streamlit chat interface

### Gemini Vision

* 🖼️ Image understanding
* 📤 Image upload
* 🌐 Random sample images
* ✍️ Custom prompts
* 🧠 Gemini multimodal analysis
* ⚡ Async AutoGen model calls

---

# 🔐 Security

Never expose your Gemini API key publicly.

Add the following to `.gitignore`:

```text
.env
__pycache__/
*.pyc
.streamlit/secrets.toml
```

If an API key is accidentally pushed to GitHub, revoke it and generate a new one.

---

# 📚 Learning Outcomes

This project demonstrates practical implementation of:

* Generative AI
* Multi-Agent AI systems
* Microsoft AutoGen
* Google Gemini
* Multimodal AI
* AI agent collaboration
* Async Python programming
* Streamlit application development
* Environment variable management

---

# 🔮 Future Improvements

* 🧠 Add agent memory
* 🛠️ Add custom tools for agents
* 📅 Integrate real-time calendars
* 🗄️ Add database support
* 👥 Add more specialized agents
* 📊 Add agent activity monitoring
* 🖼️ Add advanced vision capabilities
* 🚀 Deploy applications to the cloud
* 🔐 Add user authentication

---

# 👩‍💻 Author

## Swati Jadhav

**B.Tech in Artificial Intelligence & Data Science**

### GitHub

https://github.com/swati2064

### LinkedIn

https://www.linkedin.com/in/swati-jadhav-b759a6315/

---

# ⭐ Support

If you find this project useful, please consider giving the repository a ⭐ on GitHub.

---

<p align="center">
  🤖 Built with Python • Microsoft AutoGen • Google Gemini • Streamlit
</p>
