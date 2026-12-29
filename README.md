# Peak Style
 
Your AI personal stylist. Upload your closet and get outfit ideas that fit your day.
 
Built at DubHacks 2026 by Belinda Mao, Stephanie Yang, Christie Oh, and Emi Matsui.
 
**[Live demo](https://personal-stylist-cyim.onrender.com/)** (may take about a minute to load) | **[Code](https://github.com/Belinda08/Peak-Style)**
 
## Screenshots

### Today's look

<img width="1468" height="722" alt="Screenshot 2026-12-28 at 23 19 46" src="https://github.com/user-attachments/assets/cbbaa779-4349-4179-9aab-cd3228a65e38" />

### Home page

<img width="1468" height="722" alt="Screenshot 2026-12-28 at 23 18 08" src="https://github.com/user-attachments/assets/248f6537-0308-4b57-9c62-54a1a3c99290" />


### Upload closet

<img width="1468" height="722" alt="Screenshot 2026-12-28 at 23 18 21" src="https://github.com/user-attachments/assets/90eb7a91-ea33-4593-b162-f4b3a98ad332" />

### Find Your Style

<img width="1468" height="722" alt="Screenshot 2026-12-28 at 23 30 16" src="https://github.com/user-attachments/assets/b1b3b861-6adf-4a0a-bd92-fcc6079c2aba" />


## Built with
 
- **Frontend:** React, TypeScript, Tailwind CSS, Vite
- **Backend:** Python, FastAPI
- **AI:** Google Gemini API
- **Weather:** WeatherAPI
- **Storage:** SQLite, plus image folders for photos
- **Hosting:** Render
 
## Run it locally
 
You need Python 3 and Node.js.
 
```bash
git clone https://github.com/Belinda08/Peak-Style.git
cd Peak-Style
cp .env.example .env
```
 
Fill in the Gemini and WeatherAPI keys and the Gemini model names in `.env`, then run:
 
```bash
bash start.sh
```
 
Open http://localhost:8443 in your browser. Never commit `.env` to the repo.

> **Note:** This is a shared demo. Please don't upload personal photos. Uploaded items may be erased when the app restarts.
 
