# WareHouseAi — Complete Project Overview

## 1. Project Summary

**WareHouseAi** is a full-stack, monorepo web application that simulates autonomous warehouse robot navigation using **Reinforcement Learning**. It allows users to train a Q-Learning or SARSA agent to navigate a dynamic grid environment in real time, visualize its learning process, and compare algorithm performance—all through an interactive browser-based dashboard.

> **Problem Being Solved:** Logistics companies need to optimize route planning for autonomous warehouse robots in dynamic environments where the map changes in real time.

---

## 2. Tech Stack

| Layer | Technology | Version |
|---|---|---|
| **Frontend Framework** | React | 18.2 |
| **Build Tool** | Vite | 6.1 |
| **Styling** | TailwindCSS + Custom CSS tokens | 3.4 |
| **UI Components** | Radix UI (shadcn/ui) | Various |
| **Charting** | Recharts | 2.15 |
| **Icons** | Lucide React | 0.475 |
| **Routing** | React Router DOM | 6.26 |
| **State/Data** | TanStack React Query | 5.84 |
| **Backend** | Node.js + Express | 5.2 |
| **Monorepo Tooling** | Concurrently + cross-env | — |
| **Fonts** | Inter (sans-serif) + JetBrains Mono | Google Fonts |

---

## 3. Project Structure

```
WareHouseAi/
├── package.json                  # Root monorepo orchestrator
├── README.md                     # Setup & compatibility guide
├── PROJECT_OVERVIEW.md           # This file
│
├── backend/
│   ├── package.json              # Express dependencies
│   └── server.js                 # Health-check API (port 4000)
│
└── frontend/
    ├── package.json              # React + all frontend deps
    ├── vite.config.js            # Vite config (port 5180)
    ├── tailwind.config.js        # Tailwind theme + design tokens
    ├── index.html                # HTML entry point
    │
    └── src/
        ├── main.jsx              # React DOM render entry
        ├── App.jsx               # Router + Auth + QueryClient providers
        ├── index.css             # Global styles, CSS vars, scrollbar, animations
        │
        ├── pages/
        │   └── Home.jsx          # Main dashboard page (entire app UI)
        │
        ├── lib/
        │   ├── AuthContext.jsx   # Mock auth provider (local mode)
        │   ├── PageNotFound.jsx  # 404 page
        │   ├── query-client.js   # TanStack Query instance
        │   ├── utils.js          # Tailwind merge utility
        │   └── rl/               # ★ CORE RL ENGINE
        │       ├── environment.js  # Grid-world warehouse environments
        │       ├── agents.js       # Q-Learning & SARSA algorithms
        │       └── trainer.js      # Training loop & metrics tracking
        │
        ├── components/
        │   ├── ProtectedRoute.jsx
        │   ├── ui/               # 49 shadcn/ui primitives (Button, Slider, Tabs, etc.)
        │   └── rl/               # ★ RL VISUALIZATION COMPONENTS
        │       ├── GridWorld.jsx          # Animated grid simulator
        │       ├── ControlPanel.jsx       # Hyperparameter controls
        │       ├── MetricsDashboard.jsx   # Live stats dashboard
        │       ├── QTableVisualizer.jsx   # Q-value heatmap
        │       ├── TrainingCharts.jsx     # Reward/steps/success/epsilon charts
        │       ├── ComparisonPanel.jsx    # Q-Learning vs SARSA comparison
        │       └── AlgorithmInfo.jsx      # MDP & algorithm reference docs
        │
        ├── hooks/
        │   └── use-mobile.jsx    # Mobile detection hook
        │
        └── utils/
            └── index.ts          # General utilities
```

---

## 4. How to Run

```bash
# 1. Install all dependencies (root + backend + frontend)
npm run install:all

# 2. Start both servers simultaneously
npm start
```

| Service | URL |
|---|---|
| Frontend UI | http://localhost:5180 |
| Backend API | http://localhost:4000 |

> **Requirements:** Node.js >= 18.11, npm >= 9.0

---

## 5. Architecture Overview

The RL engine runs **entirely in the browser** (JavaScript). The backend is a lightweight Express server providing a health-check endpoint. All computation — training, Q-table updates, environment simulation — happens client-side for real-time interactivity.

