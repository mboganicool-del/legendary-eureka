# Lovers Hub - Dating Website

A romantic dating platform where individuals can meet, connect, and find their perfect match. Built with Flask and featuring a beautiful pinkish-red theme.

## Features

- **User Profiles**: Create detailed profiles with photos, bio, and preferences
- **Matching System**: Find compatible partners based on gender preferences
- **Location-based**: Share your location to connect with local singles
- **Age Verification**: Only users 18 and above can register
- **Gender Preferences**: Choose to seek women, men, or gay/lesbians
- **Secure Authentication**: Password hashing and session management
- **Responsive Design**: Beautiful pinkish-red theme that works on all devices

## Tech Stack

- **Backend**: Flask (Python)
- **Database**: SQLite
- **Frontend**: HTML, CSS
- **Deployment**: Heroku-ready

## Local Development

### Prerequisites

- Python 3.8+
- pip

### Setup

1. Clone or download the project
2. Navigate to the project directory
3. Create a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```
4. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
5. Run the application:
   ```bash
   python app.py
   ```
6. Open your browser to `http://localhost:5000`

### Default Admin Account

- Email: admin@lovershub.com
- Password: admin

## Deployment

### Heroku

1. Install Heroku CLI
2. Login: `heroku login`
3. Create app: `heroku create your-lovers-hub`
4. Push: `git push heroku main`
5. Open: `heroku open`

## Database Schema

### Users Table
- id: Primary key
- name: Full name
- email: Unique email
- password: Hashed password
- age: Age (18+)
- gender: Male/Female/Other
- seeking: Women/Men/Gay-Lesbians/Anyone
- location: City/Country
- bio: About me text
- profile_pic: Profile picture filename

### Matches Table
- id: Primary key
- user1_id: User who sent like
- user2_id: User who received like
- status: pending/accepted/rejected

## Contributing

Feel free to contribute to make Lovers Hub even better!

## License

This project is for educational purposes.