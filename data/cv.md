<!--
  Machine-readable CV for Behzat Bilgin Erdem.
  Facts come only from data/experiences.txt. Keep this file, resume.json, and
  source/sections/en/*.tex plus source/sections/tr/*.tex in sync when a role changes.
  Plain text, single column, standard section names, full URLs, and
  "Mon YYYY - Mon YYYY" dates are what parsers and AI retrieval expect.
-->

# Behzat Bilgin Erdem

Software Engineer — frontend-heavy web and mobile, 5+ years

- Email: bbilgin.erdem@gmail.com
- Phone: +90 545 932 4879
- Website: https://behzatbilginerdem.com
- LinkedIn: https://www.linkedin.com/in/bbilginerdem
- GitHub: https://github.com/bbilginerdem

## Summary

Frontend-heavy software engineer with 5+ years building web and mobile products in React, Next.js, TypeScript, and React Native. Recent work spans dashboards and secure authentication flows, a FastAPI-backed product, Web3 interfaces, and containerized full-stack apps with GraphQL and Docker. Works across the stack with Node.js, Django, Strapi, and PostgreSQL, deploys on AWS, Azure, and Vercel, and is grounded in a physics and scientific-computing background.

## Skills

- Languages: JavaScript, TypeScript, Python, SQL, Java, R, Matlab
- Front-end: React, Next.js, React Native, Redux, Expo, Angular
- UI and animation: HTML5, CSS, Tailwind CSS, Styled Components, jQuery, GSAP
- Back-end: Node.js, Django, FastAPI, Strapi, GraphQL, REST APIs, PostgreSQL, Oracle DB, Spring Boot
- DevOps and testing: Git, Docker, Docker Compose, Jest, AWS, Azure, Vercel
- Mobile tooling: Expo Router, Zustand, MMKV, Reanimated, Gesture Handler, react-native-svg, React Native Testing Library, Maestro, GitHub Actions, EAS Build
- Also used: Ethers.js, Wagmi, Web3 interfaces, Context API, Admin.js, Arduino, Bluetooth, Figma, Google Analytics, SEO, Core Web Vitals, mobile-first design, data visualization

## Experience

### Freelance Software Developer (mobile and web) — Freelance — Ankara, Turkey — Feb 2022 - Present

- Built and maintain the VervaFit physiotherapy exercise app and the Keta mobile app in React Native and Expo, plus the Keta web platform.
- Earlier freelance projects: Final Compendium and Ex-xport (React Native and Expo mobile apps) and Waste-Age (Next.js platform). Details under Projects.

### Software Developer — NexArb — Munich, Germany (remote) — Nov 2023 - Sep 2024

- Architected two web applications end to end, including secure authentication flows and dashboards for 500+ concurrent users.
- Integrated a FastAPI backend, diagnosed and resolved 12 critical API bottlenecks, and reduced latency by 35%.

### Frontend Developer — FirstBatch — Denver, USA (remote) — Nov 2022 - Apr 2023

- Built a responsive landing page and core platform with Next.js and Tailwind CSS. User conversion rose 18%.
- Integrated Ethers.js and Wagmi for decentralized identity, used by 5k+ active wallets.
- Built data-fetching with GraphQL, cutting redundant API calls by 60% and page load time by 450ms.
- Worked with designers to turn decentralized protocols into accessible interfaces. Onboarding completion rose 25%.

### Frontend and Mobile Developer, Co-founder — Partylee — Istanbul, Turkey (remote) — Feb 2022 - Nov 2022

- Launched the MVP with React and AWS. 2,500 unique visitors in the first month.
- Led the React Native frontend for a cross-platform mobile app. Beta rating 4.7 stars.
- Ran market analysis and user research on 4 target segments and changed product features from that research. Project scope grew 30%.

### Frontend Developer — Kivi Video — Ankara, Turkey — Aug 2021 - Feb 2022

- Built a Chrome extension with jQuery that raised user engagement 20% by putting core features in the browser workflow.
- Built modular components with React and Django so the UI stayed consistent across 3 platforms, and shortened design-to-production time.
- Joined strategy sessions that contributed to a 15% increase in lead generation.

### Graduate Research Assistant — Research and Application Center for Space and Accelerator Technologies — Ankara, Turkey — Mar 2021 - Aug 2021

- Administered databases and wrote Arduino programs to automate hardware control. System uptime reached 99.9%.
- Connected mobile apps to hardware with React Native and Bluetooth so 12 specialized devices could be managed remotely.
- Designed data flow between embedded systems and mobile apps for real-time monitoring with sub-100ms latency.

### Junior Frontend Developer — Cubicl — Ankara, Turkey — Jul 2020 - Mar 2021

- Moved from intern to full-time in 4 months and owned 5 critical Angular modules.
- Replaced heavy third-party libraries with custom Angular and CSS, cutting bundle size by 150KB.
- Influenced dependency-management decisions on the technical roadmap. Technical debt fell 20%.

### Software Developer Intern — Volthread — Ankara, Turkey — Feb 2020 - Jul 2020

- Wrote backend services in Java and Spring Boot with Oracle DB, processing 10,000+ transactions a day.
- Set up unit tests that reached 85% code coverage.
- Earned three Oracle certifications.

## Projects

### VervaFit — physiotherapy exercise mobile app (freelance, pre-release) — Ankara, Turkey — Nov 2026 - Present

Stack: React Native, Expo, Expo Router, TypeScript, Zustand, MMKV, Reanimated, Gesture Handler, react-native-svg, Jest, React Native Testing Library, Maestro, GitHub Actions, EAS Build.

- Built an offline-first, account-free app: a 49-region SVG body map with pinch and double-tap zoom, a red-flag safety check, a three-day exercise plan, a timed player with sound and haptic cues, and a pain and adherence report exported as PDF.
- Turkish-first with full English; health data stays on the device in MMKV.
- Local reminders with notification actions and validated deep links into the player.
- Unit-tested the program engine, scoring, schedules, and report aggregation as pure functions; added React Native Testing Library, architecture, and accessibility tests and Maestro end-to-end flows.
- Set up GitHub Actions CI (typecheck, lint, tests, unused-code checks, expo-doctor) and a workflow that triggers EAS preview builds.
- Cut the Android JavaScript bundle from 3,883 KB to 3,357 KB through a bundle audit.
- Fixed an Android-only bug that hid the body map's back view.

### Keta mobile app — React Native port of the Keta Akademi platform (freelance) — Ankara, Turkey — Feb 2026 - Present

Stack: React Native, Expo, Expo Router, TypeScript, Zustand, Reanimated, Tailwind CSS (Uniwind), React Native Reusables, Strapi API.

- Ported every user-facing page of the Keta Next.js web app to native screens on the same Strapi API: courses, topics, practice exams with reports, private lessons, sign-in and sign-up.
- One codebase for Android, iOS, and web.

### Brand Management — brand and digital operations — Ankara, Turkey — Jan 2026 - May 2026

- Directed social media management, digital marketing, and video editing to elevate brand presence.
- Developed the company landing page and administered day-to-day online store operations.

### Keta — full-stack headless CMS — Ankara, Turkey — Jan 2025 - Present

Stack: Next.js, Strapi, PostgreSQL, Docker. URL: https://ketaakademi.com

- Built a full-stack web platform using a Next.js frontend and Strapi headless CMS to manage dynamic content for ketaakademi.com.
- Containerized Next.js, Strapi, and PostgreSQL using Docker and Docker Compose.
- Structured complex relational data models, automated content workflows, and optimized PostgreSQL queries for the API.

### VideoAI — ElevenLabs clone — Ankara, Turkey — Nov 2024 - Feb 2025

Stack: React, Tailwind CSS, Node.js, Python.

- Developed an AI-powered video and voice dashboard with seamless model integration and responsive UI in React and Tailwind CSS.
- Implemented comprehensive form handling with drag-and-drop file uploads, ensuring safe and reliable transfer of multi-gigabyte files to the server.
- Optimized performance, improved UI/UX designs, and refined backend processing workflows in Node.js and Python.

### Ankara Lindy Hop — web platform — Ankara, Turkey — Aug 2024 - Present

Stack: Next.js, GSAP, Vercel, SEO, Google Analytics. URL: https://ankaralindyhop.org

- Built a community platform for a swing-dance organization, featuring interactive GSAP animations.
- Implemented mobile-first layouts with targeted Core Web Vitals optimization and SEO enhancements.
- Managed automated deployments on Vercel and leveraged Google Analytics to guide UI/UX improvements.

### Social Media Manager — content and editorial management — Ankara, Turkey — Mar 2024 - Aug 2024

- Produced and edited high-engagement video content and designed publication cover artwork.
- Managed social media accounts and assisted in editorial preparation and book editing.

### Community Manager — community organization — Ankara, Turkey — Feb 2024 - Present

- Managed social media presence and Instagram community engagement, including video editing for digital channels.
- Directed event planning and on-site organization, coordinating with venues, DJs, and speakers.
- Fostered community relations and established protocols to ensure a safe, inclusive event environment.

### Final Compendium — cross-platform mobile app — Ankara, Turkey — Mar 2023 - Oct 2023

Stack: React Native, Expo, Styled Components, Context API.

- Built a cross-platform mobile application for iOS and Android using React Native and Expo.
- Managed global state architecture using the Context API and crafted modular UI components with Styled Components.
- Tuned performance and responsiveness across varying screen sizes and operating system versions.

### Waste-Age — corporate sustainability platform — Ankara, Turkey — May 2022 - Nov 2022

Stack: Next.js, Tailwind CSS, Node.js.

- Built responsive landing and authentication workflows for B2B users analyzing industrial waste metrics.
- Developed data visualization interfaces to display corporate waste profiles effectively.
- Built a Node.js backend to handle data processing and secure authentication flows.

### Ex-xport — mobile app and admin dashboard — Ankara, Turkey — Feb 2022 - Dec 2022

Stack: React Native, Expo, Figma, Admin.js.

- Implemented design specifications from Figma into a cross-platform mobile app using React Native and Expo.
- Configured and deployed an administrative back office using Admin.js for data entry, user administration, and system monitoring.

## Education

### Master of Science in Scientific Computing (incomplete) — Middle East Technical University — Ankara, Turkey

- Machine learning models and statistical analysis in R and Matlab.
- Numerical solvers for finite element methods, with attention to data structures and memory for large matrix operations.
- Coursework connecting mathematical models to working code.

### Bachelor of Science in Physics — Middle East Technical University — Ankara, Turkey

- Computational physics: simulations and numerical models in Python and Matlab, including differential equations.
- Data visualization and analysis pipelines for experimental datasets.
- Turned physical problems into computational algorithms.
