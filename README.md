# 💬 ChatGPT-like Chatbot

This is a simple **AI chatbot** built with **Streamlit** and **OpenAI’s GPT-4 model**.  
It’s designed to mimic the ChatGPT experience — you can type in your questions, and it’ll reply intelligently in real time.  

I built this project to learn how to connect Python apps with OpenAI’s API and to create an interactive chat interface that feels smooth and modern.
Here is the screenshot of the created chatbot.

<img width="1358" height="766" alt="image" src="https://github.com/user-attachments/assets/c707c1bc-8e6b-441d-9032-60048b2f1741" />


## ✨ What it Does

- Lets you **chat with an AI assistant** just like ChatGPT  
- Keeps **conversation history** during your session  
- Uses **OpenAI’s GPT-4.1 model** for smart, context-aware responses  
- Built with **Streamlit**, so it runs right in your browser — no complex setup needed  
- Keeps your **API key safe** in a `.env` file  

---

## 🧰 What You Need

You’ll need:
- Python 3.8 or higher  
- An **OpenAI API key**  
- The following Python packages:  
  - `streamlit`  
  - `openai`  
  - `python-dotenv`

---

## ⚙️ How to Run It

1. CLONE THIS REPO
   ```bash
   git clone https://github.com/SrimathiKR/Chatgpt-like-chatbot.git
   cd Chatgpt-like-chatbot
2. CREATE AND ACTIVATE VIRTUAL ENVIRONMENT
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate
3. INSTALL DEPENDENCIES
pip install streamlit openai python-dotenv
4. ADD API KEY TO .env FILE
OPENAI_API_KEY=your_api_key_here
5. RUN CHATBOT
streamlit run app.py
