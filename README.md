# Poverty-Ender

A comprehensive web application that helps individuals escape poverty by generating personalized, step-by-step action plans. The app collects information about income, skills, location, barriers, debts, job history, and mental health patterns to create a customized roadmap with real actions, scheduling, micro loans, job placements, skill training, mental support, and daily coaching.

## Features

- 📋 **Comprehensive Data Collection**: Multi-step form to gather income, skills, location, barriers, debts, job history, and mental health patterns
- 🎯 **Personalized Action Plans**: AI-generated step-by-step plans tailored to each individual's unique situation
- 💰 **Micro Loan Integration**: Guidance and resources for accessing micro loans
- 💼 **Job Placement Support**: Assistance with finding employment opportunities
- 📚 **Skill Training Programs**: Recommendations for skill development and training
- 🧠 **Mental Health Support**: Resources and connections for mental health services
- 👥 **Daily Coaching**: Progress tracking and daily accountability support
- 📊 **Progress Tracking**: Visual progress indicators and action item completion tracking
- ⚡ **Fast**: Powered by Vite for instant development and optimized builds
- 🎨 **Beautiful**: Styled with Tailwind CSS for a modern, responsive UI
- 🔧 **Type-Safe**: Written in TypeScript for better developer experience

## Getting Started

### Prerequisites

- Node.js (version 18 or higher)
- npm or yarn

### Installation

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm run dev
```

3. Open your browser and navigate to `http://localhost:5173`

### Available Scripts

- `npm run dev` - Start the development server
- `npm run build` - Build for production
- `npm run preview` - Preview the production build
- `npm run lint` - Run ESLint

## Project Structure

```
.
├── src/
│   ├── App.tsx                    # Main application component with routing logic
│   ├── main.tsx                   # Application entry point
│   ├── index.css                  # Global styles with Tailwind
│   ├── vite-env.d.ts              # Vite type definitions
│   ├── types.ts                   # TypeScript type definitions
│   ├── components/
│   │   ├── DataCollectionForm.tsx # Multi-step form for data collection
│   │   └── PlanDashboard.tsx     # Dashboard displaying the action plan
│   └── utils/
│       └── planGenerator.ts       # Algorithm to generate personalized plans
├── index.html                     # HTML template
├── package.json                   # Project dependencies
├── tsconfig.json                  # TypeScript configuration
├── vite.config.ts                 # Vite configuration
├── tailwind.config.js             # Tailwind CSS configuration
└── postcss.config.js              # PostCSS configuration
```

## Technologies Used

- **React 18** - UI library
- **Vite** - Build tool and dev server
- **TypeScript** - Type safety
- **Tailwind CSS** - Utility-first CSS framework

## License

MIT

