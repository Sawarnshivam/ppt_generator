📊 Gyaan Deck – AI Powered PowerPoint Generator

Turn long text, markdown, or notes into a polished PowerPoint presentation automatically.

Gyaan Deck is a lightweight web application that converts bulk text into a structured and styled PowerPoint deck (.pptx) using an LLM.
Users can upload their own presentation template and instantly generate slides while preserving fonts, colors, layouts, and images.

This makes it ideal for:

Research summaries

Investor pitch decks

Lecture slides

Reports and documentation

Business presentations

✨ Features
📝 Flexible Text Input

Paste large chunks of text, markdown, notes, or reports.

🎯 Custom Guidance

Provide one-line instructions such as:

“Make this an investor pitch deck”
“Convert this into lecture slides”
“Create a research presentation”

🔑 Bring Your Own API Key

Supports external LLM APIs including:

OpenAI

Anthropic

Gemini

Other compatible providers

⚠️ API keys are never stored or logged.

🎨 Template Based Styling

Upload your own:

.pptx

.potx

The generated slides will inherit fonts, layouts, colors, and styles from your template.

🖼 Template Image Reuse

Existing images from the template are automatically reused when possible.

⚡ Smart Slide Generation

Automatically:

Splits long text into logical slide sections

Generates titles and bullet points

Ensures reasonable slide counts

📥 Instant Download

Get a ready-to-use PowerPoint file immediately.

🔒 Privacy First

No storage of user text

No storage of API keys

No logging of uploaded files

🚀 Quick Start
1️⃣ Clone the repository
git clone https://github.com/Sawarnshivam/ppt_generator.git
cd ppt_generator
2️⃣ Install dependencies

Backend uses FastAPI + python-pptx

pip install -r requirements.txt

Frontend is static HTML / JS / CSS, so no build step is required.

3️⃣ Run the application
uvicorn app:app --reload

Open in browser:

http://localhost:8000
🖥️ How to Use

Paste your text or markdown

Add optional guidance instruction

Enter your LLM API key

Upload a PowerPoint template (.pptx / .potx)

Click Generate

Download your generated PowerPoint deck

🏗️ Project Architecture
Frontend

HTML

Tailwind CSS

Vanilla JavaScript

Handles:

Text input

Template upload

API key input

Download generated slides

User notifications and progress feedback

Backend (FastAPI)

Responsible for:

Processing user input

Splitting text into slide sections

Calling LLM APIs

Mapping generated content onto template layouts

Creating the PowerPoint using python-pptx

📂 Project Structure
ppt_generator
│
├── app.py
├── requirements.txt
├── templates/
├── static/
│
└── README.md
🌟 Possible Future Enhancements

🗣 Auto-generate speaker notes

📊 Built-in presentation styles (investor pitch, business report, lecture)

👀 Live slide preview

🔁 Retry logic for unstable LLM APIs

📑 Export to Google Slides / PDF

🧠 Smarter slide structuring

🎯 Use Cases

Students converting research notes → presentations

Founders creating pitch decks

Analysts turning reports → slides

Teachers generating lecture slides

📄 License

MIT License

Free to use, modify, and distribute.
