<p align="center"><img src="banner.png" alt="Esteban Añez Velarde: stablecoin apps, AI agents and data tools for finance and supply chain"></p>

## About me

I'm an MBA/MSBA student at the **University of Kansas** with undergraduate degrees in Finance and Business Analytics. I grew up in Santa Cruz, Bolivia, where people buy dollars from strangers on WhatsApp to protect their savings, and that shapes what I build: stablecoin apps, AI agents and data tools that make money safer and decisions clearer. I study analytics with a minor in supply chain, so lately I've also been building AI that analysts can actually check. I like starting from a problem I've seen up close, building something people can try, and learning from what breaks.

Recent work: **Yupana**, an AI analyst for purchasing and supplier data that shows the rows and SQL behind every number; **Testigo**, a Solana Seeker app that catches fake dollars and short payments in person to person deals; **Agent Tip Jar**, an AI agent that pays for APIs on Solana; and **SafeSend**, confirmation of payee for stablecoin payouts.

📍 Lawrence, KS · 🇧🇴 From Santa Cruz, Bolivia · 🗣️ Spanish, English, German · Open to summer 2027 internships

### Recognition

🥇 **1st place**, Franklin Templeton Crypto Research Competition, Long under $250M track (UBC 2026, UT Austin): our team's long thesis on Maple Finance (SYRUP), with $360M of vault flows rebuilt from raw onchain data and pitched live to judges  
🏆 **Winner**, Solana Challenge at UBC 2026: [Agent Tip Jar](https://github.com/EstebanAnez/agent-tip-jar), an AI agent with its own wallet that pays for APIs and tips people onchain  
🥇 **1st place**, KU AIO Analytics Competition · Midwest Blockathon · Kirkendall Ideation Challenge  
🥉 **3rd place**, KU Blockchain Institute Accelerator capstone (Dec 2026): [SafeSend Payee Check](https://github.com/EstebanAnez/safesend)  
🥉 **3rd place**, Techstars Startup Weekend KU: [Know Your Car](https://github.com/bhumikaguptaa/KYC), checks mechanic quotes against typical prices on an interactive 3D car  
🏆 **Best Poster**, Manhattan University Business Analytics Competition

### Featured projects

| Project | What it is | Built with |
|---|---|---|
| [**Yupana**](https://github.com/EstebanAnez/yupana) · [live](https://yupana.streamlit.app/?tour=1) | An AI analyst for purchasing and supplier data that checks the data before it answers. It catches duplicate suppliers and price errors in SAP style tables, traces which production orders are at risk and why, answers plain English questions with the rows and SQL behind every number, and hands off to a Google Sheet built on live formulas. With its metric definitions the same model went from 16% to 97% on a 31 question evaluation. Built for ForgeHacks (Dec 2026), with 1,089 tests. | Python, DuckDB, SQL, Streamlit, OpenAI API, sqlglot, Google Sheets API, Playwright, GitHub Actions |
| [**Testigo**](https://github.com/EstebanAnez/testigo) · [demo video](https://youtu.be/mo7wvjigmIk) · [APK](https://github.com/EstebanAnez/testigo/releases/latest) | A native Android app for the Solana Seeker that acts as a witness in person to person dollar deals. It checks an offer against a fair rate from live CoinGecko data, watches Solana for the payment, catches fake USDT and short payments, and anchors a receipt both sides sign. Built in four days for the Long Tail hackathon (CoinGecko × Superteam), Seeker track, with a signed release APK that runs on devnet and 361 automated tests. | React Native, Expo, Solana Kit, Seeker Connect, Mobile Wallet Adapter, Solana Pay, CoinGecko API, Hono, Vercel |
| [**Agent Tip Jar**](https://github.com/EstebanAnez/agent-tip-jar) · [live](https://estebananez.github.io/agent-tip-jar/) | An AI agent with a Solana wallet. It pays for APIs over HTTP 402 (x402), tips people from plain English requests and leaves an onchain receipt with a memo for every payment. Won the Solana Challenge at UBC 2026. | TypeScript, Solana Kit, x402, Claude Code, Solana MCP |
| [**SafeSend**](https://github.com/EstebanAnez/safesend) · [live](https://safesend-one.vercel.app/business) | Confirmation of Payee for stablecoin payouts. Payees prove they control their wallet with a free signature, address changes need the old key, and every payout row is checked for lookalike addresses before anything is sent. Our KU Blockchain Institute Accelerator capstone (3rd place) with [Ameya](https://github.com/ameya-d5); I led the build. Testnet prototype with 434 tests, browser accessibility checks and a frozen evaluation set. | Next.js, TypeScript, viem, wagmi, Base, EIP-712, Vitest, Playwright |
| [**Glassbox**](https://github.com/x20xCurtiZx21x/Glassbox) · [live](https://glassbox-bsan750.streamlit.app) | Machine learning toolbox that takes a spreadsheet to a decision you can defend: leakage and timing checks, four models compared with cross validation and tested once, explanations for any single prediction, and an action threshold set by what mistakes cost. Final project for BSAN 750 at KU, built with Ben, Mason and Chase. | Python, scikit-learn, pandas, Streamlit, pytest, GitHub Actions |
| [**Enterprise Data Management**](https://github.com/EstebanAnez/bsan726-enterprise-data-management) · [blog series](https://estebananez.github.io/Esteban-Anez---Portfolio-Website/writing.html) | Four part data engineering series with code: a SQL audit that caught a GenAI join double counting $5,400, an Oracle star schema warehouse reconciled to the source row for row, Spark SQL over 155,465 FAA wildlife strike reports, and a Neo4j trade graph compared with the same question in SQL. BSAN 726 at KU. | Oracle SQL, Spark SQL, PySpark, Neo4j, Cypher, dimensional modeling |
| [**Snippet**](https://github.com/EstebanAnez/snippet) · [live](https://snippet-gamma.vercel.app) · [demo video](https://www.youtube.com/watch?v=BNFDRMR4Yuw) | A marketplace to license short stream and podcast clips. One passkey tap, with no gas, pays every creator in the clip in USDC, split in a single transaction on Arc in about a second. Built with Riya Kesavan and Aditya Kulkarni for the UBC 2026 hackathon at UT Austin. | Solidity, Foundry, Next.js, Circle Modular Wallets, QuickNode Streams, ElevenLabs, Supabase |
| [**Know Your Car**](https://github.com/bhumikaguptaa/KYC) · [live](https://kyc-hazel.vercel.app) | Helps young drivers check a mechanic's quote on an interactive 3D car. It flags lines above typical Honda Civic prices and shows which jobs they can do themselves. 3rd place at Techstars Startup Weekend KU. | Next.js, React Three Fiber, TypeScript, Vitest |
| [**EquityIQ**](https://github.com/EstebanAnez/EquityIQ) · [live](https://equityiq.streamlit.app) | AI equity research agent that answers stock questions with live market data, news sentiment and analyst style reasoning. | Python, LangChain, OpenAI, FAISS, Streamlit |
| [**Scout**](https://github.com/EstebanAnez/Scout) | AI business analyst that writes its own SQL over 540K retail transactions to answer revenue, expense and profit questions. | Python, LangChain, SQLite, FAISS |
| [**Homeward**](https://github.com/EstebanAnez/homeward) · [live](https://estebananez.github.io/homeward/) | Plans the first 72 hours after a hospital discharge for family caregivers. Built for KU's Digital Health Venture Challenge. | HTML, CSS, JavaScript |

### Toolkit

**Code and data:** Python · SQL · DuckDB · R · TypeScript · React Native · Next.js · pandas · scikit-learn · Streamlit  
**AI:** LangChain · LangGraph · OpenAI API · FAISS · RAG · Claude Code  
**Blockchain:** Solana · Solana Pay · Mobile Wallet Adapter · Solidity · viem · USDC · x402  
**Analytics, supply chain and finance:** Power BI · Tableau · Excel · Google Sheets · SAP S/4HANA · Microsoft Dynamics AX · Bloomberg Terminal

### Connect

[Portfolio](https://estebananez.github.io/Esteban-Anez---Portfolio-Website/) · [LinkedIn](https://www.linkedin.com/in/esteban-anez) · [X](https://x.com/EstebanAnezV) · estebana.velarde@gmail.com
