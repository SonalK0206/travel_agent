# AI Personal Travel Assistant ✈️

An AI-powered travel assistant built using Streamlit and Groq's Llama 3.3 model. It helps users explore travel destinations and generate personalized recommendations through a conversational interface.

## Features
- AI-powered travel recommendations.
- Suggestions for popular landmarks, food spots and hidden gems.
- Conversational interface with chat history.
- Destination-related factual context using Wikipedia.
- Secure Groq API key input.

## Tech Stack
- **Language:** Python
- **Frontend:** Streamlit
- **AI Model:** Llama 3.3 70B Versatile
- **AI API:** Groq API
- **External API:** Wikipedia
- **Libraries:** Requests, Groq, Streamlit

## Installation

```bash
git clone <repository-url>
cd <project-folder>
pip install streamlit requests groq
```

Enter your Groq API key in the sidebar to start interacting with the travel assistant.

## How It Works
1. User enters a travel destination or query.
2. The application retrieves available destination context from Wikipedia.
3. Groq's Llama 3.3 model processes the query and conversation history.
4. Personalized travel recommendations are displayed through Streamlit.

## Purpose
Developed to explore the integration of Large Language Models, external APIs and conversational AI for intelligent travel assistance.
