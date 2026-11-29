🏸 Bennett Rallyforge

A simple campus sports web app for Bennett University. Find games, meet other players, book courts and chat with your group, all in one place.

Built with Python + HTML + CSS + JavaScript. No extra libraries needed.

✨ Features
🔍 Discover games: browse games that are looking for players (Badminton, Pickleball, Volleyball, Cricket, Basketball, Tennis) and send a join request
📅 Book a court: create a session by choosing the sport, court, date, time and skill level
✅ Smart booking rules: the app stops you from double booking a court, booking a date in the past, or leaving a box empty
👥 Join requests: see who wants to join your game and accept them
🏠 My rooms: see the members of your game and their skill levels
💬 Room chat: send messages to your group
💾 Saves your data: bookings, join requests, accepted players and chat messages are stored in data.json, so they are still there after a refresh
🛠️ Built With
Part	Used for
Python 3	Runs the web server, checks the booking rules, saves data
HTML	Text, sections and buttons
CSS	Colours, layout and the phone-screen layout
JavaScript	Makes the buttons work and talks to the Python server

Python only uses things that come with it (json, os, webbrowser, datetime, http.server), so there is nothing to install.

🚀 How to Run
Install Python 3 from python.org if you don't have it.
Download or clone this project:
bash
[git clone https://github.com/<your-username>/Bennett-Rallyforge.git](https://github.com/Saksham6517/Bennett-Rallyforge)
cd Bennett-Rallyforge
Start the app:
bash
python app.py
The website opens by itself at http://localhost:8000
To stop it, press Ctrl + C in the terminal.

💡 Want to start fresh? Delete data.json and run the app again.

Without Python

Just double-click index.html. The buttons still work, but nothing is saved.

There is also Bennett.Sports-single-file.html, the whole page in one file that is easy to share (no saving).

🧪 Running the Tests

The tests check the rules in app.py (normal booking, past date, court clash, empty box, invalid date, joining a game twice).

bash
python test_app.py

The tests use a separate temporary file, so your real data.json is not touched.

📁 Project Structure
Bennett-Rallyforge/
├── app.py                           # Python server + booking rules + saving data
├── test_app.py                      # Tests for the rules in app.py
├── index.html                       # The page (text, sections, buttons)
├── style.css                        # Colours and layout
├── script.js                        # Button actions, talks to app.py
├── Bennett.Sports-single-file.html  # Whole page in one file (no saving)
├── images/
│   └── bennett-logo.png             # Bennett University logo
└── data.json                        # Created automatically when you save something

Keep all the files together in the same folder.

📝 Booking Rules

When you create a session, app.py checks that:

Every box is filled in (sport, court, date, time, skill level)
The sport is one of: Badminton, Volleyball, Cricket, Basketball, Pickleball
The date is real and not in the past
The same court is not already booked at that date and time
⚠️ Note

The games, players and scores shown on the page are sample data for demonstration. There is no login or account system yet.

🔮 Future Ideas
Login with Bennett email
Real player profiles and scores
Leave or cancel a booking
Live chat between players

Made with ❤️ at Bennett University
