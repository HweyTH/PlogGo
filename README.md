# PlogGo 🌱

**Make Earth Cleaner, One Step at a Time**

PlogGo is a mobile application that combines fitness tracking with environmental activism through "plogging" - picking up litter while jogging. The app uses AI-powered litter detection, real-time tracking, and gamification to encourage users to clean up their communities while staying active.

## 🚀 Features

- **AI-Powered Litter Detection**: YOLO-based models to identify and classify litter types
- **Real-Time Activity Tracking**: GPS tracking with step counting and route recording
- **Gamification System**: Points, badges, streaks, and leaderboards
- **Social Features**: Community challenges and leaderboards
- **Cross-Platform**: Built with React Native and Expo

## 🏗️ Architecture

### Frontend (React Native + Expo)
- **Screens**: Home, Tracking, Camera, Metrics, Social, Profile
- **Real-time tracking** with WebSocket integration
- **AI camera** for litter detection

### Backend Services
- **Express.js Server** (Node.js): Main API, authentication, user management
- **Flask Server** (Python): AI litter detection service
- **PostgreSQL**: Database with Prisma ORM
- **WebSocket**: Real-time communication

## 🛠️ Technology Stack

- **Frontend**: React Native, Expo, TypeScript
- **Backend**: Node.js/Express, Python/Flask
- **Database**: PostgreSQL with Prisma
- **AI/ML**: YOLO, ONNX, Ultralytics
- **Infrastructure**: AWS S3, Docker