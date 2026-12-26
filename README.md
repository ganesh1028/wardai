# WardAI — AI Wardrobe Organizer

An AI-powered wardrobe management web app that provides weather-aware outfit suggestions and a **StyleBot** fashion chat assistant.

- **Live Demo:** https://wardai.onrender.com

## Features
- **Wardrobe Manager:** Add, organize, and remove clothing pieces across Tops, Bottoms, and Footwear with image uploads.
- **Persistent Storage:** Saves uploaded images and wardrobe data to the backend (`uploads/` and `data/wardrobe.json`) instead of browser-only `localStorage`.
- **AI Outfit Suggestions:** Generates daily outfit recommendations based on your uploaded wardrobe, occasion, and weather.
- **StyleBot Chat Assistant:** Built-in fashion AI chatbot for styling tips, color combos, and outfit advice.

## Tech Stack
- **Frontend:** HTML, CSS, Vanilla JavaScript
- **Backend:** Node.js, Express.js, REST APIs
- **AI Integration:** OpenRouter API (`meta-llama/llama-3.1-8b-instruct`)
- **Storage:** File-based image uploads & JSON persistence
- **Deployment:** Render

## Project Structure
```text
wardai/
├── data/
│   └── wardrobe.json
├── public/
│   ├── app.js
│   ├── index.html
│   └── style.css
├── uploads/
├── .gitignore
├── package.json
├── package-lock.json
└── server.js
