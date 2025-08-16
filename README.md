# FieldFlux Copilot  
*Hands-free multimodal support & repair assistant for technicians and IT teams.*

---

## 🚀 Overview
**FieldFlux Copilot** is a next-generation assistant that transforms how technicians and IT staff resolve issues.  
It ingests **photos, screenshots, PDFs, error dialogs, and voice input**, then produces actionable fix paths—citing the exact page, figure, or KB source.  

Instead of searching 200-page manuals or struggling with scattered ticket notes, FieldFlux answers **“what do I do next?”** in seconds and **auto-updates your ticketing system**.

---

## 🎯 Real-World Problem It Solves
Technicians often face:
- Error screenshots with no context.  
- Massive PDF manuals that are impossible to search on site.  
- Voice-only descriptions of problems when hands are busy.  
- Redundant ticketing work (categorization, resolution notes).  

👉 **FieldFlux Copilot** tackles this by combining **multimodal AI** with **real-time UX**:  
- Snap a photo of equipment or wiring → it identifies components and retrieves the fix.  
- Upload a manual → ask natural questions like *“what’s the torque spec for the M12 ground lug?”*.  
- Speak hands-free → it transcribes and reads back instructions.  
- Auto-draft resolution notes with linked sources → directly update ServiceNow/Jira.  

The result: **faster mean time-to-resolve, fewer escalations, and smarter knowledge reuse**.

---

## 🧠 Key Hugging Face Tasks Used
From the [Hugging Face tasks list](https://huggingface.co/tasks):
- **Visual Question Answering (VQA):** Reason over hardware photos or screenshots.  
- **Document Question Answering (Doc-QA):** Query scanned manuals or wiring diagrams.  
- **Visual Document Retrieval:** Match photos to manual pages/figures.  
- **Image-to-Text (OCR):** Read error codes from screenshots or labels.  
- **Automatic Speech Recognition (ASR):** Hands-free input for field workers.  
- **Summarization:** Draft clean “Fix Applied / Next Steps” notes.  
- **Zero-Shot Classification & Text Ranking:** Route tickets and re-rank relevant passages.  
- **(Stretch)** **Time Series Forecasting:** Predict recurring incidents by site/device.  

---

## 🏗️ Architecture & Tech Stack

### Core Tech
- **Backend:** FastAPI + Python (async workers with Celery + Redis).  
- **Frontend:** Next.js + Tailwind + shadcn/ui → PWA (camera + voice).  
- **Data Layer:** PostgreSQL + `pgvector` / Milvus for embeddings.  
- **Infra:** Docker Compose → Kubernetes (GPU node); Prometheus/Grafana monitoring.  
- **Integrations:** ServiceNow, Jira, Slack, Teams APIs.  

### Models (Hugging Face Hub)
- **VQA:** BLIP-2, Florence-2  
- **Doc QA:** LayoutLMv3, Donut  
- **OCR:** TrOCR  
- **Retrieval:** CLIP (ViT-L/14)  
- **ASR:** Whisper (medium)  
- **Summarization/Text:** LongT5, LED, bge-reranker  

### Pipeline
1. **Ingestion:**  
   - Parse PDFs (layout + tables).  
   - Extract images → dual embeddings (text + vision).  
   - Store in Milvus/pgvector.  

2. **Multimodal RAG Service:**  
   - Router decides between VQA, Doc-QA, or retrieval.  
   - Fuse results with reranker.  
   - Provide answers with **citations + bounding boxes**.  

3. **Realtime Services:**  
   - Whisper ASR → natural language query.  
   - Optional TTS read-back of steps.  

4. **Integrations:**  
   - ServiceNow/Jira → auto-draft resolution + categorization.  
   - Slack/Teams bot → quick query mode.  

---

## 💡 UX Highlights
- **Citable answers:** Linked manual pages/figures with bounding boxes.  
- **Mode auto-detect:** Screenshot → VQA; Photo → object detection; Doc → Doc-QA.  
- **One-tap ticketing:** “Apply Fix” drafts worklog, parts used, references.  
- **Offline edge mode:** Whisper small + CLIP on rugged tablet; sync later.  

---

## 📅 Build Plan (1–3 Months)
- **Weeks 1–2:** PDF/manual ingestion, vector indexing.  
- **Weeks 3–4:** VQA + Doc-QA integration with reranking.  
- **Weeks 5–6:** PWA (camera/voice), real-time ASR, answer rendering.  
- **Weeks 7–8:** ServiceNow/Jira integration, ticket summarization.  
- **Weeks 9–10 (stretch):** Forecasting, TTS read-back, GPU scaling.  

---

## 📈 Resume-Ready Impact
- **Built a multimodal RAG system** combining VQA, Doc-QA, ASR, OCR, and summarization.  
- **Deployed GPU inference on Kubernetes** with batching + quantization for low-latency.  
- **Integrated with enterprise ITSM tools (ServiceNow/Jira)** to automate ticket routing + resolution.  
- **Implemented vector store over layout-aware chunks** enabling visual document retrieval.  
- **Delivered a polished field-tech PWA** with offline support, camera + voice workflows.  

---

## 🌟 Why This Project Stands Out in 2025
Most AI portfolios show **basic chatbots**.  
**FieldFlux Copilot** demonstrates:
- **Deep systems design** (multimodal, retrieval-augmented, real-time).  
- **Enterprise integration & scalability.**  
- **Human-centered UX** for high-pressure field work.  

It’s portfolio-proof of **full-stack AI engineering excellence**.  

---
