<p align="center">
  <img src="TeamWithAgileBridge.jpg" alt="Team 9 Bit with Agile Bridge at Akademia Capstone Awards" width="550">
</p>


# Sowel As – Integrated Coffee Shop Management Ecosystem (Case Study)

🏆 **1st Place Winner** – Akademia 3rd-Year Capstone Awards (Sponsored by Agile Bridge)  
**Team:** 9 Bit (*"We go the extra bit."*)  
**My Role:** Project Coordinator, Requirements & Data Analyst, UI/Graphics Designer

---

## 1. The Business Problem
**Sowel As** operates across multiple Akademia campus locations (Jordan, Leriba, and the mobile Gerhard Street cart). Previously, daily operations relied on disconnected tools—Omni Accounts, standalone Yoco terminals, Excel spreadsheets, paper loyalty cards, and WhatsApp scheduling—causing:
* Double-entry payment errors between the POS and Yoco terminals.
* No real-time, recipe-based inventory tracking (e.g., coffee beans in grams, milk in millilitres).
* Manual enforcement of Akademia's strict **6-hour-per-week limit** for student baristas.

## 2. The Solution & Architecture
We designed and delivered a unified 5-part ecosystem backed by a **FastAPI** backend and **PostgreSQL** database:
* **Customer Web & Mobile App (React & Flutter):** Online ordering, Yoco payment integration, real-time order progress tracking (`33% -> 66% -> 100%`), digital QR loyalty rewards, and *"Gift a Coffee"*.
* **POS & Kitchen Display System (KDS):** Counter ordering connected directly to Yoco and a FIFO kitchen preparation screen.
* **Admin Dashboard & CappuGenie:** Multi-campus analytics, recipe-level inventory deductions, QR clock-in/out shift tracking, and **CappuGenie**—an AI natural-language analytics assistant restricted to read-only SQL views.

<p align="center">
  <img src="flyer-front.png" alt="Sowel As System Overview Flyer - Front" width="46%">
  &nbsp;&nbsp;
  <img src="flyer-back.png" alt="Sowel As System Overview Flyer - Back" width="46%">
</p>

## 3. My Contributions & Leadership
* **Agile/Scrum Coordination:** Led weekly stand-ups, managed task allocation via GitLab Issues, set early internal deadlines, and handled transparent scope/timeline communication with our clients and mentors when team availability shifted.
* **Requirements & System Modelling:** Co-authored 44 detailed Use Cases (best, worst, and alternative flows), sitemaps, and the relational database ERD.
* **UI/UX Design & Usability Testing:** Designed the visual identity and interfaces, then ran task-based usability testing with 4 real Sowel As baristas—identifying and fixing UI language consistency, alphabetical POS sorting, and low-stock warning clarity.
