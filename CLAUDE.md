# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is a research paper workspace containing three B.Tech projects, each with an IEEE-format research paper:

- **Melos_Mentis/** — AI-powered music therapy using real-time facial emotion recognition and generative music synthesis
- **Fincai/** — AI-powered personal finance and investment assistant using multi-model LLM inference and event-driven automation
- **Emotion_Recognition/** — Real-time face recognition system for human behaviour analysis using deep learning and MTCNN

## Directory Structure

```
Research_Papers_Final_Year_2026/
├── Melos_Mentis/
│   ├── code/Melos_Mentis/          # Git submodule (https://github.com/alimgty/Melos_Mentis)
│   ├── Melos_Mentis.tex            # Primary IEEE paper (IEEEtran, two-column)
│   ├── Melos_Mentis_research_paper_final.pdf
│   ├── melos_mentis_ieee_paper.md  # Markdown draft
│   ├── Final Melos report.docx     # Original B.Tech project report
│   └── *.pdf                       # Reference papers (YOLO, RAG, Librosa, etc.)
├── Fincai/
│   ├── code/FincAI---AI-Powered-Personal-Finance-and-Investment-Assistant/
│   │                               # Git submodule (git@github.com-personal:hardik121121/...)
│   ├── Fincai_IEEE.tex             # IEEE paper (IEEEtran, two-column)
│   ├── Fincai_Research_Paper_Final.pdf
│   ├── fincai_ieee_paper.md        # Markdown draft of the IEEE paper
│   ├── FincAI Report.pdf           # Original (partial) B.Tech project report
│   ├── Final Synopsis.docx
│   └── Project Approval Form(AIML).docx
├── Emotion_Recognition/
│   └── Emotion_Recognition_IEEE.tex  # IEEE paper (IEEEtran, two-column)
└── venv/                           # Shared Python venv (PyPDF2, pymupdf, python-docx)
```

### Initializing submodules

Both `code/` directories are git submodules and are **not checked out by default**:

```bash
git submodule update --init --recursive
```

The FincAI submodule uses the SSH host alias `github.com-personal`, which requires a matching entry in `~/.ssh/config`:

```
Host github.com-personal
  HostName github.com
  IdentityFile ~/.ssh/<your-personal-key>
```

## Environment Setup

The virtual environment at `./venv/` is shared across both projects:

```bash
venv/bin/python3 -c "import fitz; doc=fitz.open('path.pdf'); print('\n'.join([p.get_text() for p in doc]))"
venv/bin/python3 -c "import docx; d=docx.Document('path.docx'); print('\n'.join([p.text for p in d.paragraphs]))"
```

## Compiling LaTeX Papers

Run pdflatex twice — the second pass resolves cross-references and `\cite` entries:

```bash
pdflatex Melos_Mentis/Melos_Mentis.tex && pdflatex Melos_Mentis/Melos_Mentis.tex
pdflatex Fincai/Fincai_IEEE.tex && pdflatex Fincai/Fincai_IEEE.tex
pdflatex Emotion_Recognition/Emotion_Recognition_IEEE.tex && pdflatex Emotion_Recognition/Emotion_Recognition_IEEE.tex
```

Or upload to [Overleaf](https://overleaf.com) for browser-based compilation.

---

## Melos_Mentis Project

**System:** VGG16 emotion recognition + YOLOv5s object detection + Fal.AI music generation + Mistral 7B RAG chatbot

### Authors & Supervisor
- **Students:** Shiven Rastogi, Nikita Chaudhary, Divyanshu Rajoria, Lakshya Khandelwal
- **Supervisor:** Dr. Ruby Panwar, Assistant Professor, Dept. of CEA, GLA University
- **Institution:** GLA University, Mathura — Dept. of Computer Engineering & Applications

### Key Technical Facts
- **Emotion model:** VGG16 fine-tuned on FER2013 (35,887 images, 48×48 grayscale) — 92.4% val accuracy, 71.8% test accuracy, 7 classes
- **Object detection:** YOLOv5s pretrained on COCO (80 classes), confidence threshold 0.5, top-5 objects per frame
- **Music generation:** Fal.AI text-to-music diffusion API
- **Conversational agent:** Mistral 7B Instruct + RAG (FAISS vector store, sentence-transformers)
- **Backend:** Flask 3.0 + Flask-SocketIO, Python 3.11
- **Frontend:** HTML5, CSS3, Bootstrap 5, WebRTC
- **Database:** MongoDB
- **Auth:** JWT (HMAC-SHA256, 24h expiry) + bcrypt (cost factor 12)
- **Latency:** Perception pipeline ~116ms; end-to-end ~1.48s (music gen async)
- **Frame polling:** Every 2 seconds

### IEEE Paper Structure (`Melos_Mentis.tex`)
1. Introduction — motivation, 5 contributions
2. Related Work — FER, YOLOv5, generative music AI, RAG, music therapy
3. System Architecture — VGG16 module, YOLOv5s module, prompt engineering, Fal.AI, RAG chatbot
4. Implementation — tech stack table, TFLite optimization, real-time pipeline, security, MongoDB schema
5. Results — per-class F1 table, latency table, RAG vs baseline comparison
6. Discussion — multi-modal fusion, 5 limitations, ethics
7. Conclusion — 6 future directions
8. References — 13 `\bibitem` entries

---

## Fincai Project

**System:** Next.js 15 full-stack app with multi-model LLM inference (Groq), event-driven automation (Inngest), and atomic financial data management

### Authors & Supervisor
- **Students:** Hardik Arora (AC-28), Harsh Raj (AB-22), Amitabh Singh (AC-04), Shobhit Chaturvedi (AC-60), Hemant Prajapati (AC-31), Sanchit Agrawal (AC-54)
- **Supervisor:** Ms. Anushka Shukla, Technical Trainer, Dept. of CEA, GLA University
- **Institution:** GLA University, Mathura — Dept. of Computer Engineering & Applications
- **Group No.:** 3 | **Session:** 2025-26

### Key Technical Facts
- **AI models:** Llama 4 Scout 17B (vision, receipt scanning) + Llama 3.3 70B (financial chatbot + monthly reports) via Groq API
- **Framework:** Next.js 15 App Router with Server Actions (no separate REST API)
- **Database:** PostgreSQL (Neon) + Prisma ORM 6.0 — `Decimal` type for all monetary values
- **Auth:** Clerk (managed, OAuth + session); user synced via `checkUser()` on first access
- **Background jobs:** Inngest 3.27 — 4 functions: recurring trigger (daily cron), recurring processor (event-driven), budget alert checker (6-hourly cron), monthly report generator (monthly cron)
- **Security:** ArcJet token-bucket rate limiting (10 req/hr per user) + bot detection + Zod validation
- **Email:** Resend 4.0 + React Email 3.0
- **UI:** Shadcn UI + TailwindCSS 3.4 + Recharts 2.14 + next-themes
- **SIP formula:** FV = P × [((1+r)ⁿ − 1) / r] × (1+r); 12% CAGR equity, 7% FD
- **Latency:** Receipt scan ~1.2s, chatbot first token ~0.8s, transaction create ~120ms

### IEEE Paper Structure (`Fincai_IEEE.tex`)
1. Introduction — comparison table vs YNAB/Cleo/Wealthfront, 5 contributions
2. Related Work — AI finance tools, LLMs in finance, multimodal doc understanding, event-driven arch, serverless
3. System Architecture — 5-layer overview, data model (User/Account/Transaction/Budget), multi-model AI, Inngest pipeline
4. Implementation — tech stack table, receipt scanning, chatbot + SIP formula, dashboard & transaction management, security, atomic balance, email
5. Results — latency table, receipt accuracy table (n=50), advisory quality (3 archetypes), Inngest reliability table (n=200), security validation
6. Discussion — multi-model trade-offs, Server Actions vs REST, 5 limitations, ethics
7. Conclusion — 6 future directions
8. References — 13 `\bibitem` entries

---

## Emotion_Recognition Project

**System:** Real-time face recognition and human behaviour analysis using MTCNN + FaceNet + ResNet-50 emotion classifier + head pose and gaze estimation

### Authors & Supervisor
- **Students:** Mayank Dixit (2215001057), Sachin Kumar (2215001512), Pradeep Pratap Singh (2215001247), Ambar Shakya (2215000210), Rahul Kumar (2215001391), Ashish Kumar (2215000390)
- **Supervisor:** Dr. Rajesh Tripathi, Associate Professor, Dept. of CEA, GLA University
- **Institution:** GLA University, Mathura — Dept. of Computer Engineering & Applications
- **Group No.:** 287 | **Session:** 2025-26

### Key Technical Facts
- **Face detection:** MTCNN 3-stage cascade (P-Net → R-Net → O-Net); 5-point landmark alignment; 98.5% AP on WIDER FACE easy subset
- **Identity embedding:** FaceNet InceptionResNetV2, 128-d L2-normalized embeddings, pre-trained on MS-Celeb-1M; cosine similarity threshold 0.6
- **Emotion recognition:** ResNet-50 fine-tuned on FER2013 (35,887 images, 7 classes) — 72.4% test accuracy
- **Head pose:** 3DMM via OpenCV SolvePnP (yaw/pitch/roll) + Kalman filter smoothing
- **Gaze estimation:** Appearance-based 2D gaze vector; fused into per-identity Engagement Score
- **Backend:** Python 3.10, TensorFlow 2.13, OpenCV 4.8, Flask 3.0 + Flask-SocketIO
- **Latency:** 85ms end-to-end per frame (58 FPS GPU); 199ms (22 FPS CPU)
- **Recognition accuracy:** 96.8% top-1, 99.1% top-5 on 500-identity closed-set gallery

### IEEE Paper Structure (`Emotion_Recognition_IEEE.tex`)
1. Introduction — motivation, 5 contributions
2. Related Work — face detection, face recognition (FaceNet/ArcFace), FER, head pose/gaze, real-time behaviour systems
3. System Architecture — 4-stage pipeline (detect → embed → recognise → behaviour), gallery management, Engagement Score fusion equation
4. Implementation — tech stack table, MTCNN alignment, FaceNet + cosine matching, emotion classifier training, SolvePnP pose, Flask web service
5. Results — latency table (GPU vs CPU per stage), detection AP table, recognition accuracy table, per-class emotion F1 table, engagement score validation
6. Discussion — detection/recognition trade-offs, behaviour inference considerations, 5 limitations, ethics
7. Conclusion — 6 future directions
8. References — 13 `\bibitem` entries