```
┌──────────────────────────────────────────────────────────────────┐
│                        User Browser                              │
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │              React SPA (Vite, Port 5180)                   │  │
│  │                                                            │  │
│  │  ┌──────────────────────┐  ┌────────────────────────────┐  │  │
│  │  │    Home.jsx           │  │   RL Engine (lib/rl/)      │  │  │
│  │  │    (Main Dashboard)   │──│                            │  │  │
│  │  │                       │  │  ├── environment.js        │  │  │
│  │  │  ┌─────────────────┐  │  │  │   (Grid-World MDP)     │  │  │
│  │  │  │ RL Visualizations│  │  │  ├── agents.js            │  │  │
│  │  │  │ (components/rl/) │  │  │  │   (Q-Learning & SARSA) │  │  │
│  │  │  │                  │  │  │  └── trainer.js            │  │  │
│  │  │  │ • GridWorld      │  │  │      (Training Loop)      │  │  │
│  │  │  │ • QTableViz      │  │  └────────────────────────────┘  │  │
│  │  │  │ • TrainingCharts │  │                                  │  │
│  │  │  │ • ComparisonPanel│  │                                  │  │
│  │  │  │ • AlgorithmInfo  │  │                                  │  │
│  │  │  │ • ControlPanel   │  │                                  │  │
│  │  │  │ • MetricsDash    │  │                                  │  │
│  │  │  └─────────────────┘  │                                  │  │
│  │  └──────────────────────┘                                   │  │
│  └────────────────────────────────────────────────────────────┘  │
│                              │                                    │
│                              ▼                                    │
│              ┌──────────────────────────┐                        │
│              │  Express Backend          │                        │
│              │  (Port 4000)              │                        │
│              │  GET /api/health           │                        │
│              └──────────────────────────┘                        │
└──────────────────────────────────────────────────────────────────┘
```

---

## 6. Core RL Engine — Detailed Breakdown

### 6.1 Environment (environment.js)

**File:** `frontend/src/lib/rl/environment.js` | **Lines:** 262

Implements a configurable **grid-world MDP** (Markov Decision Process):

**Cell Types:**
| Code | Type | Description |
|---|---|---|
| 0 | EMPTY | Walkable cell |
| 1 | WALL | Impassable barrier (warehouse shelf) |
| 2 | GOAL | Target destination |
| 3 | START | Agent spawn point |
| 4 | DYNAMIC_OBS | Moving obstacle |

**Action Space:**
| Code | Action | Delta (row, col) |
|---|---|---|
| 0 | UP | (-1, 0) |
| 1 | DOWN | (+1, 0) |
| 2 | LEFT | (0, -1) |
| 3 | RIGHT | (0, +1) |

**State Representation:**
- `state = row × gridSize + col` (flattened index)
- Example: 8×8 grid → 64 states (0 to 63)

**Reward Structure:**
| Event | Reward |
|---|---|
| Reach goal | +10.0 |
| Step penalty | -0.1 |
| Hit wall / boundary | -1.0 |
| Hit dynamic obstacle | -2.0 |
| Revisit a cell | -0.3 |
| Exceed max steps | -1.0 |

**Dynamic Features:**
- Dynamic obstacles move randomly every 5 steps via `moveDynamicObstacles()`
- FrozenLake mode: 20% chance of perpendicular slip (slippery floors)
- Max steps = `gridSize² × 3` to prevent infinite loops
- Deterministic wall placement using Mulberry32 seeded PRNG

**Three Environment Presets:**

| Preset | Grid | Wall Density | Dynamic Obstacles | Slippery |
|---|---|---|---|---|
| Warehouse | 8×8 | 12% (shelves) | ~2 moving | No |
| FrozenLake-v1 | 4×4 | 15% (holes) | None | Yes (20%) |
| MiniGrid | 10×10 | 5% (sparse) | ~1 moving | No |

---

### 6.2 Agents (agents.js)

**File:** `frontend/src/lib/rl/agents.js` | **Lines:** 93

Implements two tabular RL algorithms:

#### Q-Learning (Off-Policy)
```
Q(s,a) ← Q(s,a) + α[r + γ·max_a' Q(s',a') − Q(s,a)]
```
- Uses the **Bellman Optimality Equation**
- Updates with the **maximum** Q-value of the next state
- Learns the optimal policy independent of the exploration strategy
- Can overestimate values but converges faster

#### SARSA (On-Policy)
```
Q(s,a) ← Q(s,a) + α[r + γ·Q(s',a') − Q(s,a)]
```
- Uses the **Bellman Expectation Equation**
- Updates with the Q-value of the **actual next action taken**
- More conservative, safer near penalties
- Learns the exploratory policy it's currently following

#### ε-Greedy Action Selection
- With probability **ε**: choose a random action (explore)
- With probability **1−ε**: choose the best known action (exploit)
- Ensures the agent doesn't get stuck in local optima

