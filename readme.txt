# 📊 AI Investment Research Agent

A multi-agent AI pipeline that analyses any publicly listed company and generates a full investment thesis — complete with bull/bear cases, risk flags, analyst scores, and an INVEST / PASS verdict.

---

## Overview

The app orchestrates **5 sequential AI agents**, each powered by Claude (claude-sonnet-4-6), to produce a structured investment decision report:

| Agent | Role |
|---|---|
| ⚡ Web Research | Recent news, products, market position, strategic moves |
| 📊 Financials | Revenue trends, margins, debt, cash, peer valuation |
| 🧠 Sentiment | Analyst consensus, institutional flows, retail & media mood |
| 🎯 Competition | Competitor mapping, moat strength, key threats |
| ⚖️ Decision Engine | Synthesises all outputs → INVEST / PASS + confidence % |

A live activity log streams each agent's progress in real time, and results are displayed as an interactive dashboard with animated score bars.

---

## How to Run

### Option A — Run directly in Claude.ai (no setup needed)

This project was built and runs entirely as a React artifact inside [claude.ai](https://claude.ai). Simply paste the `App.jsx` code into a Claude artifact and it runs instantly — no build step, no server.

The Anthropic API key is injected automatically by the Claude.ai sandbox environment.

### Option B — Run locally with Vite + React

**Prerequisites:** Node.js 18+

```bash
# 1. Create a Vite React project
npm create vite@latest investment-agent -- --template react
cd investment-agent

# 2. Replace src/App.jsx with the provided App.jsx

# 3. Set your Anthropic API key
#    Create a .env file:
echo "VITE_ANTHROPIC_API_KEY=sk-ant-your-key-here" > .env

# 4. Update the fetch call in App.jsx to include the key:
#    headers: {
#      "Content-Type": "application/json",
#      "x-api-key": import.meta.env.VITE_ANTHROPIC_API_KEY,
#      "anthropic-version": "2023-06-01",
#      "anthropic-dangerous-direct-browser-calls": "true"
#    }

# 5. Install and run
npm install
npm run dev
```

Open `http://localhost:5173` in your browser.

### Environment Variables

| Variable | Description |
|---|---|
| `VITE_ANTHROPIC_API_KEY` | Your Anthropic API key from console.anthropic.com |

> ⚠️ **Note:** Direct browser-to-API calls require the `anthropic-dangerous-direct-browser-calls` header. For production, route calls through a backend proxy to keep your key secure.

---

## How It Works — Architecture

```
User Input (company name)
        │
        ▼
┌───────────────┐
│  Web Research │  → 5 bullet points: news, products, market, financials, strategy
└───────┬───────┘
        ▼
┌───────────────┐
│  Financials   │  → 5 bullet points: revenue, margins, debt, cash, valuation
└───────┬───────┘
        ▼
┌───────────────┐
│  Sentiment    │  → 4 bullet points: analyst, institutional, retail, media
└───────┬───────┘
        ▼
┌───────────────┐
│  Competition  │  → 4 bullet points: rivals, advantages, threats, positioning
└───────┬───────┘
        ▼
┌────────────────────┐
│  Decision Engine   │  → JSON: verdict, confidence, summary, bull/bear/risks/scores
└────────────────────┘
        │
        ▼
  Dashboard UI
```

Each agent receives a tightly scoped **system instruction** and a **user prompt** that references the company name. The Decision Engine agent receives the concatenated outputs of all four prior agents and is constrained to return a single valid JSON object — no prose.

**State management** is handled entirely in React (`useState`, `useCallback`). A `safe()` wrapper around each agent call handles errors gracefully without crashing the pipeline.

---

## Key Decisions & Trade-offs

### Sequential vs Parallel agents
The agents run **sequentially** by design — each feeds into the next, and the Decision Engine depends on all prior outputs. Parallel execution would be faster but would require a backend orchestrator to collect results before synthesis. Given the browser-only constraint, sequential was the right call.

### Prompt engineering over tool calls
Rather than using Claude's tool-use / function-calling API, each agent is prompted to return structured plain text (bullet points) or JSON directly. This keeps the implementation simple and avoids additional round-trips for tool results. The trade-off: the model can occasionally deviate from format, which is why the Decision Engine has a JSON extraction fallback (`raw.match(/\{[\s\S]*\}/)`).

### No live market data
The agents rely entirely on Claude's training knowledge, not live APIs (Yahoo Finance, Bloomberg, etc.). This avoids API key complexity but means data may be months behind. With more time, integrating a financial data API (e.g. Financial Modeling Prep) would significantly improve accuracy.

### Claude.ai artifact sandbox
The entire app runs inside the Claude.ai artifact environment — no build tooling, no server, no deployment. This is ideal for rapid prototyping but limits persistence (no localStorage), file system access, and requires the API key to be injected by the sandbox.

### What was left out
- User authentication / saved reports
- Live stock price & chart integration
- PDF export of the report
- Parallel agent execution via a backend
- Historical comparison across multiple companies

---

## Example Runs

### NVIDIA
```
Verdict: INVEST · 87% confidence

Summary: NVIDIA dominates the AI accelerator market with its H100/H200 GPU line,
commanding >80% market share in data center AI compute. Strong revenue growth driven
by insatiable demand from hyperscalers, with robust margins and a deep software moat
via CUDA. Near-term valuation is stretched but justified by sustained AI capex cycles.

Bull Case:
↑ AI infrastructure spending continues to grow across cloud providers
↑ CUDA ecosystem creates multi-year software lock-in
↑ Expanding into automotive and robotics opens new TAMs

Bear Case:
↓ AMD and custom silicon (Google TPUs, AWS Trainium) are gaining ground
↓ Valuation at ~35x forward revenue prices in perfection
↓ Export restrictions to China reduce a significant revenue stream

Key Risks:
⚠ Regulatory risk around semiconductor exports
⚠ Cyclical downturn if AI capex slows faster than expected

Scores: Financials 9 | Management 9 | Market 10 | Moat 9 | Valuation 5
```

---

### Zomato
```
Verdict: INVEST · 71% confidence

Summary: Zomato has successfully transitioned from a loss-making food aggregator to
a profitable platform business with growing quick-commerce (Blinkit) optionality.
India's underpenetrated food delivery market provides a long runway, and the
Blinkit acquisition is proving to be a strong strategic move.

Bull Case:
↑ India's food delivery market is <5% penetrated — massive headroom
↑ Blinkit's quick-commerce revenue growing >100% YoY
↑ Hyperpure (B2B supply chain) adds a high-margin recurring revenue stream

Bear Case:
↓ Swiggy remains a formidable rival with deep pockets
↓ Unit economics in Tier 2/3 cities remain challenging
↓ Regulatory uncertainty around gig worker classification

Key Risks:
⚠ Profitability could reverse if competitive intensity reignites
⚠ Blinkit dark store expansion is capex-heavy

Scores: Financials 6 | Management 8 | Market 9 | Moat 6 | Valuation 6
```

---

### Reliance Industries
```
Verdict: INVEST · 76% confidence

Summary: Reliance is India's largest conglomerate with diversified exposure across
energy, telecom (Jio), and retail. The company's transition from a refining/petrochemical
business to a consumer-tech platform is well underway, with Jio and Reliance Retail
both commanding market-leading positions.

Bull Case:
↑ Jio is India's largest telecom with ARPU expansion potential
↑ New Energy (solar, green hydrogen) positions it for the energy transition
↑ Retail segment scaling rapidly with omnichannel strategy

Bear Case:
↓ Conglomerate structure creates valuation discount vs pure-play peers
↓ High capex requirements across multiple verticals
↓ Refining margins are cyclical and pressured

Key Risks:
⚠ Succession and governance concentration risk
⚠ Geopolitical exposure via energy imports

Scores: Financials 8 | Management 7 | Market 8 | Moat 8 | Valuation 7
```

---

## What I Would Improve With More Time

1. **Live data integration** — Connect to Financial Modeling Prep or Alpha Vantage for real-time financials, and a news API (NewsAPI, Perplexity) for actual recent headlines rather than relying on training data.

2. **Parallel agent execution** — Move orchestration to a lightweight backend (FastAPI or Next.js API routes) so all four research agents run concurrently, cutting total analysis time from ~30s to ~10s.

3. **Persistent report history** — Save past analyses to a database so users can compare a company across time or revisit old reports.

4. **PDF / shareable report export** — Generate a well-formatted PDF of the investment thesis for sharing with stakeholders.

5. **Source citations** — Have the Web Research agent return URLs alongside its bullet points, allowing users to verify claims.

6. **Confidence calibration** — Currently confidence is self-reported by the LLM. A better approach would be to compute it from structured sub-scores using a weighted formula.

7. **Watchlist & alerts** — Let users track companies and get re-analysed alerts when significant news breaks.

---

## Tech Stack

- **LLM:** Claude claude-sonnet-4-6 (Anthropic)
- **Frontend:** React 18 (hooks only, no external UI libraries)
- **Styling:** Inline styles (no Tailwind or CSS modules needed)
- **Runtime:** Claude.ai artifact sandbox / Vite for local dev
- **API:** Anthropic Messages API (`/v1/messages`)

---

## Disclaimer

This tool is for **educational and research purposes only**. It is not financial advice. Always consult a qualified financial advisor before making investment decisions. The AI outputs are based on training data and may not reflect current market conditions.
