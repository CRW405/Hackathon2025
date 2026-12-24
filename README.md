
# 2084 — Computer Lab Management

2084 is a computer lab monitoring and management dashboard for tracking activity across a lab. It combines badge entry records, network traffic observations, live cameras, login events, and configurable alerts in one web interface.

## Features

- **Badge tracking:** Record student name and badge ID when a badge is swiped.
- **Network activity:** View captured visits, source IPs, hostnames, and timestamps.
- **Live cameras:** Stream camera feeds from lab systems to the dashboard with automated person counting and identification via swipe correlation.
- **Login monitoring:** Detect and report lab system login and logout events.
- **Keyword alerts:** Flag badge or network activity that matches configured keywords.
- **Filtering:** Search activity by name, badge ID, or website.

## How It Works

1. Lab-side scripts collect badge swipes, network events, login sessions, and camera frames.
2. The Flask API receives these events and stores swipe and network records in MongoDB.
3. The administrative client retrieves the data and combines it into recent-activity views.
4. Administrators use the dashboard to inspect events, view camera feeds, and configure alerts.

## Uses

- Monitor lab occupancy and entry activity.
- Review internet use and connected systems.
- Identify unusual or prohibited activity with configurable alerts.
- View live security camera feeds and recent login activity.

## Quick Start

Requires Python, MongoDB, and access to the lab's badge reader, cameras, or network sensors.

```bash
pip install -r requirements.txt

# Start MongoDB, then start the API
python admin/server/server.py

# In another terminal, start the dashboard
python admin/client/client.py
```

Open `http://127.0.0.1:5000`. The API uses port `6000` by default; configure `SERVER`, `SERVER_PORT`, `MONGO_URI`, and `DB` through environment variables or `.env`.

## Legal Disclosure

2084 processes identity, network, login, and camera data. Use it only in authorized labs and environments, with appropriate consent and notice. Operators are responsible for complying with applicable privacy, retention, workplace, and monitoring laws.
