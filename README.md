# DuoTrack

**A private productivity, daily planner, and accountability platform — built for two friends.**

🔗 **Live app:** [planner-synced-9rzt.vercel.app](https://planner-synced-9rzt.vercel.app/)

## About

DuoTrack is a shared productivity space designed for two people to plan their days, track weekly goals, and keep each other accountable. Instead of managing tasks solo, DuoTrack turns daily planning into a shared habit — you and your accountability partner can see each other's progress, stay consistent, and build streaks together.

## Features

- 📅 **Daily Planner** — Organize and track your tasks for each day
- 🤝 **Two-Person Sync** — Real-time syncing between you and your accountability partner
- 📊 **Weekly Accountability** — Review progress and goals on a weekly basis
- 🔥 **Consistency Tracking** — Stay motivated by tracking streaks and habits over time
- 🔒 **Private** — Built for just the two of you, not a public social platform

## Tech Stack

- **Frontend:** React
- **Backend / Database:** Firebase (real-time data sync between users)
- **Deployment:** Vercel

## Getting Started

### Prerequisites

- Node.js (v18 or later recommended)
- npm or yarn
- A Firebase project (for authentication and real-time database)

### Installation

1. Clone the repository
   ```bash
   git clone https://github.com/MazidMasood/Duo-Task-planner.git
   cd Duo-Task-planner
   ```

2. Install dependencies
   ```bash
   npm install
   ```

3. Set up your Firebase configuration
   - Create a Firebase project at [console.firebase.google.com](https://console.firebase.google.com/)
   - Add your Firebase config keys to a `.env` file in the project root:
     ```
     VITE_FIREBASE_API_KEY=your_api_key
     VITE_FIREBASE_AUTH_DOMAIN=your_auth_domain
     VITE_FIREBASE_PROJECT_ID=your_project_id
     VITE_FIREBASE_STORAGE_BUCKET=your_storage_bucket
     VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
     VITE_FIREBASE_APP_ID=your_app_id
     ```

4. Run the development server
   ```bash
   npm run dev
   ```

5. Open [http://localhost:5173](http://localhost:5173) (or the port shown in your terminal) in your browser

## Deployment

This project is deployed on [Vercel](https://vercel.com/). Pushing to the `main` branch automatically triggers a new deployment.

## Contributing

This is a personal project built for private use between two accountability partners. Feel free to fork it and adapt it for your own accountability duo!

## License

This project is open source and available under the [MIT License](LICENSE).
