# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

This is a behavioral research study application for Easterseals that tracks button-click interactions in experimental sessions. The application logs session configurations, tracks user interactions with configurable buttons, and visualizes results through D3.js-powered graphs.

**Tech Stack:**
- Node.js with Express
- Pug templating engine
- SQLite3 database
- D3.js for data visualization
- Standard ESLint configuration

## Database Architecture

The application uses SQLite with two main tables:

### `session_configuration`
- **Primary Key:** `sessionId` (TEXT)
- **Fields:** `config` (JSON string)
- Stores complete session setup including button colors, shapes, reward parameters

### `session_event_log`
- **Foreign Key:** `sessionId` references `session_configuration`
- **Fields:** `event` (TEXT), `value` (JSON string), `timestamp` (DATETIME)
- Logs two event types:
  - `'start'`: Session initialization
  - `'click'`: Each button interaction with complete state snapshot
  - `'end'`: Session termination (time limit or point limit reached)

**Important:** Foreign key enforcement is enabled (`PRAGMA foreign_keys = ON`). All event logs must reference existing sessions.

## Core Workflows

Sessions have three distinct phases:

1. **Setup** (`/` → `/setup` POST): Create session configuration with unique ID
2. **Active Session** (`/session/:sessionId`): Real-time button interaction logging
3. **Analysis** (`/graphs` → `/graphs/:sessionId`): D3.js visualizations of session data

### Session Configuration Model

Sessions track:
- **Identity:** Unique `sessionId`
- **Duration:** Either time-based (seconds) or achievement-based (points)
- **Buttons:** Three buttons (left/middle/right) with shape (rectangle/square/circle) and color
- **Active Button:** Which button (left/middle/right) awards points
- **Rewards:** Points per award, clicks required per award, starting points
- **Continuation:** Whether session continues after limit reached

### Event Logging Strategy

Each click event captures:
```javascript
{
  total: number,           // Cumulative total clicks
  left: number,            // Left button clicks
  middle: number,          // Middle button clicks  
  right: number,           // Right button clicks
  buttonClicked: string,   // Which button was just clicked
  awardedPoints: number,   // Points awarded this click (0 if not award interval)
  pointsCounter: number,   // Current point total
  pointsEarnedFinal: number, // Final points (set when limit reached)
  limitReached: boolean    // Whether session limit has been reached
}
```

This cumulative snapshot approach enables time-series analysis without complex aggregations.

## Development Commands

### Start Development Server
```bash
npm run dev
```
Uses nodemon to watch `.js`, `.pug`, and `.json` files. Server runs on port 8001.

### Start Production Server
```bash
npm start
```
Runs without auto-reload.

### Linting
```bash
npx eslint .
```
Follows Standard JS style guide.

### Database Management

The SQLite database (`es.db`) is created automatically on first run. To reset:
```bash
Remove-Item es.db  # Windows PowerShell
rm es.db           # WSL/Linux
```
Tables will be recreated on next server start.

## Key Implementation Details

### Client-Side State Management

The session view (`views/session.pug`) maintains state entirely in the browser:
- No server state between requests (stateless)
- All counters and logic in embedded JavaScript
- Events posted to `/log-event` are fire-and-forget (errors logged to console only)

### Time vs Point Limits

Two mutually exclusive limit types:
- **`sessionLengthType: 'seconds'`**: JavaScript `setTimeout` ends session after duration
- **`sessionLengthType: 'points'`**: Click handler checks `pointsCounter >= sessionLength`

Both trigger `handleLimitReached()` which:
1. Sets `sessionInfo.limitReached = true`
2. Optionally disables buttons (if `!continueAfterLimit`)
3. Posts `'end'` event with final state

### Reward Interval Logic

Awards are granted every N clicks of the **active button only**:
```javascript
if (clickedButton === buttonActive) clickIntervalCounter++

if (clickIntervalCounter >= clicksNeeded) {
  clickIntervalCounter = 0  // Reset interval
  sessionInfo.pointsCounter += pointsAwarded
  // Check for point limit...
}
```

Clicks on inactive buttons increment totals but don't progress toward rewards.

## Data Visualization

The graphs page (`/graphs/:sessionId`) provides two D3.js scatter plots:

### Graph 1: Dual Y-Axis
- **Left Y-axis:** Individual button click counts (left/middle/right)
- **Right Y-axis:** Total click count
- **X-axis:** Time elapsed (seconds from session start)
- Color-coded by button clicked

### Graph 2: Simple Scatter
- **Y-axis:** Total clicks
- **X-axis:** Time elapsed
- Color-coded by button clicked

Both graphs calculate `timeElapsed` by:
```javascript
(clickTimestamp - sessionStartTimestamp) / 1000
```

## Development Patterns

### Adding New Session Parameters

1. Add form field to `views/setupForm.pug`
2. Field is automatically included in POST body (Express `urlencoded` middleware)
3. Stored as JSON in `session_configuration.config`
4. Parse in `views/session.pug` embedded script:
   ```javascript
   const newParam = config.newParam
   ```

### Adding New Event Types

1. Post to `/log-event` with custom `event` value
2. Query in `/graphs/:sessionId` endpoint (follow pattern of `startEvent`, `endEvent`)
3. Add to `responseData` object
4. Access in `sessionGraphs.pug` as `sessionData.yourEvent`

### Extending Visualizations

D3.js setup in `sessionGraphs.pug`:
- Uses D3 v7.8.5 from CDN
- Margin convention pattern (960x500 viewBox with margins)
- SVG removal on refresh (`svg.remove()`) prevents duplicates
- All data transformations in `updateCharts()` function

## Testing Considerations

Currently no automated tests. Manual testing workflow:

1. **Setup Phase:**
   - Create session with unique ID
   - Verify duplicate ID rejection (400 error)
   - Test both time and point limit types

2. **Active Session:**
   - Verify only active button awards points
   - Test reward intervals (e.g., every 3 clicks)
   - Confirm time-based sessions end automatically
   - Confirm point-based sessions end at exact limit
   - Test `continueAfterLimit` behavior

3. **Graphs:**
   - Verify time calculations are accurate
   - Check scatter plot rendering for edge cases (single click, no clicks)
   - Test session selector dropdown population

## Common Gotchas

- **Session IDs are case-sensitive** in SQLite by default
- **Foreign key violations:** Cannot log events for non-existent sessions
- **JSON parsing:** All `value` fields stored as strings, must parse in queries
- **Time zones:** All timestamps use ISO 8601 from `new Date().toISOString()`
- **Port conflicts:** Default port 8001; change in `app.js` if needed
- **Color values:** HTML color inputs default to hex format (`#00ff00`)

## File Organization

```
easterseals/
├── app.js                      # Express server, routes, database setup
├── package.json                # Dependencies and scripts
├── .eslintrc.json             # Standard JS linting config
├── views/
│   ├── setupForm.pug          # Session configuration form
│   ├── session.pug            # Active session with button interaction
│   └── sessionGraphs.pug      # D3.js visualization page
└── public/
    └── stylesheets/
        └── style.css          # Shared styles
```

## Future Enhancement Considerations

Based on TODOs in code:

- **Input validation** on `/setup` POST (currently raw body accepted)
- **Session state checks** to prevent event logging after session completion
- **Error handling** improvements for database operations
- **Testing framework** (suggested: Jest or Mocha)
- **Export functionality** for session data (CSV/JSON download)
