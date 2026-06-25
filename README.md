# HisaabAI: Voice-First Financial Assistant

HisaabAI is an AI-driven tool designed to bridge the digital literacy gap for street vendors in Pakistan. By converting spoken Urdu and English into digital ledgers, the platform simplifies financial tracking for users with limited technical experience. This project was awarded 5th position at the HEC Generative AI Hackathon.

## Tech Stack
* **Backend**: Python (FastAPI/Flask-based structure).
* **AI/ML Integration**: Dedicated services for Natural Language Processing (NLP), Speech-to-Text (STT), and data storage[cite: 2].
* **Frontend**: Responsive HTML/CSS/JS dashboard for real-time ledger management.

## Key Features
* **Voice-to-Ledger**: Automated transcription and processing of spoken financial transactions.
* **Insight Generation**: Analytics module for tracking vendor credit and daily sales.
* **Modular Architecture**: Separated concerns via `nlp_service`, `stt_service`, and `storage_service` to maintain code scalability.
