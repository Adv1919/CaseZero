# ▧ CaseZero: AI-Powered Cyber-Noir Investigation Terminal 

**[Live Demo / Terminal Access]** | **[Video Evidence Log]**

> **STATUS:** CLASSIFIED. 
> **ACCESS LEVEL:** FORENSIC INVESTIGATOR.
> **MISSION:** Solve procedurally generated murder mysteries inside a live AI-driven simulation.

**CaseZero** is an immersive, cyber-noir narrative investigation game packaged inside a sleek, futuristic terminal interface. Instead of a static visual novel or a simple AI chat wrapper, CaseZero acts as a dynamic forensic engine. It generates unique, gritty murder mysteries with structured evidence, alibis, and suspects, requiring players to interrogate suspects live to uncover the hidden killer.

---

## 🖥️ SYSTEM ARCHITECTURE (Tech Stack)

* **Frontend (The Cinematic Shell):** Built with **Next.js (React)** and **Tailwind CSS**. Designed to mimic a classified government terminal featuring dark aesthetics, CRT scanlines, responsive bento grids, surveillance-feed UI, and **Lucide Icons**.
* **Backend (The Game Engine):** Powered by **Python (FastAPI)**. Acts as the brain of the operation, handling stateless JWT authentication, enforcing game rules, managing state, and brokering secure AI communications.
* **Database (The Memory Bank):** **SQLAlchemy** with **SQLite**. Securely stores user profiles, procedurally generated case files, suspect data, alibis, and evidence logs.
* **AI Integration:** **OpenAI (GPT-4o-mini)**. Uses strict **Structured Outputs (Pydantic schemas)** to guarantee that every dynamically generated case fits the exact relational database structure without breaking the game loop.

---

## 📂 OPERATIONAL PHASES (The Game Loop)

### PHASE 1: Procedural Case Generation
Upon initializing a new investigation, the FastAPI backend sends a highly structured prompt to the AI. The system generates a custom, gritty murder mystery—including a unique title, background lore, physical evidence, and a suspect list where exactly *one* entity is secretly flagged as the guilty party in the database.

### PHASE 2: Briefing & Evidence Log
Investigators land on the Active Case dashboard to review the incident report and scan the evidence log. Hidden clues must be uncovered through interactive puzzles and decryption minigames linked to the physical evidence.

### PHASE 3: Suspect Surveillance Grid
The Suspects tab displays biometric profiles via live-generated surveillance feeds (utilizing custom image seeds, scanlines, and threat-level meters). Investigators can review each suspect's stated alibi and background lore before making contact.

### PHASE 4: Live AI Interrogation
The core forensic mechanic. Clicking a suspect opens a live interrogation channel. 
* Messages route through the FastAPI backend, which pulls the suspect's alibi, case backstory, and uncovered evidence from the SQLite database.
* This strict context is fed into the AI model, commanding it to stay entirely in character. 
* Innocent suspects defend their alibis; the guilty suspect lies and deflects—unless trapped in a logical contradiction by the investigator.

### PHASE 5: The Climax & Accusation
Once the dots are connected, investigators file an official accusation. The backend mathematically verifies the choice against the secret `is_guilty` database flag. The AI then dynamically generates a cinematic epilogue detailing either a triumphant confession or a brutal defeat where the wrong person is arrested.

---
