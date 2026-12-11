# Meeting Assistant: AI-Powered Meeting Notes Generator

A browser-based app that records live meetings, transcribes Tamil and English speech, and generates structured meeting notes using AI. Built as a team internship project (2026).

## Features
- Live audio recording from the browser (MediaRecorder API)
- Speech-to-text with Groq Whisper (whisper-large-v3), supports Tamil, English and code-switched speech
- Structured notes from Llama 3.3 70B: summary, speakers, key topics, action items, decisions
- Notes in English, Tamil, or both side by side
- Export to Word (.doc), PowerPoint (.pptx, via PptxGenJS) or email
- Meeting history saved in the browser (localStorage)
- Simple multi-user login with separate meeting history per user (demo accounts only)

## Tech Stack
HTML, JavaScript, Groq API (Whisper + Llama 3.3), MediaRecorder API, PptxGenJS, localStorage

## How to Run
1. Get a free API key from [console.groq.com](https://console.groq.com)
2. Open `meeting github.html` and replace `YOUR_GROQ_KEY_HERE` with your key
3. Open the file with the VS Code Live Server extension (needed for microphone access)
4. Login with the demo account in the file, click Start Recording, then Stop to get your notes

## Limitations
- Needs an internet connection (Groq API)
- Login accounts are hardcoded for demo purposes, not a real database
- No speaker identification (diarization) yet
- History is lost if browser data is cleared

## Future Work
Speaker diarization, a real database backend, auto-email to attendees, offline mode with a local Whisper model.

## Team
Dharshini R, Iswarya T R, Al Ameera Shiefa S
