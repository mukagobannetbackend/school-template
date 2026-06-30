# Nyabirehe Primary School Website

A professional and functional website for Nyabirehe Primary School, built with Flask and PostgreSQL.

## Features
- **Home Page**: Hero section, welcome message, and key features.
- **About Us**: School history, vision, mission, and facilities.
- **Our Staff**: Dedicated page showcasing teachers and administrators.
- **Academics**: Details on classes (P1-P7), curriculum, and term calendar.
- **Contact Us**: Functional contact form with email notifications and Google Maps integration.
- **Responsive Design**: Built with Bootstrap 5 for mobile and desktop compatibility.

## Setup Instructions

1. **Environment Variables**:
   Create a `.env` file:
   ```env
   SECRET_KEY=your-secret-key
   DATABASE_URL=postgresql://user:password@localhost/dbname
   MAIL_USERNAME=your-email@gmail.com
   MAIL_PASSWORD=your-app-password
   ```

2. **Install Dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Run Application**:
   ```bash
   python app.py
   ```

## Tech Stack
- Backend: Flask, SQLAlchemy, Flask-Mail
- Frontend: HTML5, CSS3, Bootstrap 5
- Database: SQLite (Dev) / PostgreSQL (Prod)
