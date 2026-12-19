# 🤖 AI Call Agent – Two-Way Conversational Voice Assistant

An AI-powered voice calling agent designed to automate real-time conversations with students, answer course-related questions, understand their interests, and assist with free demo class bookings.

The system combines voice communication, conversational logic, question detection, sales intelligence, and automated booking workflows to create a more interactive calling experience.

## 🚀 Project Overview

The AI Call Agent acts as a virtual sales and course counselling assistant. It can initiate calls, communicate with users through voice, understand their responses, provide relevant information, and guide interested students through the demo booking process.

Unlike a basic automated calling system, this project supports two-way conversations where users can ask questions and receive contextual responses during the call.

## ✨ Key Features

- **Two-Way Voice Conversations:** Enables interactive voice communication between the user and the AI calling agent.
- **Automated Outbound Calls:** Initiates calls through the Twilio Voice API.
- **Speech-Based Interaction:** Collects user responses through voice input.
- **Intelligent Question Detection:** Identifies the type of question and provides relevant answers.
- **Course Information Assistance:** Answers questions about courses, technologies, schedules, and related information.
- **Sales Intelligence:** Uses conversational flows to understand student interests and handle common objections.
- **Automated Demo Booking:** Guides interested students through course selection and demo slot booking.
- **Conversation State Management:** Tracks the progress of each call and maintains conversation context.
- **Web Dashboard:** Provides a simple interface to trigger calls.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Flask | Backend application and API endpoints |
| Twilio Voice API | Voice calling and call handling |
| Twilio Gather / TwiML | Speech input and voice responses |
| Python-dotenv | Environment variable management |
| HTML, CSS, JavaScript | Dashboard interface |
| Ngrok | Exposes the local application for webhook communication |
| JSON | Local booking data storage |

**AI model/API integrations:** Configure and document Gemini or Grok only if they are actively used in the current implementation. Keep API credentials private.

## 🏗️ Project Structure

```text
AI-Call-Agent/
│
├── app.py
├── call.py
├── booking_system.py
├── course_booking.py
├── knowledge_base.py
├── question_answerer.py
├── sales_intelligence.py
├── requirements.txt
├── .env.example
├── .gitignore
│
├── static/
│   └── Dashboard assets
│
└── templates/
    └── index.html
```

## ⚙️ How It Works

1. The user receives an automated voice call initiated through Twilio.
2. The AI agent introduces itself and starts the conversation.
3. The user responds through speech.
4. Twilio sends the speech interaction to the Flask application.
5. The question-answering module identifies the user's question.
6. The knowledge base provides relevant course or technology information.
7. Sales intelligence manages the conversation and follow-up questions.
8. If the user is interested, the course booking module collects the required booking details.
9. The booking system saves the booking information locally.
10. The agent confirms the booking and concludes the call.

## 📂 Main Modules

- **app.py:** Main Flask application, voice webhook endpoints, call handling, dashboard, and conversation flow.
- **call.py:** Outbound call integration using Twilio.
- **booking_system.py:** Creates and manages student demo bookings.
- **course_booking.py:** Handles course selection, demo dates, times, and booking conversations.
- **knowledge_base.py:** Stores course information and frequently asked questions.
- **question_answerer.py:** Detects question categories and generates relevant answers.
- **sales_intelligence.py:** Manages sales conversations, follow-ups, and objection handling.

## 💻 Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/badavathnandhini051-creator/AI-Call-Agent.git
cd AI-Call-Agent
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the project root using `.env.example` as a template.

Add the configuration required by your implementation, such as:

```env
TWILIO_ACCOUNT_SID=your_twilio_account_sid
TWILIO_AUTH_TOKEN=your_twilio_auth_token
TWILIO_FROM_NUMBER=your_twilio_phone_number
VOICE_WEBHOOK_URL=your_public_voice_webhook_url
BASE_URL=your_public_base_url
```

Add any additional API keys required by your configured AI integrations.

**Important:** Never upload your actual `.env` file, API keys, Twilio credentials, or private student booking data to GitHub.

### 5. Start Ngrok

Install ngrok separately and expose your local Flask port:

```bash
ngrok http 5000
```

Update your public webhook URL in the `.env` file and configure the corresponding Twilio Voice webhook.

### 6. Run the application

```bash
python app.py
```

Open the dashboard in your browser:

```text
http://127.0.0.1:5000/dashboard
```

## 🎯 Use Cases

- Automated student counselling
- Course enquiry management
- AI-powered customer interaction
- Demo class scheduling
- Automated lead engagement
- Voice-based information assistance

## 🔐 Security

- Store API keys and credentials in environment variables.
- Keep `.env` excluded from version control.
- Do not publish real customer or student phone numbers.
- Use test data when sharing demonstrations publicly.

## 🎥 Project Demo

A demonstration video showing the AI Call Agent's two-way voice interaction and booking workflow will be added here.

[▶ Watch AI Call Agent Demo](https://github.com/badavathnandhini051-creator/AI-Call-Agent/commit/0a8adc2cd576a883f754b49251750cf2bea5c8b8
)
## 👩‍💻 Developer

**Badavath Nandhini**

B.Tech – Computer Science and Engineering

Interested in Artificial Intelligence, Machine Learning, Generative AI, and building practical AI-powered applications.

- GitHub: https://github.com/badavathnandhini051-creator

---

⭐ If you find this project interesting, feel free to explore the repository!
