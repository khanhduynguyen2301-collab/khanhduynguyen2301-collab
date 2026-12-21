<h2 align="center">Khanh Duy Nguyen</h2>
<p align="center">
  <b>I build ML systems that report only what the evidence supports.</b><br>
  CS &amp; Data Science @ University of Calgary · Honours · Co-op<br>
  🔎 Looking for a <b>software / ML engineering internship, May–Aug 2027</b>
</p>
<p align="center">
  <a href="https://www.linkedin.com/in/khanh-duy-nguyen-46793428b">LinkedIn</a> ·
  <a href="mailto:khanhduy.nguyen2301@gmail.com">Email</a> ·
  <a href="https://stockforecastrisk.onrender.com/docs">Live API</a> ·
  <a href="https://solar-ai-chi.vercel.app">Live demo</a>
</p>

---

### 📈 StockForecastRisk — volatility &amp; tail-risk engine for the S&amp;P 500

- Forecasts volatility and VaR / CVaR for **497 stocks** from **1.9M+ rows** (2010–2026), served by a **live FastAPI service** and a Streamlit dashboard.
- **~15% lower error than a persistence baseline in every walk-forward fold.**
- I also tried predicting price direction with boosted trees, an LSTM and a ranking model. **None beat a naive baseline**, so the engine refuses to predict direction instead of shipping a signal that isn't real.
- Naive VaR breached its 5% target **~14% of the time in 2020 and 2022**. Volatility-filtered historical simulation brought the pooled rate to **~5.8%**, and the remaining crisis-year gap is disclosed in every API response.

`Python` `XGBoost` `FastAPI` `Streamlit` `Docker` `pytest` · [Code](https://github.com/khanhduynguyen2301-collab/StockForecastRisk) · [Try the API](https://stockforecastrisk.onrender.com/docs)

---

### ☀️ Solar Farm AI — multi-agent panel control (IEEE SAS Industry Hackathon)

- Led a team of 3. I built the models, optimizer, agents and backend: agents propose a panel tilt each hour, and a **deterministic safety agent has the final say**.
- A PyTorch LSTM picked the best simulated tilt in **96% of daylight hours** in a held-out year, versus 76% for XGBoost. Net energy rose **~4.5%** over a fixed panel row (simulated).
- After the event, I added the inference API, a **Java Spring Boot control service**, Docker and CI. The repo now runs **1,000+ tests**.

`PyTorch` `FastAPI` `Spring Boot` `PostgreSQL` `Next.js` `Cloud Run` · [Code](https://github.com/khanhduynguyen2301-collab/solar-ai) · [Live demo](https://solar-ai-chi.vercel.app)

---

### 🛠️ What I'm working on

- **FinTech Calgary**: Software Developer &amp; AI Engineer on an AI negotiation agent. Backend, API design, and a reinforcement-learning bargaining strategy.
- **CloudMargin AI**: a cloud-cost anomaly detector that explains the likely cause before anyone acts on it.

### 💡 Lessons that changed how I build

- **A negative result is still a result.** Reporting that direction prediction failed made StockForecastRisk more credible, not less.
- **Check the simulator before trusting the agent.** An RL agent that repeated one move 89% of the time was exploiting a flaw in the simulator, not learning to negotiate.
- **The model only proposes; deterministic code decides.** Safety rules belong outside the model.

### 🧰 Tech Stack
 
**Languages**<br>
<img src="https://img.shields.io/badge/PYTHON-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/JAVA-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java"> <img src="https://img.shields.io/badge/TYPESCRIPT-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"> <img src="https://img.shields.io/badge/JAVASCRIPT-323330?style=for-the-badge&logo=javascript&logoColor=F7DF1E" alt="JavaScript"> <img src="https://img.shields.io/badge/SQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="SQL"> <img src="https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black" alt="C">
 
**Backend &amp; Data**<br>
<img src="https://img.shields.io/badge/FASTAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI"> <img src="https://img.shields.io/badge/SPRING_BOOT-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot"> <img src="https://img.shields.io/badge/NEXT.JS-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js"> <img src="https://img.shields.io/badge/POSTGRESQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL"> <img src="https://img.shields.io/badge/SUPABASE-3ECF8E?style=for-the-badge&logo=supabase&logoColor=black" alt="Supabase"> <img src="https://img.shields.io/badge/BIGQUERY-669DF6?style=for-the-badge&logo=googlebigquery&logoColor=white" alt="BigQuery">
 
**ML &amp; Analysis**<br>
<img src="https://img.shields.io/badge/PYTORCH-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch"> <img src="https://img.shields.io/badge/XGBOOST-1A6FB5?style=for-the-badge" alt="XGBoost"> <img src="https://img.shields.io/badge/SCIKIT--LEARN-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikit-learn"> <img src="https://img.shields.io/badge/PANDAS-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas"> <img src="https://img.shields.io/badge/NUMPY-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy"> <img src="https://img.shields.io/badge/STREAMLIT-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit">
 
**DevOps &amp; Testing**<br>
<img src="https://img.shields.io/badge/DOCKER-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"> <img src="https://img.shields.io/badge/GITHUB_ACTIONS-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions"> <img src="https://img.shields.io/badge/GOOGLE_CLOUD-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white" alt="Google Cloud"> <img src="https://img.shields.io/badge/GIT-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git"> <img src="https://img.shields.io/badge/PYTEST-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="pytest"> <img src="https://img.shields.io/badge/JUNIT-25A162?style=for-the-badge&logo=junit5&logoColor=white" alt="JUnit">
