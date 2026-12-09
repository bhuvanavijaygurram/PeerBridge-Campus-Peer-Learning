# 🎓 PeerBridge — Bridging the Campus Gap Between Learning Needs and Peer Expertise

[![Status](https://img.shields.io/badge/Stage-Interactive%20Prototype%20%7C%20MVP%20In%20Progress-0D9488)](#)
[![Methodology](https://img.shields.io/badge/Methodology-EDIPT%20Design%20Thinking-1B365D)](#)
[![Research](https://img.shields.io/badge/User%20Research-8%20Interviews%20%2B%2029%20Survey%20Responses-2563EB)](#)
[![Live Prototype](https://img.shields.io/badge/Live%20Demo-Google%20Sites%20Prototype-success)](https://sites.google.com/view/peerbridge-campus-peer-learnin/full-page-embed)

**PeerBridge** is a closed, 100% academic, hyper-local campus peer-learning and collaboration platform designed to connect students struggling with coursework, analytical tools, or case competitions with available peer mentors—without social hesitation for seekers or repetitive burnout for helpers.

👉 **[Explore the Live Interactive Prototype](https://sites.google.com/view/peerbridge-campus-peer-learnin/full-page-embed)**

---

## 📌 Table of Contents
- [The Problem Statement](#-the-problem-statement)
- [Empirical Research & Key Findings](#-empirical-research--key-findings)
- [EDIPT Design Thinking Process](#-edipt-design-thinking-process)
- [Core Product Modules](#-core-product-modules)
- [Wireframe-to-Prototype Evolution](#-wireframe-to-prototype-evolution)
- [Testing & Design Iterations](#-testing--design-iterations)
- [MVP Roadmap](#-mvp-roadmap)
- [Repository Contents](#-repository-contents)

---

## 🎯 The Problem Statement

In fast-paced management and technical programs spanning **Operations Research, Business Analytics, Finance, Marketing, HR, and Python**, a sharp gap emerges between classroom lectures and post-class exam or project preparation:

1. **The Seeker's Hesitation & AI Context Gap:** While students turn to AI tools like ChatGPT during exam prep, generic AI answers frequently miss faculty-specific grading rubrics and classroom steps. Yet when turning to classmates, students hold back due to guilt about disturbing busy peers, fear of looking silly asking basic doubts, or not knowing who excels in that subject.
2. **The Mentor's Hidden Burnout:** Helpful students repeatedly explain the exact same concept one-on-one across consecutive days because social pressure makes it hard to say *"no"* to friends—draining their own study hours.
3. **Collaboration & Resource Silos:** Students rarely know which batchmates hold specific technical or domain skills outside their immediate friend circle, leading to scattered notes and difficulty assembling balanced teams for case competitions and hackathons.

> **Central How Might We (HMW):** *How might we create a centralized, 100% academic campus network where students struggling with any course, tool, or skill can effortlessly connect with available peer experts without social hesitation or mentor burnout?*

---

## 📊 Empirical Research & Key Findings

Our solution is grounded in **8 in-depth qualitative student interviews** (covering Help-Seekers, Frequent Peer Mentors, Non-Technical Learners, Case Comp Builders, Day-Scholars, Upskillers, Boundary-Protecting Helpers, and Multi-Channel Users) and an **11-question Campus Pulse Survey ($N = 29$ respondents)**.

### Quantitative Survey Highlights ($N = 29$)
| Metric | Finding | Design Implication |
| :--- | :---: | :--- |
| **WhatsApp Group Failure** | **100.0%** | Doubts get buried under chatter/memes (**55.2%**), go unanswered (**24.1%**), or trigger public hesitation (**20.7%**) $\rightarrow$ **100% Academic Feed** |
| **AI Exam-Prep Limitations** | **96.6%** | AI misses faculty expectations (**51.7%**) or lacks simple human logic (**31.0%**) $\rightarrow$ **Faculty-Aligned Peer Sessions** |
| **Batch Skill Blindness** | **93.1%** | Students only know vocal classmates (**48.3%**) or immediate friends (**44.8%**) $\rightarrow$ **Searchable Skill Directory** |
| **Ad-Hoc Note Hunting** | **93.1%** | Students message friends 1-on-1 for PDFs (**65.5%**) or struggle to find organized notes (**20.7%**) $\rightarrow$ **Verified Notes Vault** |
| **Mentor Repetition Pressure** | **89.7%** | Asked repeatedly across days (**48.3%** often & hard to say *"no"*) $\rightarrow$ **1-to-Many Flash Study Sessions** |
| **Case Comp Team Silos** | **89.7%** | Hard to form cross-skilled teams outside friend circles (**48.3%**) $\rightarrow$ **Cross-Domain Teammate Finder** |
| **Seeker Social Friction** | **79.3%** | Held back by guilt (**27.6%**), fear of looking silly (**20.7%**), or status/skill uncertainty (**31.0%**) $\rightarrow$ **Live Status Rings & Anonymous Q&A** |

### Top Student-Requested Features (Survey Q10 — Pick Top 2)
1. **Open "Mini Study Sessions" (Flash Sessions):** `51.7%` (15/29)
2. **Searchable Campus Skill Directory:** `41.4%` (12/29)
3. **Live Free vs. Busy Status Indicator:** `41.4%` (12/29)
4. **Anonymous Board for Basic Doubts:** `31.0%` (9/29)
5. **Central Space for Competition & Project Teammates:** `24.1%` (7/29)

![Campus Friction & Feature Demand](assets/charts/chart1_friction_and_demand.png)

---

## 🧠 EDIPT Design Thinking Process

1. **Empathize:** Conducted 8 semi-structured interviews and deployed a 29-respondent anonymous survey to uncover the emotional tension on both sides of peer learning.
2. **Define:** Built a 5-stage Current-State User Journey Map identifying two core **"Aha!" moments**:
   - *Aha! #1:* Social guilt and skill blindness—not a lack of campus talent—stop students from asking for help.
   - *Aha! #2:* Teaching 2+ peers at once sparks a **learning chain reaction** where attendees become secondary helpers.
3. **Ideate:** Ran Brainwriting (6-3-5) and Crazy 8s across 5 affinity clusters (*Seeker Struggles, Mentor Burnout, All Domains, App Features, Trust*), narrowing down via Red Dot Voting and a 2×2 Impact vs. Feasibility matrix.
4. **Prototype:** Progressed through two hand-drawn wireframe iterations (`V1` $\rightarrow$ `V2`) before building a mobile-first clickable web prototype.
5. **Test:** Validated prototypes with classmates across 4 feedback quadrants (`+ Worked`, `- Improve`, `? Questions`, `! Ideas`).

---

## ✨ Core Product Modules

1. **🟢 Live Profile Status Rings & Auto-Expiring Office Hours:** Color-coded rings around user avatars—**Green** (*Free to Explain*), **Amber** (*Notes/Chat Only*), and **Red** (*Busy / Focus Mode*)—with an auto-expiring 2-hour timer so seekers never feel guilty reaching out and mentors never forget to switch off availability.
2. **⚡ One-to-Many "Flash" Study Sessions:** Mentors broadcast upcoming library micro-sessions (e.g., *"Teaching OR Simplex Method • Today 6:00 PM • Library Table 3 • 5/8 Spots"*) to teach once instead of repeating explanations across consecutive days.
3. **🕵️ Anonymous Doubt Board:** Shy learners toggle *"Ask Anonymously"* to post foundational doubts under domain tags without fear of judgment, while verified classmates reply with faculty-aligned steps and attach solution PDFs.
4. **📚 Searchable Peer Directory, Endorsements & Verified Notes Vault:** Replaces boastful self-labels with community-earned **Peer Endorsement Badges** (e.g., `14 Helps`) and centralizes class notes, Excel models, and exam templates.
5. **🤝 Case Competitions, Off-Campus Projects & Peer Mock Interviews:** Enables cross-functional teammate recruitment across Finance, Analytics, Marketing, HR, and Operations alongside 20-minute peer mock interview slots.

---

## 🎨 Wireframe-to-Prototype Evolution

| Stage | Artifact | Key Focus & Learning |
| :--- | :--- | :--- |
| **Ideation Board** | `assets/ideation/UX_Brainstorming_Board_Sticky_Notes.png` | 5-cluster affinity mapping & dot voting convergence |
| **Wireframe V1** | `assets/wireframes/V1_Hand_Drawn_Student_Help_Wireframe.png` | Tested Status Rings & 15-min 1-on-1 discovery; revealed need for group sessions |
| **Wireframe V2** | `assets/wireframes/V2_Hand_Drawn_Multi_Domain_Ecosystem.png` | Expanded into multi-domain Academic Feed, Anonymous Q&A, Comp Teaming & Mock Prep |
| **Refined Prototype** | `assets/prototype/PeerBridge_Academic_App_Showcase.png` | Interactive 4-tab web app verified via college credentials |

---

## 🔄 Testing & Design Iterations

Classmate usability testing drove four critical refinements between Wireframe V1 and the live prototype:
* **Replaced Self-Labeled "Expert" Tags with Peer Endorsements:** High-performing students felt uncomfortable calling themselves *"Experts"* publicly; peer-earned help counts (`14 Helps`) build humble credibility.
* **Added Auto-Expiring Timers on Status Rings:** Prevents accidental late-night pings if a mentor forgets to switch off their *Free* ring before sleeping.
* **Capped Flash Study Sessions at 6–8 Seats:** Keeps library table discussions focused and manageable without overcrowding.
* **Enforced Verified College ID Login:** Preserves anonymity on the Doubt Board while maintaining campus accountability and syllabus relevance.

---

## 🗺️ MVP Roadmap

- [x] **Phase 1 — Discovery & Validation:** 8 user interviews, $N=29$ quantitative survey, journey mapping, and affinity clustering.
- [x] **Phase 2 — Interactive Prototype:** Low-fidelity wireframes (V1 & V2) and clickable Google Sites web prototype.
- [ ] **Phase 3 — Cohort Pilot & Full-Stack MVP (In Progress):**
  - Authentication via official college email SSO (`@jagsom.edu.in`)
  - Real-time database backend (Supabase / Firebase) for Flash Session seat tracking & live Status Ring auto-expiry
  - Push/email alerts for domain-tagged doubts and Flash Sessions
  - Automated Peer Endorsement leaderboard and Verified Notes Vault tagging

---

## 📂 Repository Contents

* `data/campus_pulse_survey_responses.csv` — Anonymized raw survey dataset ($N = 29$).
* `docs/` — Complete project brief, statistical survey report, 8-interview synthesis, visual placement guide, and 19-slide presentation script.
* `assets/` — High-resolution statistical charts, sticky-note brainstorming boards, concept sketches, V1/V2 wireframes, and final UI showcase.

---

## 🙏 Acknowledgments

Developed as part of the **Design Thinking** course at **Jagdish Sheth School of Management (JAGSoM), Bengaluru (December 2026)**. Special thanks to our faculty mentors and all 37 classmates who participated in our interviews, survey, and prototype testing sessions.
