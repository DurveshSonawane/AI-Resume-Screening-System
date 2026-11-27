# Resume Screening & Candidate Ranking

![NLP](https://img.shields.io/badge/NLP-Information%20Retrieval-2563eb) ![Similarity](https://img.shields.io/badge/Method-Cosine%20Similarity-0891b2)

A document similarity prototype that ranks resumes against a job description and explores skill gaps.

## Workflow
```mermaid
flowchart LR
 A[Resumes and job description] --> B[Text cleaning]
 B --> C[TF-IDF]
 C --> D[Cosine similarity]
 D --> E[Ranked results]
```

## Outputs
- Resume similarity scores and ranked candidates.
- Skill-gap identification, as described in the original project notes.

## Responsible use
Lexical similarity is not a measure of candidate suitability. This educational prototype has no documented fairness or hiring-validity evaluation and should not make automated hiring decisions. Use human review and protect personal data.

## Reproduce
Open [resume_screening.ipynb.ipynb](resume_screening.ipynb.ipynb) in Jupyter. Install the notebook imports and use the included [dataset](Resume%20Screening.csv) only where you have permission to process it. Run the cells sequentially.

[Author: Durvesh Sonawane](https://github.com/theNotorious19)
