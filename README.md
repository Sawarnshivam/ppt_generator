# 📊 Gyaan Deck – AI Powered PowerPoint Generator

Turn **long text, markdown, or notes into a polished PowerPoint presentation automatically.**

Gyaan Deck is a lightweight web application that converts bulk text into a structured and styled **PowerPoint deck (.pptx)** using an LLM. Users can upload their own presentation template so the generated slides automatically inherit **fonts, colors, layouts, and styles**.

---

## 🎯 Ideal For

- 📚 Research summaries  
- 💼 Investor pitch decks  
- 🎓 Lecture slides  
- 📑 Reports and documentation  
- 📊 Business presentations  

---

## ✨ Features

### 📝 Flexible Text Input
Paste **large chunks of text, markdown, notes, or reports.**

### 🎯 Custom Guidance
Provide a one-line instruction to guide slide generation.

Examples:

- *Make this an investor pitch deck*
- *Convert this into lecture slides*
- *Summarize this research paper into slides*

### 🔑 Bring Your Own API Key
Supports multiple LLM providers:

- OpenAI  
- Anthropic  
- Gemini  
- Other compatible APIs  

API keys are **never stored or logged**.

### 🎨 Template Based Styling

Upload your own:

- `.pptx`
- `.potx`

Generated slides automatically inherit:

- Fonts  
- Layouts  
- Colors  
- Styles  

from the template.

### 🖼 Template Image Reuse
Existing images from the template are **reused automatically when possible**.

### ⚡ Smart Slide Generation
Automatically:

- Splits long text into logical slide sections  
- Generates titles and bullet points  
- Ensures reasonable slide counts  

### 📥 Instant Download
Download a **ready-to-use PowerPoint file instantly.**

### 🔒 Privacy First

- No storage of user text  
- No storage of API keys  
- No logging of uploaded files  

---

# 🚀 Quick Start

## 1️⃣ Clone the repository

```bash
git clone https://github.com/Sawarnshivam/ppt_generator.git
cd ppt_generator
```

---

## 2️⃣ Install dependencies

Backend uses **FastAPI + python-pptx**

```bash
pip install -r requirements.txt
```

Frontend is **static HTML / JS / CSS**, so no build step is required.

---

## 3️⃣ Run the application

```bash
uvicorn app:app --reload
```

Open in your browser:

```
http://localhost:8000
```

---

# 🖥️ Usage

1. Paste your **text or markdown**
2. Add optional **guidance instruction**
3. Enter your **LLM API key**
4. Upload a **PowerPoint template (.pptx / .potx)**
5. Click **Generate**
6. Download your **generated PowerPoint deck**

---

# 🏗️ Architecture

## Frontend

Built with:

- HTML  
- Tailwind CSS  
- Vanilla JavaScript  

Handles:

- Text input
- Template upload
- API key input
- Downloading generated slides
- UI notifications

---

## Backend (FastAPI)

Responsible for:

- Processing user input
- Splitting text into slide sections
- Calling LLM APIs
- Mapping generated content to template layouts
- Creating PowerPoint slides using **python-pptx**

---

# 📂 Project Structure

```
ppt_generator
│
├── app.py
├── requirements.txt
├── templates/
├── static/
└── README.md
```

---

# 🌟 Future Enhancements

- 🗣 Auto-generated speaker notes
- 🎨 Built-in presentation styles
- 👀 Live slide preview
- 🔁 Retry logic for unstable APIs
- 📄 Export to PDF or Google Slides

---

# 📄 License

MIT License

Free to **use, modify, and distribute**.