#### Supporting Functions

| Function | Purpose |
|---|---|
| `createQTable(numStates)` | Initializes Q-table with Float64Array zeros for each state |
| `selectAction(qTable, state, ε)` | ε-greedy action selection (explore vs exploit) |
| `greedyAction(qTable, state)` | Returns argmax action (pure exploitation) |
| `extractPolicy(qTable)` | Derives deterministic policy from Q-table |
| `getStateValue(qTable, state)` | Returns max Q-value for a state (V(s) approximation) |
| `qTableMagnitude(qTable)` | Sum of absolute Q-values (convergence tracking) |
| `cloneQTable(qTable)` | Deep copy for React state immutability |

---

### 6.3 Trainer (trainer.js)

**File:** `frontend/src/lib/rl/trainer.js` | **Lines:** 147

Orchestrates the training loop with full metrics collection.

**Configurable Hyperparameters:**

| Parameter | Default | Range | Description |
|---|---|---|---|
| α (alpha) | 0.15 | 0.01 – 1.0 | Learning rate |
| γ (gamma) | 0.95 | 0.1 – 1.0 | Discount factor |
| ε (epsilon) | 1.0 | 0.01 – 1.0 | Initial exploration rate |
| εDecay | 0.995 | 0.9 – 0.999 | Multiplicative ε decay per episode |
| αDecay | 1.0 | — | Multiplicative α decay per episode |
| numEpisodes | 500 | 50 – 2000 | Total training episodes |

**Metrics Tracked Per Episode:**

| Metric | Use |
|---|---|
| `rewards[]` | Total reward per episode → reward curve |
| `steps[]` | Steps to termination → efficiency tracking |
| `successes[]` | Binary goal reached → success rate |
| `epsilons[]` | Current ε → exploration decay visualization |
| `avgTdErrors[]` | Mean TD error → convergence indicator |
| `qMagnitudes[]` | Sum of |Q| → Q-table growth tracking |
| `cumulativeSuccessRate[]` | Running success % → convergence threshold |

**Training Modes:**
- **Animated Mode:** `runEpisode()` returns step-by-step data for real-time grid animation
- **Fast Mode:** `runBatch(trainer, 50)` runs 50 episodes per frame with `requestAnimationFrame`

---

## 7. Visualization Components — Detailed Breakdown

### 7.1 GridWorld (GridWorld.jsx)

**File:** `frontend/src/components/rl/GridWorld.jsx` | **Lines:** 128

Interactive animated grid simulator showing the agent learning in real time.

**Features:**
- 🤖 Agent with pulsing cyan glow animation
- 🎯 Goal marker
- ⚡ Dynamic obstacles (orange)
- █ Walls/shelves (slate)
- Toggle overlays: Policy arrows (↑↓←→), Q-value numbers, path trail
- Color-coded Q-values: green = positive, red = negative, opacity = magnitude
- Responsive grid sizing (6×6 to 12×12)
- Legend showing all cell types

---

### 7.2 ControlPanel (ControlPanel.jsx)

**File:** `frontend/src/components/rl/ControlPanel.jsx` | **Lines:** 249

Sidebar with full parameter control:

- **Environment Preset** dropdown (Warehouse / FrozenLake / MiniGrid)
- **Algorithm** selector (Q-Learning / SARSA)
- **Grid Size** selector (6×6, 8×8, 10×10, 12×12)
- **6 Sliders:** α, γ, ε, ε-decay, episodes, animation speed
- **3 Toggles:** Show Policy Arrows, Show Q-Values, Show Path Trail
- **Control Buttons:** Start/Pause, Reset, Fast Train (No Animation)
- **Progress bar** with episode counter (`current / total`)

---

### 7.3 MetricsDashboard (MetricsDashboard.jsx)

**File:** `frontend/src/components/rl/MetricsDashboard.jsx` | **Lines:** 78

Live stats panel with 4 stat cards:

| Stat | Icon | Description |
|---|---|---|
| Episode | 🧠 | Current training episode number |
| Avg Reward (20) | 📈 | Moving average of last 20 episode rewards |
| Last Steps | 👣 | Steps taken in most recent episode |
| Success Rate | 🎯 | Cumulative % of episodes reaching the goal |

Also shows: current algorithm badge, ε value, TD error, last reward.

---

### 7.4 QTableVisualizer (QTableVisualizer.jsx)

**File:** `frontend/src/components/rl/QTableVisualizer.jsx` | **Lines:** 133

Q-value heatmap with interactive drill-down:

