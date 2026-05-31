# GreenTrails - Eco-First Travel Planner

Plan trips that feel good and do good. GreenTrails is a web-based eco-travel platform that helps travelers compare greener options, calculate carbon impact, and discover sustainable stays and activities without sacrificing convenience.

## Problem Statement

Tourism contributes significantly to global emissions, but travelers lack a single, trustworthy place to plan sustainable trips. Existing options make it hard to understand impact, compare alternatives, and book eco-friendly stays without extra research. GreenTrails closes this gap with an end-to-end eco-travel planner.

## Quick Overview (In One Scroll)

- **What it does**: Calculates carbon impact, surfaces greener stays, and enables eco-aware trip planning
- **Who it helps**: Travelers who want to reduce environmental impact without losing comfort or convenience
- **How it works**: React frontend + Django REST backend with maps, listings, reviews, and bookings

## Key Features

- Carbon footprint calculator for trip planning
- Eco-conscious accommodation discovery and recommendations
- Destination listings with reviews and badges
- Interactive maps and geo-search for places
- User authentication, profiles, and booking flows
- REST API backend for structured data access

## UI Screenshots

Use these placeholders to drop in screenshots or mockups. Screens are based on frontend routes and components.

**Home / Landing**

<div align="center">
<img src="Screenshots/Home.png" alt="Home Screenshot" width="350">
</div>
<div align="center">
<img src="Screenshots/Home1.png" alt="Home Screenshot" width="350">
</div>

**Plan Map**

<div align="center">
<img src="Screenshots/PlanMap.png" alt="Plan Map Screenshot" width="350">
</div>

**Carbon Calculator**

<div align="center">
<img src="Screenshots/CarbonCalculator.png" alt="Carbon Calculator Screenshot" width="350">
</div>


## Tech Stack & Dependencies

**Frontend**
- React 18, React Router, Axios
- Mapbox GL + Mapbox Geocoder
- Tailwind CSS, Framer Motion, Swiper

**Backend**
- Django 5 + Django REST Framework
- JWT authentication (SimpleJWT)
- Django CORS Headers
- Storage: Django Storages + AWS SDK (boto3)
- Database: SQLite (local dev), optional MySQL via PyMySQL

See [backend/requirements.txt](backend/requirements.txt) and [frontend/package.json](frontend/package.json) for full dependency lists.

## Prerequisites

- Python 3.11+ with `pip`
- Node.js 18+ with `npm`
- (Optional) Mapbox access token for maps

## Installation

### 1) Backend (Django)

```bash
cd backend
python -m venv .venv
.
.\.venv\Scripts\activate
pip install -r requirements.txt
cd bitbuild
python manage.py migrate
python manage.py runserver
```

### 2) Frontend (React)

```bash
cd frontend
npm install
npm start
```

## Usage Examples

### Run both apps locally

```bash
# Terminal 1
cd backend\bitbuild
python manage.py runserver

# Terminal 2
cd frontend
npm start
```


## Project Structure

```
.
README.md
backend/
	requirements.txt
	bitbuild/
		manage.py
		bitbuild/
			settings.py
			urls.py
		Authentication/
		Destinations/
		templates/
		static/
frontend/
	package.json
	tailwind.config.js
	public/
	src/
		Components/
		Context/
		Pages/
		App.js
		Axios.js
```

## Contribution Guide

1. Fork the repo and create a feature branch.
2. Keep changes focused and include tests where appropriate.
3. Open a pull request with a clear summary and screenshots for UI changes.

