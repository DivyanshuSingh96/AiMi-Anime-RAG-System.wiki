### 📄 **Page 3: Dataset Schema**

# 📊 Dataset Schema & Metadata

The AiMi ecosystem is powered by the **Ultimate Anime Dataset**, spanning **1917-2025**. This dataset is engineered specifically for RAG and Machine Learning applications.

**Total Entries:** 8,248 | **Format:** Parquet (Snappy)

---

## 📋 Full Column List (38 Fields)

This dataset includes rich metadata, pre-calculated metrics, and RAG-optimized text fields.

| Column Name | Type | Description |
|:---|:---|:---|
| `Main Title` | string | Primary Romanized/English title |
| `Official Title (en)` | string | Official English release title |
| `Official Title (ja)` | string | Original Japanese title (Kanji/Kana) |
| `Synopsis` | string | Full plot description |
| `Animation Work` | string | Production Studio(s) (e.g., "ufotable") |
| `canonical_embedding_text` | string | **RAG-Optimized Field:** Blends themes, tone, and plot for vectors. |
| `processed_tags` | string | Cleaned tags for filtering |
| `Max Rating` | float | Community rating (0-10 scale) |
| `filter_year` | int | Standardized Release Year |
| `filter_type` | string | Format (TV, Movie, OVA) |
| `Episode` | string | List of episode counts |
| `Duration` | string | List of episode durations |
| `Image Link Path` | string | Poster Image Filename |
| `Backdrop Image Link Path` | string | Horizontal Backdrop Filename |
| `Logo Image Link Path` | string | Logo Image Filename |
| ... and 23 more | | Director, Music, Cast, etc. |

---

## 🎯 RAG Optimization

The `canonical_embedding_text` column is the "Secret Sauce" of this dataset. It is not just a synopsis. It is a constructed string designed to maximize cosine similarity accuracy for semantic queries.

**Example Structure:**
> **TITLE:** Demon Slayer | **TAGS:** Action, Demons, Historical, Supernatural | **TONE:** Tragic, High-Stakes, Emotional | **SYNOPSIS:** [Full text...]

This allows the vector model to understand context better than raw text alone.

