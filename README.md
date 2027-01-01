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

1. The user selects a starting point and destination.
2. RoamWise retrieves route information through OSRM.
3. Curated nearby places are evaluated using interests, route proximity, time of day, and estimated stop duration.
4. The planner builds an itinerary that considers the user's available time.
5. The user can modify, save, and follow the walking plan.
6. Completed walks contribute to the user's local Walk Passport.

## 📍 Data and Accuracy

RoamWise currently uses curated Bengaluru place and landmark datasets.

- Place information is maintained locally in the project.
- OSRM provides route information when available.
- If routing fails, the application displays a clearly labelled rough estimate rather than presenting an invented route as real.
- Suggested visit durations and detours are estimates.
- Opening hours, live prices, accessibility information, and dietary details are not verified.

## 🔐 Privacy and Data Storage

RoamWise follows a local-first approach.

- Saved trips, favourites, progress, journal notes, and reviews are stored in the current browser.
- User data does not automatically synchronize across devices.
- Location tracking is optional and requires browser permission.
- No backend or external account service is currently configured.

## ⚠️ Current Limitations

- The curated location dataset covers selected Bengaluru areas rather than the entire city.
- Route and visit-duration estimates may differ from actual conditions.
- Weather-aware planning and live venue information are not currently integrated.
- Accessibility information is not verified.
- Saved data is browser-specific and is not synchronized between devices.
- Background and spoken navigation are not supported.

These limitations are documented to distinguish implemented functionality from potential future improvements.

## 🚀 Run Locally

### Prerequisites

- Node.js 20.19+ or 22.12+
- npm

### Installation

```bash
# Clone the repository
git clone https://github.com/tanmayast9/RoamWise.git

# Navigate into the project
cd RoamWise

# Install dependencies
npm install

# Start the development server
npm run dev
```

### Validation

```bash
# Run lint checks
npm run lint

# Run tests
npm test

# Create production build
npm run build
```

## 🌱 Future Improvements

Potential areas for further development include:

- Expanding the curated location database.
- Integrating verified opening hours and venue information.
- Adding weather-aware walking recommendations.
- Improving accessibility information.
- Supporting synchronization across devices.
- Adding multilingual support.

## 👩‍💻 Project

**RoamWise** was developed as a project focused on improving how people discover and explore local places through a more organized walking experience.

**Developer:** [Tanmaya Tilavalli](https://github.com/tanmayast9)

**Repository:** https://github.com/tanmayast9/RoamWise

**Live Application:** https://roam-wise-kappa.vercel.app/

---

*Explore more. Plan better. Make every walk count.*
