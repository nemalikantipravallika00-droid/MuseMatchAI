# MuseMatch AI

A creative collaboration platform that matches musicians, artists, and filmmakers based on their "Creative DNA" — a unique fingerprint derived from their influences, style tags, and working habits.

## Features

- **Creative DNA Profile**: AI-generated personality traits based on your creative style and influences
- **Smart Matching**: Find collaborators whose creative DNA resonates with yours
- **Compatibility Analysis**: Detailed breakdown of why two creators are a good match
- **Idea Generation**: AI-powered collaboration concepts tailored to your creative pairing
- **Project Workspace**: Manage collaborations with task tracking and shared notes
- **Discover & Save**: Browse creators and bookmark potential collaborators

## Tech Stack

- **React 18** - UI framework
- **Vite** - Build tool and dev server
- **Lucide React** - Icon library
- **CSS-in-JS** - Styled components approach

## Getting Started

### Prerequisites

- Node.js 16+ 
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd MuseMatchAI
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

The app will open automatically at `http://localhost:3000`

### Build for Production

```bash
npm run build
```

The optimized files will be in the `dist/` directory.

### Preview Production Build

```bash
npm run preview
```

## Project Structure

```
MuseMatchAI/
├── index.html          # HTML entry point
├── package.json        # Dependencies and scripts
├── vite.config.js      # Vite configuration
├── .gitignore         # Git ignore rules
├── README.md          # Project documentation
└── src/
    ├── main.jsx        # React entry point
    └── App.jsx         # Main application component
```

## Usage

1. **Sign Up**: Create an account and complete the onboarding process
2. **Generate DNA**: The system analyzes your influences and style to create your Creative DNA
3. **Discover**: Browse creators and see compatibility scores
4. **Analyze**: Get detailed breakdowns of potential matches
5. **Collaborate**: Start projects with AI-generated concepts and manage them in the workspace

## Features in Detail

### Creative DNA
The app analyzes 8 trait dimensions:
- Experimental ↔ Traditional
- Minimalist ↔ Maximalist  
- Narrative ↔ Abstract
- Analog ↔ Digital
- Collaborative ↔ Solitary
- Bold ↔ Subtle
- Lyrical ↔ Structural
- Nocturnal ↔ Diurnal

### Compatibility Scoring
- 80%+ = Strong resonance
- 60-79% = Solid overlap with productive gaps
- <60% = Wide-gap match for creative friction

### Collaboration Workspace
- Stage-based project tracking (Proposed → Active → In Review → Complete)
- Task management with completion tracking
- Shared notes for collaboration partners

## Customization

### Styling
The app uses CSS custom properties defined in the `CSS` constant in `App.jsx`. You can modify the color scheme and design tokens there.

### Creator Data
Mock creator data is defined in the `RAW_CREATORS` array. You can add or modify creators to customize the pool.

### Trait System
The `TRAITS` array defines the creative dimensions used for DNA matching. You can add or modify traits as needed.

## Development

### Adding New Features
The main application logic is in `src/App.jsx`. Key sections:
- Component definitions (Landing, SignUp, Discover, etc.)
- Helper functions (compatScore, makeDNA, etc.)
- State management in the root App component

### Available Scripts
- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build

## License

This is a prototype project for demonstration purposes.

## Contributing

This is a prototype and not currently accepting external contributions.

## Support

For issues or questions about this prototype, please contact the development team.
