# RoamWise – Explore Bengaluru, One Walk at a Time

**RoamWise** is a local-first walking companion designed to help people explore Bengaluru through planned walking routes, curated nearby places, and personalized walking experiences.

Instead of simply navigating from one destination to another, RoamWise helps users discover interesting places along their route, manage their walking time, and keep track of their completed explorations.

🌐 **Live Demo:** https://roam-wise-kappa.vercel.app/

💻 **Source Code:** https://github.com/tanmayast9/RoamWise

---

## 🎯 The Problem

Exploring a city often involves switching between multiple apps to find interesting places, plan routes, estimate travel time, and organize visits.

People may miss interesting locations along their route or spend more time planning than actually exploring.

RoamWise aims to make this experience simpler by bringing route planning, local discovery, and walking progress together in one application.

## 💡 The Solution

RoamWise provides a walking-focused exploration platform where users can:

- Choose a starting point and destination.
- Discover curated places along their route.
- Build an itinerary based on their available time and interests.
- Compare direct routes with routes containing additional stops.
- Save walks and track their exploration history.

## ✨ Key Features

### 1. Journey Planning
- Select starting and destination landmarks.
- Configure walking pace and starting time.
- Choose predefined or custom time budgets.
- Select interests to personalize place discovery.

### 2. Explore Nearby Places
- Discover curated Bengaluru locations.
- Filter places by category and area.
- Search and sort locations.
- View place details and map markers.
- Add interesting places to a walking itinerary.

### 3. Smart Itinerary Management
- Compare direct routes with routes containing additional stops.
- View estimated walking time, visit duration, and distance.
- Get warnings when an itinerary exceeds the selected time budget.
- Reorder stops, edit visit durations, and restore recommendations.

### 4. Curated Walking Experiences
- Explore themed walking experiences.
- Preview curated walking routes.
- Load selected experiences directly into the planner.

### 5. My Trips
- Save and resume walking itineraries.
- Update or delete saved walks.
- Mark destinations as visited or skipped.
- Track completed walks and remaining journey estimates.

### 6. Walk Passport
- Track completed walking experiences.
- View exploration statistics.
- Earn achievements based on completed walks.
- Maintain a private travel journal.

### 7. Navigation and Location
- Open walking directions through Google Maps.
- Use browser location tracking with permission.
- Track progress while the planner is open.
- Share a walk recap without including profile information.

### 8. Responsive Experience
- Map-focused planning interface.
- Responsive navigation and layouts.
- Dedicated pages for exploring, planning, trips, and places.

---

## 🛠️ Technology and Integrations

| Technology / Service | Purpose |
|---|---|
| Vite | Development server and build tooling |
| JavaScript frontend | Application functionality |
| OSRM | Walking route calculations |
| Browser Geolocation API | Optional location tracking |
| Browser Local Storage | Saving trips and user data locally |
| Google Maps | External walking directions |

*The table describes the documented implementation. Check the current dependency manifest before adding a more specific framework or library list.*

## 🏗️ How It Works

1. The user selects a starting point
