# Find My Way On Campus
 
Gets you from your front door to the right seat in the right room, on time.
 
<!-- IMAGE: hero shot, e.g. the indoor map or the chat -->
![Find My Way On Campus](docs/images/indoor-map.jpg)
 
## Why we made it
 
Nancy Rothwell is a hard building to find your way around. It's big and the rooms are spread over four floors, so finding the right one isn't always obvious, especially the first time.
 
It isn't only a Manchester thing either. One of us studies at UCL, which has more than 200 buildings across London.
 
On the day, one of us turned up to the hackathon on crutches. Stairs suddenly mattered a lot more, so step-free routes went into the plan straight away. From there it made sense to think about wheelchair users and students with visual impairments too, which is why the whole app can be used by voice.
 
## What it does
 
Starts from your timetable and works out your next class, and when you need to leave to make it.
 
<!-- IMAGE: day calendar -->
![Day calendar](docs/images/calendar.jpg)
 
You pick how you're getting there (walking, running or the bus) and it shows the route and tells you if you're cutting it close.
 
<!-- IMAGE: route from home to the building -->
![Route from home to the building](docs/images/route.jpg)
 
Once you reach the building it switches to indoor directions by itself. Tell it where you are ("I'm at the east entrance") and it takes you to the room one step at a time, with the route drawn on the real floor plan.
 
<!-- IMAGE: chat conversation -->
![Chatting with the assistant](docs/images/chat.jpg)
 
If you can't take the stairs, it won't send you up any. You can talk to it instead of typing. And if you say you're lost or hurt, it offers to get a person involved.
 
<!-- IMAGE: settings -->
![Settings](docs/images/settings.jpg)
 
For the hackathon we kept indoor mode to one building, Nancy Rothwell (ground to third floor). Turning a floor plan into something you can route on takes a bit of work, but it's the kind of step that could be automated for other buildings.
 
## GreatUniHack 2026
 
We built this at GreatUniHack 2026, the University of Manchester's student hackathon run by UniCS, for Reply's "AI on Campus" challenge. Everything you see here came together in one day.
 
The full write-up and demo are on [Devpost](https://devpost.com/software/find-my-way-on-campus).
 
## Built with
 
React, TypeScript, Vite, Python, FastAPI, Claude, Google Routes API, ElevenLabs
 
## Running it locally
 
You'll need Python 3.11+ and Node.js.
 
**Backend**
 
```bash
cd backend
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload --port 8000
```
 
**Frontend** (in a second terminal)
 
```bash
cd frontend
npm install
npm run dev
```
 
Then open http://localhost:5173.
 
The API keys go in `backend/.env` (Anthropic, Google Maps, ElevenLabs) and `frontend/.env` (Google Maps). It still runs without them, just with simpler canned replies, a saved bus route and your browser's built-in voice.
 