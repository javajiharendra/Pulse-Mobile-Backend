# Pulse – Mobile & Backend Application

## Project Overview

Pulse is a simulated paid audio-call application built using React Native, Expo, TypeScript, Node.js, and Express.

Users can log in using mock OTP authentication, manage their wallet balance, add mock money, and make simulated paid calls with listener Asha.

## Technology Stack

- React Native
- Expo
- TypeScript
- Node.js
- Express.js
- REST APIs

## Features

- Mock OTP authentication
- Wallet balance management
- Mock wallet top-ups
- Listener listing
- Start and end calls
- ₹1 per started minute billing
- Periodic heartbeat requests
- Duplicate billing protection
- Automatic call termination when wallet balance is insufficient

## Project Structure

```text
Pulse/
├── mobile/
│   └── App.tsx
├── backend/
│   ├── src/
│   │   └── server.ts
│   └── package.json
├── README.md
└── NOTES.md
```

## Getting Started

### 1. Backend Setup

```bash
cd backend
npm install
npm run dev
```

The backend runs on port 4000.

### 2. Mobile Setup

Open another terminal:

```bash
cd mobile
npm install
```

Create a `.env` file inside the `mobile` directory:

```env
EXPO_PUBLIC_API_URL=http://YOUR_LAPTOP_IP:4000
```

Replace `YOUR_LAPTOP_IP` with your laptop's local Wi-Fi IPv4 address.

Start the Expo application:

```bash
npx expo start
```

Scan the QR code using Expo Go on your Android device.

Ensure your laptop and phone are connected to the same Wi-Fi network.

**Note:** Keep the `.env` file private. Do not commit it to GitHub.

## Test Account

- Phone: `+910000000001`
- The development OTP is returned by the backend.

## Billing Logic

- ₹1 is charged when a call starts.
- Each newly started minute costs another ₹1.
- Heartbeats track call duration.
- Duplicate heartbeats do not charge twice.
- Calls automatically end when the wallet cannot cover the next minute.

## Limitations

- Wallet and call data are stored in memory.
- Data resets when the backend restarts.
- OTP, payments, and calls are simulated.
- Real audio and payment integrations are not included.