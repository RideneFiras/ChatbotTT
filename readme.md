# TT Assistant

A support chatbot that answers telecom questions in Tunisian dialect, Arabic, French and English, by text or voice. It works on the web and on Telegram.

We built it in a team of four for a Tunisie Telecom challenge at the AI for CSR Hackathon, and finished 3rd.

![Web chat answering questions written in Tunisian and English](assets/web1.jpeg)

## Why

Many people in Tunisia type the dialect in Latin letters ("kifech najm nechri puce"), mix in French and don't worry about spelling. Most bots can't follow. The challenge was about making customer service easier to reach, so this was the problem we picked.

## How it works

![The n8n workflow, from web and Telegram inputs to the reply](assets/workflow.png)

1. A message arrives from the web page or from Telegram. On the web, voice is first turned into text with Whisper.
2. The first agent works out the language and rewrites the message as a clear question. It doesn't answer.
3. The second agent looks for the answer in a [Google Sheet of questions and answers](https://docs.google.com/spreadsheets/d/1CYnQu4ZHmeurehy0tpQ-otsPIDXEkilOkRLFVQ7XviE/edit?gid=355261121#gid=355261121) and replies in the customer's language.

If the sheet has no answer, the bot says so and gives the support number.

| Arabic on Telegram | French on Telegram |
| --- | --- |
| <img src="assets/telegram1.jpg" width="280" alt="Telegram chat in Arabic"> | <img src="assets/telegram2.jpg" width="280" alt="Telegram chat in French"> |

## Built with

n8n, OpenAI (gpt-4o-mini), Whisper, gTTS, FastAPI, Google Sheets, Telegram Bot API, plain HTML, CSS and JavaScript.

## Run it

You need Python 3.10 or newer, an n8n instance, an OpenAI key and Google Sheets access.

```bash
git clone https://github.com/RideneFiras/ChatbotTT.git
cd ChatbotTT/backend
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
make start
```

Then import `workflow.json` into n8n, add your OpenAI, Google Sheets and Telegram credentials, and activate it. The backend expects n8n at `http://localhost:5678/webhook/n8n-chatbot`. You can change that in `backend/app.py`.

## Team

Firas Ridene, Nomo Philippe André, Louai Ouni and Wilfried Bone.

More about the hackathon in this [LinkedIn post](https://www.linkedin.com/posts/firas-ridene_ai-hackathon-csr-activity-7333733843293614081-mq3R).
