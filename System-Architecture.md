# 🏗️ System Architecture & Tech Stack

AiMi operates as a **Microservices Architecture**, separating the Recommendation Engine from the Receipt Generator for modularity and scalability.

[INSERT IMAGE: Diagram or Screenshot of the File Folder Structure]

---

## 📦 Project Structure

```bash
aimi-rag-system
├── AiMi_Recommendation_System/
│    ├── backend/
│    │   ├── __init__.py                           # Marks AiMi_Recommendation_System as a Python package and exposes core app objects.
│    │   ├── api_recommendation_backend.py         # FastAPI server
│    │   └── robust_rag_pipeline_rars.py           # RAG pipeline
│    ├── frontend/
│    │   ├── streamlit_recommendation_frontend.py  # AiMi UI
│    │   └── splash_screen_loading.html            # Intro animation
│    ├── __init__.py                               # Backend package for AiMi. Contains FastAPI API and RAG pipeline modules.
│    └──.env                                       # config file
├── assets/
│    ├── fonts/
│    │   ├── Macondo                               # font family
│    │   ├── Nunito                                # font family
│    │   ├── Poppins                               # font family
│    │   ├── Roboto                                # font family
│    │   └── Syne                                  # font family
│    ├── screenshots/
│    │   ├── screenshot1.png                       # png image
│    │   ├── screenshot2.png                       # png image
│    │   ├── screenshot3.png                       # png image
│    │   ├── screenshot4.png                       # png image
│    │   └── and so on...                          # png image
│    ├── static/
│    │   ├── 404_page.html                         # 404 html file
│    │   ├── image1.png                            # png image
│    │   ├── image2.png                            # png image
│    │   └── image3.png                            # png image
├── Dataset/
│    ├── anime_index/
│    │   ├── anime_dataset_nomic.parquet           # Complete parquet dataset file
│    │   ├── faiss_nomic.index                     # faiss index
│    │   └── metadata_nomic.json                   # model metadata
│    ├── Backdrop Images/
│    │   ├── image1.png                            # png image
│    │   ├── image2.png                            # png image
│    │   ├── image3.png                            # png image
│    │   └── and so on...                          # png image
│    ├── Logo Images/
│    │   ├── image1.png                            # png image
│    │   ├── image2.png                            # png image
│    │   ├── image3.png                            # png image
│    │   └── and so on...                          # png image
│    ├── Poster Images/
│    │   ├── image1.png                            # png image
│    │   ├── image2.png                            # png image
│    │   ├── image3.png                            # png image
│    │   └── and so on...                          # png image
├── AiMi_Anime_Receipts_Generator/
│    ├── static/
│    │   ├── 404_page.html                         # 404 html file
│    │   ├── image1.png                            # png image
│    │   ├── image2.png                            # png image
│    │   ├── image3.png                            # png image
│    │   ├── image4.png                            # png image
│    │   └── image5.png                            # png image
│    ├── generated_receipts/
│    │   ├── facebook                              # receipts directory
│    │   ├── instagram                             # receipts directory
│    │   ├── premium                               # receipts directory
│    │   └── twitter                               # receipts directory
│    ├── receipt_backend.py                        # FastAPI server
│    ├── receipt_frontend.py                       # Receipts UI
│    ├── __init__.py                               # Backend package for AiMi Receipts Generator. Contains backend module.
│    └──.env                                       # config file
├── AiMi_UI_Demo/                                  # directory including demo UI videos and .webp files
│    ├── intro.mp4                                 # loading screen
│    ├── UI_clip1.mp4                              # AiMi UI Demo 
│    ├── UI_clip2.mp4                              # AiMi UI Demo
│    ├── intro_output.webp                         # loading screen
│    ├── UI_clip1_output.webp                      # AiMi UI Demo 
│    └── UI_clip2_output.webp                      # AiMi UI Demo
├── INSTALLATION_GUIDE.md                          # Comprehensive Guide
├── license.md                                     # Must read license
├── thank_you_card1_tier3.png                      # Token of appreciation (Thank You Card)
├── thank_you_card2_tier3.png                      # Token of appreciation (Thank You Card)
└── requirements.txt                               # Containing all important libraries
```

## 🛠️ Tech Stack

### 1. The Brain (AI & ML)

* Embeddings: Nomic v1.5 (768 Dimensions)
* Vector DB: FAISS (Windows/Linux) & HNSW (macOS)
* Generative Logic: Qwen-2.5-1.5B (for HyDE intent translation)
* Libraries: PyTorch, Sentence-Transformers, Accelerate

### 2. The Backend (API)

* Framework: FastAPI (High-performance async)
* Server: Uvicorn
* Caching: DiskCache (6-hour persistence for queries)
* Docs: Scalar (Interactive UI)

### 3. The Frontend (UI)

* Framework: Streamlit
* Design: Custom CSS (Glassmorphism / Apple-Style)
* Rendering: Playwright (Headless browser for Receipt generation)

