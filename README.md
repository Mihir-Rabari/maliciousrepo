# Todo App

A simple todo application built with React and Node.js/Express.

## Features

- Add new todos
- Mark todos as complete/incomplete
- Delete todos
- Responsive design

## Prerequisites

- Node.js (v14 or later)
- npm (v6 or later)

## Getting Started

### 1. Install Dependencies

First, install the server dependencies:

```bash
npm install
```

Then, install the client dependencies:

```bash
cd client
npm install
cd ..
```

### 2. Start the Application

To start both the server and client in development mode, run:

```bash
npm run dev
```

This will start:
- Backend server on http://localhost:5000
- Frontend development server on http://localhost:3000

### 3. Access the Application

Open your browser and navigate to:
http://localhost:3000

## Available Scripts

- `npm start` - Start the production server
- `npm run server` - Start the development server with nodemon
- `npm run client` - Start the React development server
- `npm run dev` - Start both server and client in development mode

## Project Structure

```
/
├── client/                 # React frontend
│   ├── public/            # Static files
│   └── src/               # React components and logic
│       ├── App.js         # Main App component
│       └── App.css        # Main styles
├── server/                # Node.js/Express backend
│   └── index.js           # Server entry point
├── package.json           # Project configuration
└── README.md              # This file
```

## License

MIT
