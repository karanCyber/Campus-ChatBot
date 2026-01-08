# <img src="images/logo.png" width="80" height="80" alt="Logo"> Campus Chatbot 


The Campus Chatbot is an intelligent virtual assistant designed to help students quickly access important university-related information.
Powered by Natural Language Processing (NLP) and multilingual support, it allows students to ask questions naturally and receive instant, accurate answers.

This chatbot improves student support by making information easily accessible without browsing multiple pages or contacting administrative offices.

---

## Features

- 🤖 NLP-based question understanding (semantic similarity using MiniLM)
- 🌍 Multi-language support (German, Hindi, Spanish, etc.)
- 🧠 FAQ-driven knowledge base
- 📄 PDF support (exam timetables, forms)
- 🖼️ Image support (campus map, location images)
- 🔗 Clickable link buttons (student portal, VPIS)
- 💬 Modern floating chat UI
- ⚡ Flask backend API
- 📝 Logs unknown questions for continuous improvement

---

## 🛠️ Technologies Used

### **Backend**
- Python (Flask)
- Sentence Transformers (`all-MiniLM-L6-v2`)
- PyTorch (CPU)
- GoogleTrans (auto-translation)
- Flask-CORS

### **Frontend**
- HTML / CSS / JavaScript
- Floating chatbot widget
- Quick reply buttons
- Rich rendering for links, images, PDFs
- **Performance Monitoring**: Vercel Speed Insights integration

---

## How to Run Locally

1. Open project folder in terminal:
   cd Campus-ChatBot

2. Create and activate virtual environment:
   python -m venv venv
   venv\Scripts\activate

3. Install required packages:
   pip install torch --index-url https://download.pytorch.org/whl/cpu
   pip install sentence-transformers
   pip install flask flask_cors
   pip install googletrans==4.0.0-rc1
   If googletrans does not work:
      pip install deep-translator

4. Install frontend dependencies (for Vercel Speed Insights):
   npm install

5. Start backend server:
   python app.py

   It runs at:
   http://127.0.0.1:5000

6. Open the chat UI:
   Double click on index.html to open in browser.
   The chatbot will appear as a floating widget.

---

## Deploying to Vercel

### Prerequisites

- A [Vercel account](https://vercel.com/signup)
- The [Vercel CLI](https://vercel.com/docs/cli) installed
- Your project connected to a git repository

### Setup Speed Insights

1. **Enable Speed Insights** on Vercel Dashboard:
   - Go to your [Vercel Dashboard](https://vercel.com/dashboard)
   - Select your project
   - Go to **Settings** → **Speed Insights**
   - Click **Enable**

2. **Deploy your app**:
   ```bash
   vercel deploy
   ```

   Or connect your git repository for automatic deployments.

3. **View Speed Insights Data**:
   - Once deployed and users have visited your site
   - Go to your project's **Speed Insights** tab in Vercel Dashboard
   - Monitor performance metrics, Core Web Vitals, and more

### How Speed Insights Works

The Campus Chatbot includes Vercel Speed Insights integration that:
- Automatically tracks Web Vitals (LCP, FID, CLS)
- Monitors real user performance
- Requires no configuration beyond enabling it in Vercel
- Works with the static frontend and Flask backend

For more details, see [Vercel Speed Insights documentation](https://vercel.com/docs/speed-insights).

---

## How It Works

- The user types a message in the chat.
- Backend detects language
- If non-English → translates to English
- NLP model finds closest FAQ
- If confidence is high → return answer
- If low → ask user to rephrase
- Answer translated back to user’s language
- UI displays text, images, PDFs, and link buttons

---

## Editing FAQ Responses

Open faqs.json and add new Q&A in the following format:

[
  {
    "question": "How do I register for modules?",
    "answer": "Go to VPIS → Module Registration → Select Semester → Submit."
  },<br>
  {
    "question": "Where can I see the campus map?",
    "answer": "Here is the campus map.",
    "image": "static/map.png"
  },<br>
  {
    "question": "Where is the student portal?",
    "answer": "You can access it below.",
    "link": "https://vpis.fh-swf.de"
  }
]

Save the file and restart `app.py`.

---

## Example User Questions to Try

- "What are the library timings?"
- "How do I register for modules?"
- "Where can I see my timetable?"
- "How do I contact admin office?"
- Wo ist die Bibliothek?” 🇩🇪
- “कैंपस मैप कहाँ है?” 🇮🇳
- “Dónde está mi horario?” 🇪🇸

---

## Team Members

- Rohit
- Tejas
- Karan
- Ahmed
- Sonika

---

## Status

- NLP chatbot working ✅
- Web chat UI connected ✅
- FAQ knowledge base editable ✅
- Multi-language Support ✅
- Vercel Speed Insights Integration ✅
- Ready for Vercel Deployment ✅

