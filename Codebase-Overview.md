# MODAQ Codebase Overview

MODAQ is a quizbowl game moderation application built with React, TypeScript, and MobX. This document describes the codebase structure and how components work together.

## Application Structure

The main application code is in the `src/` directory:

```
src/
├── components/         # React UI components
│   ├── dialogs/        # Modal dialogs for game setup and export
│   ├── cycleItems/     # Components for displaying game events
│   └── ...             # Individual UI components
├── contexts/           # React context providers
├── state/              # Application state and business logic
│   ├── GameFormats.ts  # Predefined quizbowl formats (ACF, mACF, etc.)
│   ├── GameState.ts    # Core game state management
│   ├── UIState.ts      # UI navigation and interaction state
│   └── ...             # Additional state classes
├── parser/             # Reads packet into objects
├── qbj/                # Quiz Bowl Schema (QBJ) import/export
├── sheets/             # Google Sheets integration
└── tests/              # Unit and integration tests
```

## Component Hierarchy

The application renders through a hierarchical component structure starting from the root:

```
ModaqControl (src/components/ModaqControl.tsx)
├── GameBar (src/components/GameBar.tsx)
│   ├── CommandBar (Fluent UI menu bar)
│   └── Submenus (New Game, Options, Export, etc.)
├── QuestionViewer (src/components/QuestionViewer.tsx)
│   ├── TossupQuestion (src/components/TossupQuestion.tsx)
│   │   ├── FormattedText (formats text with italics, bold, etc. without risking HTML-injection)
│   │   ├── QuestionWord (individual clickable words)
│   │   └── CancelButton (throw out question)
│   └── BonusQuestion (src/components/BonusQuestion.tsx)
│       ├── BonusQuestionPart (src/components/BonusQuestionPart.tsx)
│       └── CancelButton
├── EventViewer (src/components/EventViewer.tsx)
│   └── CycleItem components (src/components/cycleItems/)
├── Scoreboard (src/components/Scoreboard.tsx)
└── ModalDialogContainer (src/components/ModalDialogContainer.tsx)
    └── Various dialogs (NewGameDialog, ExportDialog, etc.)
```

## Key Components

### ModaqControl

Root component ([`src/components/ModaqControl.tsx`](https://github.com/alopezlago/MODAQ/tree/master/src/components/ModaqControl.tsx)) that initializes the application:

- Sets up MobX state stores
- Configures global keyboard shortcuts
- Manages local storage persistence
- Renders the main application layout

### GameBar

Top menu bar ([`src/components/GameBar.tsx`](https://github.com/alopezlago/MODAQ/tree/master/src/components/GameBar.tsx)) providing access to:

- New game creation (manual, sheets, QBJ import)
- Game options (format changes, font settings)
- Actions (add players, protests, substitutions)
- Export functionality

### QuestionViewer

Main content area ([`src/components/QuestionViewer.tsx`](https://github.com/alopezlago/MODAQ/tree/master/src/components/QuestionViewer.tsx)) displaying:

- Current tossup or bonus question text
- Clickable words for buzz scoring
- Bonus part checkboxes/dropdowns
- Question throw-out buttons

### BuzzMenu

Contextual menu ([`src/components/BuzzMenu.tsx`](https://github.com/alopezlago/MODAQ/tree/master/src/components/BuzzMenu.tsx)) that appears when clicking question words:

- Organized by team and player
- Shows Correct/Wrong/Protest options
- Updates game state with scoring decisions

### EventViewer

Right sidebar ([`src/components/EventViewer.tsx`](https://github.com/alopezlago/MODAQ/tree/master/src/components/EventViewer.tsx)) showing:

- Chronological list of game events, ordered by cycle (question) number
- Clickable events for undo/removal
- Game history and protest details

## State Management

MODAQ uses MobX for reactive state management with three main state classes:

### GameState

Core game logic ([`src/state/GameState.ts`](https://github.com/alopezlago/MODAQ/tree/master/src/state/GameState.ts)):

- Manages teams, players, and scores
- Handles question packets and cycles
- Processes scoring calculations
- Tracks game events and protests
- All of this state is persisted in local storage to allow for recovery

### UIState

User interface state ([`src/state/UIState.ts`](https://github.com/alopezlago/MODAQ/tree/master/src/state/UIState.ts)):

- Current cycle and word selection
- Dialog visibility and navigation
- View preferences (clock, event log, etc.)
- Pending operations and user interactions
- Most of this state is not persisted in local storage

### DialogState

Modal dialog management ([`src/state/DialogState.ts`](https://github.com/alopezlago/MODAQ/tree/master/src/state/DialogState.ts)):

- Tracks which dialogs are open
- Manages dialog-specific state
- Handles dialog show/hide operations

## How Components Connect

### Data Flow Chain

1. **User Input** → Component event handlers (e.g., button clicks, word selection)
2. **Component Actions** → Call state methods (e.g., `appState.game.scoreTossup()`)
3. **State Updates** → MobX observables change, triggering re-renders
4. **UI Updates** → Observer components automatically update display

### Context Sharing

Components access shared state through React Context:

```typescript
const appState = useContext(StateContext)  // Access GameState, UIState, etc.
```

### Event Handling

User interactions flow through defined paths:

- Keyboard shortcuts → `ModaqControl` global handlers → State actions
- UI clicks → Component handlers → State mutations → Automatic re-renders
- Dialog interactions → Dialog state changes → UI updates

## Integration Points

### Question Parsing

- `src/parser/` translates the JSON files `Yet Another Packet Parser` produces to a `PacketState` object
- `GameState.loadPacket()` integrates parsed questions into game cycles
- `QuestionViewer` displays formatted question text

### External Services

- `src/qbj/` handles QBJ schema import/export for tournament data
- `src/sheets/` manages Google Sheets integration for score reporting
- `src/demo/` provides a sample application for using MODAQ. This is what https://www.quizbowlreader.com/demo.html uses.

### Persistence

- `ModaqControl` initializes local storage persistence
- Game state automatically saves/loads across browser sessions
- Export functions generate various outputs
  - The raw game state can be saved to a JSON file, which includes the packet. This lets the user keep one file to import a game
  - A QBJ file, which can be imported into tools like Yellowfruit
  - UCDS Sheets, given the URL for the room's sheet and the round number
  - TJ Sheets, given the URL for the room's sheet and the round number
- MODAQ was explicitly designed to have no server dependencies, outside of optional Google Sheets integration. This means that it can be run locally without internet access

## Build and Runtime

### Entry Point

- `index.html` loads the application
- `index.ts` initializes React and renders `ModaqControl`
- Vite handles bundling and development server
- when using it as a library, use `<ModaqControl>` to host the page.

### Runtime Flow

1. Application loads → `ModaqControl` initializes state
2. User creates game → Dialogs collect setup data → `GameState` created
3. Questions load → Parser processes files → Cycles generated
4. Gameplay begins → Word clicks → Buzz menus → Scoring updates
5. Game progresses → Cycle navigation → Score calculations → UI updates
6. Export requested → Format-specific generators → File downloads