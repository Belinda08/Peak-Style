# Peak Style
 
Your AI personal stylist. Upload your closet and get outfit ideas that fit your day.
 
Built at DubHacks 2026 by Belinda Mao, Stephanie Yang, Christie Oh, and Emi Matsui.
 
**[Live demo](https://personal-stylist-cyim.onrender.com/)** (may take about a minute to load) | **[Code](https://github.com/Belinda08/Peak-Style)**
 
## Screenshots
 
### Home page
 
<img width="700" alt="Peak Style home page" src="https://github.com/user-attachments/assets/c1b7c7f2-0ff9-4a4e-a887-ecd19809ce95" />
<img width="700" alt="Peak Style home page, continued" src="https://github.com/user-attachments/assets/e1bab5dd-9872-472b-a54f-6262b1fa85ae" />
<img width="700" alt="Peak Style home page, continued" src="https://github.com/user-attachments/assets/48abc813-67b8-4016-94ff-c74d03133d49" />
 
### Upload closet
 
<img width="700" alt="Closet upload page" src="https://github.com/user-attachments/assets/8b53d27b-316a-409c-88f0-0012a3d0990e" />
 
### Today's Outfit
 
<img width="700" alt="Today's Outfit form" src="https://github.com/user-attachments/assets/2eece424-c852-47e7-9ec2-88db02785d47" />
 
### Find Your Style
 
<img width="700" alt="Find Your Style form" src="https://github.com/user-attachments/assets/a3406a46-0f4d-4163-9628-2f0a4baf37ce" />
 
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
 
