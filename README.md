# Bora Sozer

Final-year Computer Science with Artificial Intelligence student at the University of Brighton, on track for First Class Honours. Since 2023 I have also been building software for businesses as a freelance developer. I am looking for graduate software engineering and AI/ML roles from summer 2027.

## Recent work

Most of this is client work or an ongoing university project, so the code is private.

- **Sales and ERP data platform** (freelance, for a textile manufacturer). A Raspberry Pi on the company network syncs the ERP database (SQL Server) to Cloudflare Workers and D1. It holds about 186,000 invoices going back to 2017 and feeds the management dashboards and alerts.
- **AI fabric visualisation** (freelance, for a textile company). I compared three image-generation models on 72 scored renders, then built the multi-tenant web app, which is now in pilot.
- **Eatsalo** (final-year project). An AI nutrition tracker that estimates foods and nutrients from a meal photo. Supabase back end and TypeScript web app; the iOS app (Swift) is in progress.
- **Comsalo** (university group project, 85%). An AI interview platform built by a team of five, where I was the second-largest contributor. I wrote the Groq-to-Claude LLM fallback, the chat interview mode and the Stripe billing.

## Public repositories

- [Untangle](https://github.com/borasozer/uat-untangled): winner of Pfizer's AI Studio challenge "UAT Untangled" (solo entry, November 2026). Triage for user acceptance testing feedback: testers write reports in their own words, Claude analyses each one three times to give a confidence figure, and a UAT manager decides every suggestion before a ticket is created. Next.js, TypeScript, Supabase and the Claude API, on Vercel. [Live demo](https://uat-untangled.vercel.app) · [video walkthrough](https://youtu.be/jbAACIenUBQ)
- [Early detection of Alzheimer's disease](https://github.com/borasozer/alzheimer-early-detection-ml): ML pipeline in Python and scikit-learn on a synthetic dataset of 2,150 patients (SMOTE, 5-fold stratified GridSearchCV). The tuned Decision Tree reached 95.1% accuracy and 0.949 ROC AUC.
- [CookShare](https://github.com/borasozer/MyAndroidApp): Android recipe-sharing app in Java (MVVM, Retrofit, Supabase, Firebase Auth).
- [Student enrolment scheduler](https://github.com/borasozer/enrol-scheduler): Round Robin, Priority and multi-level feedback queue scheduling for student enrolment requests, in Java with Maven.

## Tech

- **Languages:** Python, TypeScript, JavaScript, Java, SQL, Swift
- **Web and cloud:** React, Next.js, Node.js, Hono, Cloudflare Workers, D1 and R2, Vercel, Supabase (PostgreSQL)
- **AI and data:** scikit-learn, pandas, NumPy, LLM APIs (Claude, OpenAI, Groq, Gemini)
- **Tools:** Git, GitHub Actions, Vitest, JUnit, Maven

## Contact

[LinkedIn](https://www.linkedin.com/in/borasozer) · [borasozer.com](https://borasozer.com)
