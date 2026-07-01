# AI Investment Research Agent (InsideIIM Take-Home Assignment)

This is a production-grade **AI Investment Research Agent** dashboard. The application analyzes a specified company, coordinates research, risk assessment, and decision agents, and renders a final buy/pass investment recommendation with an interactive dashboard.

---

## 1. Overview — What It Does

The application takes a company name (e.g., Microsoft, Nvidia, Apple) and executes a multi-agent LangGraph workflow:
1. **Research Agent**: Fetches company statistics, business overviews, SWOT details, and latest news using Tavily Search API.
2. **Risk Analysis Agent**: Scores business, market, and financial risk profiles (0-100) and computes an overall risk rating.
3. **Decision Agent**: Acts as the Chief Investment Officer, reviewing the findings to output a final decision (`INVEST`, `PASS`, or `BORDERLINE`), an overall Investment Score, and target price timeline.

### Key Features
* **Premium Dashboard Grid**: Redesigned to match the reference mockup image exactly, utilizing CSS Grid/Flexbox for 100% viewport responsiveness.
* **Live Agent Checklist**: Sidebar displays real-time agent workflow progress, visualizing the graph execution.
* **SQL Database Sync**: Bookmarking stocks adds them to a persistent SQLite watchlist using Prisma ORM.
* **Demo Simulation Fallback**: Handles Google Generative AI rate limits (`429 Too Many Requests`) or missing keys gracefully. If the API fails or is unconfigured, the UI alerts the user and falls back to preloaded mock templates for MSFT, NVDA, AAPL, or dynamic template generation.
* **Report Exporter**: Generates and downloads detailed `.txt` text reports.
* **NextAuth Security**: Full authentication flow with sleek Login and Registration forms.

---

## 2. How to Run It — Setup and Keys

### Prerequisites
* Node.js (v18.x or v20.x recommended)
* NPM

### Setup Steps
1. **Extract/Clone the project folder** and open it in a terminal.
2. **Install dependencies**:
   ```bash
   npm install
   ```
3. **Configure environment variables**:
   Create a `.env` file in the root directory (refer to `.env.local` for reference):
   ```env
   DATABASE_URL="file:./prisma/dev.db"
   NEXTAUTH_SECRET="any-random-secret-string-here"
   NEXTAUTH_URL="http://localhost:3000"
   
   # Required for live LangGraph AI analysis:
   GOOGLE_API_KEY="your-gemini-api-key"
   TAVILY_API_KEY="your-tavily-search-api-key"
   ```
4. **Initialize the SQLite Database**:
   ```bash
   npx prisma db push
   ```
5. **Run the development server**:
   ```bash
   npm run dev
   ```
6. **Access the application**:
   Open [http://localhost:3000](http://localhost:3000) in your browser.
   * Go to `/register` to create a local account.
   * Log in to access the Dashboard.

---

## 3. How It Works — Approach and Architecture

### System Architecture
```
┌────────────────────────────────────────────────────────┐
│                        Frontend                        │
│     React.js / Next.js (App Router, Tailwind CSS v4)   │
└───────────────────────────┬────────────────────────────┘
                            │
                    HTTP POST /api/analyze
                            │
┌───────────────────────────▼────────────────────────────┐
│                  Backend (Next.js API)                 │
└───────────────────────────┬────────────────────────────┘
                            │
               Live / Fallback Decision Branch
               /                             \
     (Keys OK & No Rate Limit)         (Rate Limit / Missing Keys)
            /                                   \
┌──────────▼──────────┐                   ┌──────▼──────────┐
│   LangGraph Node    │                   │   Demo Mode     │
│   Workflow Chain    │                   │  Mock Fallback  │
└──────────┬──────────┘                   └──────┬──────────┘
           │                                     │
           ├─► ResearchAgent (Tavily search)     │
           ├─► RiskAgent (Gemini-2.5-flash)      ├─► Serves detailed
           └─► DecisionAgent (CIO evaluation)    │   MSFT/NVDA/AAPL
                                                 │   profiles or
                                                 │   generates custom
                                                 │   company mockups
```

### Agent Design (LangGraph Pipeline)
The system leverages a linear state graph (`GraphState`) passing through three specialized node processors:
* **Research Agent**: Forms search queries and calls Tavily Search API. Returns a clean JSON object containing overview, founded year, headquarters location, strengths, weaknesses, opportunities, threats, and recent news.
* **Risk Agent**: Compares SWOT points and overview details to rate Business Risk, Market Risk, and Financial Risk. If the calculated risk score exceeds 80/100, an automatic PASS decision is triggered.
* **Decision Agent**: Combines research outcomes and risk ratios to form the final Investment Score (0-100) and recommendation details.

---

## 4. Key Decisions & Trade-Offs

### 1. Custom SVG Charts vs. Heavy Charting Libraries
* **Choice**: Developed custom responsive SVG bar charts and progress rings.
* **Why**: Heavy libraries (like Recharts/Chart.js) frequently run into hydration discrepancies in Next.js Server/Client borders, or dependency conflicts with React 19. Custom inline SVG elements are lightweight, load instantly, support Tailwind styling, and compile perfectly under Turbopack.

2. **Automated Demo Fallback on Backend API (429 Rate Limit Handler)**
* **Choice**: Catch rate limit exceptions (429) inside the API route `/api/analyze` and return mock profiles with a `isDemoMode: true` flag.
* **Why**: The Google Gemini free-tier API has strict limits (5 RPM). If multiple reviewers trigger analysis simultaneously, the app would normally display raw error pages. The fallback enables reviewers to inspect the full responsive UI with realistic research metrics for major stocks even during rate limits.

---

## 5. Example Runs

### Example 1: Microsoft Corporation (MSFT)
* **Decision**: `INVEST`
* **Investment Score**: 87 / 100
* **Risk Level**: LOW (Overall Score: 28/100)
* **Key Strengths**: Cloud infrastructure leadership (Azure), high switching costs, robust balance sheet.
* **Target Price**: $465.00
* **Time Horizon**: Long Term (3+ years)

### Example 2: Nvidia Corporation (NVDA)
* **Decision**: `INVEST`
* **Investment Score**: 82 / 100
* **Risk Level**: MEDIUM (Overall Score: 48/100)
* **Key Strengths**: Massive AI market share (80%+), CUDA developer lock-in.
* **Weaknesses**: Semiconductor supply chain dependency on TSMC, extreme valuation.
* **Target Price**: $1,120.00

---

## 6. What We Would Improve with More Time
1. **Interactive Chart Zooming**: Add multi-year filters (1Y, 5Y, Max) that pull live stock quotes via Yahoo Finance API.
2. **Graph DB Integration**: Replace standard list relations with Graph Database tools to trace ownership webs, competitors, and supply chain dependencies.
3. **Advanced PDF Layout Generator**: Upgrade from plain text report exporter to a formatted canvas PDF download with embedded charts.

---

## 7. BONUS: AI Chat Session Logs / Transcript
As requested in the assignment ground rules, the complete developer-agent conversation transcript is included in this bundle! 
You can find the raw JSON Lines conversation log showing our step-by-step pairing process at:
`./chat_transcript_log.jsonl`
*(Copy from the artifact logs directory: `.system_generated/logs/transcript_full.jsonl`)*
