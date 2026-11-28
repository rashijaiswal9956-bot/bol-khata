# BolKhata 🎙️

Voice-first AI ledger and *udhaar* manager for Indian *kirana* stores and small businesses. Built with Hindi/Hinglish speech recognition for the Scaler × Flow Hackathon.

## Run with Docker (One Command)
```bash
docker build -t bol-khata . && docker run -p 8080:80 bol-khata
```
Then open `http://localhost:8080` in Google Chrome or Microsoft Edge.

## Features
- **Hindi & Hinglish Voice Entry:** Speak naturally (e.g., *"Ramesh ke khate mein 250 rupaye likh do"*).
- **Zero Secret Keys:** Uses browser-native Web Speech API and `localStorage`.
- **One-Tap WhatsApp Reminders:** Instantly send pre-filled payment reminders to customers.