- Grid of cells colored by max Q-value (green = positive, red = negative)
- HSL-based dynamic coloring with normalized intensities
- **Click any cell** to inspect all 4 Q-values (Up, Down, Left, Right)
- Highlights the best action with a primary color border
- Shows state ID and (row, col) coordinates
- Color scale legend (Low → High)

---

### 7.5 TrainingCharts (TrainingCharts.jsx)

**File:** `frontend/src/components/rl/TrainingCharts.jsx` | **Lines:** 238

Four Recharts visualizations in a 2×2 grid:

| Chart | Type | Description |
|---|---|---|
| **Reward per Episode** | AreaChart | Raw rewards + 20-episode moving average |
| **Steps per Episode** | AreaChart | Raw steps + smoothed trend (lower = better) |
| **Cumulative Success Rate** | LineChart | % of episodes reaching goal over time |
| **Exploration Rate (ε)** | LineChart | Epsilon decay curve over training |

All charts support **comparison overlay** (two algorithms on the same chart).

**Automated Performance Analysis** panel provides:
- Convergence episode detection (when success rate hits 90%)
- Reward variance / stability calculation
- Primary vs comparison algorithm speed and consistency analysis

---

### 7.6 ComparisonPanel (ComparisonPanel.jsx)

**File:** `frontend/src/components/rl/ComparisonPanel.jsx` | **Lines:** 147

Q-Learning vs SARSA convergence comparison:

- One-click **"Run Comparison"** button trains the alternate algorithm
- Runs in background batches (50 episodes per tick)
- Overlays both algorithms' curves on the same TrainingCharts
- Color-coded badges: Primary (cyan) vs Comparison (orange)
- **Summary cards** showing side-by-side:
  - Avg Reward (last 50 episodes)
  - Avg Steps (last 50 episodes)
  - Final Success Rate
  - Total Episodes trained

---

### 7.7 AlgorithmInfo (AlgorithmInfo.jsx)

**File:** `frontend/src/components/rl/AlgorithmInfo.jsx` | **Lines:** 107

Reference documentation panel covering:

| Section | Content |
|---|---|
| **MDP Formulation** | States (S), Actions (A), Transition function, Reward structure, γ |
| **Q-Learning** | Bellman Optimality Equation formula + off-policy explanation |
| **SARSA** | Bellman Expectation Equation formula + on-policy explanation |
| **Key Differences** | Side-by-side Q-Learning vs SARSA comparison table |
| **ε-Greedy Exploration** | How exploration/exploitation balance works |
| **Reward Curve Analysis** | How to interpret convergence from the charts |

---

## 8. UI / Design System

### Color Palette (Dark Theme)
| Token | HSL Value | Usage |
|---|---|---|
| `--background` | 222 47% 6% | Page background (deep navy) |
| `--card` | 222 47% 9% | Card surfaces |
| `--primary` | 187 85% 53% | Cyan — agent, primary actions |
| `--accent` | 142 70% 45% | Green — goal, success indicators |
| `--chart-3` | 25 95% 53% | Orange — SARSA, dynamic obstacles |
| `--chart-4` | 262 83% 58% | Purple — success rate charts |
| `--chart-5` | 340 75% 55% | Pink — epsilon decay charts |
| `--destructive` | 0 72% 51% | Red — negative Q-values, errors |

### Fonts
- **Sans-serif:** Inter (headings, body text)
- **Monospace:** JetBrains Mono (values, equations, stats, badges)

### Animations
- `pulse-glow`: Agent cell pulsing cyan shadow (1.2s infinite ease-in-out)
- `animate-spin`: Loading spinner rotation
- `animate-pulse`: Live indicator dot
- All grid cells have smooth transitions (200ms duration)
- Custom scrollbar styling matching the dark theme

---

## 9. Data Flow

```
User Interaction Flow:
═══════════════════════

1. USER sets hyperparameters via ControlPanel
      │
      ▼
2. USER clicks "Start" or "Fast Train"
      │
      ▼
3. Home.jsx creates a Trainer object
      │  createTrainer(config) → { env, qTable, metrics }
      │
      ▼
4. Training Loop runs (every {speed}ms or via requestAnimationFrame)
      │
      │  For each episode:
      │  ┌─────────────────────────────────────────────┐
      │  │  a) resetEnv() → agent back to start        │
      │  │  b) Loop until done:                         │
      │  │     - selectAction() with ε-greedy           │
      │  │     - step(env, action) → reward, nextState  │
      │  │     - moveDynamicObstacles() every 5 steps   │
      │  │     - qLearningUpdate() or sarsaUpdate()     │
      │  │  c) Decay ε and α                            │
      │  │  d) Record all metrics                       │
      │  └─────────────────────────────────────────────┘
      │
      ▼
5. React state updates trigger re-renders:
      │
      ├──→ GridWorld        (animated agent position + grid)
      ├──→ MetricsDashboard (live stats)
      ├──→ QTableVisualizer (heatmap updates)
      └──→ TrainingCharts   (reward/steps/success curves)

6. USER clicks "Run Comparison" in ComparisonPanel
      │
      ▼
7. A second Trainer runs the alternate algorithm
      │
      ▼
8. Both sets of metrics overlay on the same charts
```

