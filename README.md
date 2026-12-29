# Tanish Pandey

I’m a B.Tech Computer Science student at Vellore Institute of Technology specializing in AI and machine learning. I build Python applications for computer vision and retrieval-augmented generation (RAG), with FastAPI backends and React interfaces.

[LinkedIn](https://www.linkedin.com/in/tanishpandey86/) · [Résumé (PDF)](https://github.com/tanishpandey86/resume/blob/main/Tanish%20Pandey%20Resume.pdf)

[Projects](#featured-projects) · [Skills](#technical-skills) · [Research](#research) · [Education](#education-and-coursework)

## Featured projects

### Local PDF Q&A

A document Q&A app that answers questions about uploaded PDFs and links each citation to the original page.

[View the PDF Q&A repository](https://github.com/tanishpandey86/local-pdf-rag)

<details>
<summary><strong>How PDF retrieval and citations work</strong></summary>

1. Split uploaded PDFs into paragraph-aware chunks and embed them with EmbeddingGemma.
2. Use chat history to clarify follow-up questions, then combine vector and keyword results with reciprocal rank fusion.
3. Generate an answer with clickable citations that lead back to the source pages.

**Stack** · Python, FastAPI, React, ChromaDB, Ollama. OpenAI models are optional.

</details>

### PPE Detection System

A real-time computer vision app that checks whether each person in a camera feed is wearing the required personal protective equipment (PPE).

[View the PPE Detection repository](https://github.com/tanishpandey86/PEE_kit_detection)

<details>
<summary><strong>How per-person PPE detection works</strong></summary>

1. Crop each detected person from the video frame for an individual PPE check.
2. Use YOLOv8 and OpenCV to check for protective equipment and flag violations.
3. Stream live video through FastAPI to a React interface with camera controls.

**Stack** · Python, YOLOv8, OpenCV, FastAPI, React, Tailwind CSS.

</details>

## Technical skills

- **Languages** · Python, C++, JavaScript, SQL
- **Machine learning** · PyTorch, TensorFlow, scikit-learn, OpenCV, YOLOv8
- **LLM applications** · Ollama, ChromaDB, hybrid retrieval
- **Application development** · FastAPI, React, Git

## Research

Co-authored *Predict the Mood: Sentiment Analysis using Machine Learning Models with YouTube Comment Scraping*, published in IJARESM, Volume 12, Issue 12 (December 2024).

## Education and coursework

- **Vellore Institute of Technology** · B.Tech in Computer Science and Engineering (AI/ML), 2023–present · CGPA 8.16
- **Applied Machine Learning in Python** · Coursera