---

## 10. Complete File Inventory

### Root (2 files)
| File | Size | Purpose |
|---|---|---|
| package.json | 476 B | Monorepo scripts: `install:all`, `start` (concurrently) |
| README.md | 1,978 B | Setup guide, Windows compatibility notes |

### Backend (2 source files)
| File | Size | Purpose |
|---|---|---|
| package.json | 348 B | Dependencies: express 5.2, cors, dotenv |
| server.js | 515 B | Express server with `GET /api/health` endpoint |

### Frontend — RL Engine (3 files, ~14 KB total)
| File | Lines | Size | Purpose |
|---|---|---|---|
| environment.js | 262 | 7,253 B | Grid-world MDP: cells, actions, rewards, dynamic obstacles, slippery floors |
| agents.js | 93 | 2,660 B | Q-Learning & SARSA update rules, ε-greedy, policy extraction |
| trainer.js | 147 | 4,165 B | Training loop, metrics collection, batch execution |

### Frontend — RL Visualization Components (7 files, ~45 KB total)
| File | Lines | Size | Purpose |
|---|---|---|---|
| GridWorld.jsx | 128 | 5,688 B | Animated grid simulator with agent, walls, obstacles, policy arrows |
| ControlPanel.jsx | 249 | 9,753 B | Hyperparameter sliders, environment presets, training controls |
| MetricsDashboard.jsx | 78 | 2,950 B | Live episode stats (reward, steps, success rate, TD error) |
| QTableVisualizer.jsx | 133 | 4,995 B | Interactive Q-value heatmap with cell drill-down |
| TrainingCharts.jsx | 238 | 10,522 B | 4 Recharts plots: reward, steps, success rate, epsilon |
| ComparisonPanel.jsx | 147 | 5,571 B | Q-Learning vs SARSA side-by-side comparison runner |
| AlgorithmInfo.jsx | 107 | 5,426 B | MDP formulation, Bellman equations, algorithm reference |

### Frontend — App Infrastructure (6 key files)
| File | Lines | Size | Purpose |
|---|---|---|---|
| Home.jsx | 312 | 11,574 B | Main page: layout, state management, training orchestration |
| App.jsx | 45 | 1,277 B | Router, AuthProvider, QueryClientProvider |
| main.jsx | 9 | 189 B | React DOM entry |
| index.css | 114 | 3,103 B | Design tokens, dark theme, scrollbar, agent glow animation |
| AuthContext.jsx | 74 | 1,864 B | Mock auth provider (local mode) |
| vite.config.js | 20 | 392 B | Vite configuration (port 5180, @ path alias) |

### Frontend — UI Primitives
- **49 shadcn/ui components** including: Button, Slider, Select, Switch, Tabs, Badge, Card, Toast, Dialog, Tooltip, Chart, and more.

---

## 11. Team Members

| USN | Name | Role |
|---|---|---|
| 1VI23CS127 | Hasini Santhosh | Problem Statement |
| 1VI24CS401 | Chandan N | Objective |
| 1VI24CS402 | Charulatha C | Datasets |
| 1VI24CS406 | Nandan T | Techniques |

---

## 12. Key Highlights

1. **Client-Side RL Engine** — All training runs in the browser; no Python or GPU needed
2. **Real-Time Animation** — Watch the agent explore and learn step by step
3. **3 Environment Presets** — Warehouse (dynamic), FrozenLake (slippery), MiniGrid (sparse)
4. **Interactive Q-Table** — Click any cell to inspect all 4 directional Q-values
5. **Automated Analysis** — System detects convergence episodes and stability metrics
6. **One-Click Comparison** — Instantly compare Q-Learning vs SARSA on identical environments
7. **Full Parameter Control** — 6 tunable hyperparameters + 3 visualization toggles
8. **Modern UI** — Dark theme, glassmorphism cards, micro-animations, responsive layout
