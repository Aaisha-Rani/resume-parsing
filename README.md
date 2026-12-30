# Automated Resume Parsing and Job Fit Scoring

Reads resumes in PDF format, pulls out the key details, looks up the college tier, and scores how closely each resume matches a job description. The result is a ranked Excel file.

```mermaid
flowchart LR
    P[PDF resumes] --> T[Extract text: pdfplumber]
    T --> R[Find fields: regex]
    R --> F[College tier: fuzzy matching]
    T --> E[Sentence embeddings: all-MiniLM-L6-v2]
    J[Job description] --> E
    E --> C[Cosine similarity]
    F --> X[Ranked Excel report]
    C --> X
```

## How it works

1. **Extract** the text of every PDF in the folder.
2. **Parse** institute, CGPA, year, branch and projects with regular expressions.
3. **Look up the college tier** in a list of 986 Indian institutions. Exact matching found nothing, so the notebook uses fuzzy matching with a cut-off of 85.
4. **Score the match** between the resume and the job description with sentence embeddings and cosine similarity.
5. **Export** everything to Excel, best match first.

## Results on the 8 sample resumes

- Match scores run from 29 to 51 out of 100 against the Machine Learning Engineer job description.
- Three of the eight resumes get a college tier. The others stay "Unknown", because the college is not in the list or is written too differently.

## Run it

```bash
git clone https://github.com/Aaisha-Rani/resume-parsing.git
cd resume-parsing
pip install -r requirements.txt
jupyter notebook ResumeParser11.ipynb
```

To use your own files, put the PDFs in a folder and change `resume_folder` in the notebook. The first run downloads the embedding model.

## Files

| File | What it is |
|---|---|
| `ResumeParser11.ipynb` | The whole pipeline |
| `dataset_used/*.pdf` | Sample resumes |
| `dataset_used/Job_Description1.csv` | Five job descriptions, the first one is used |
| `dataset_used/Indian Institution Tier - New 2023-1-15.csv` | College tiers |

## Why these tools

- **pdfplumber** handles standard resume layouts well. It can't read scanned images.
- **rapidfuzz** copes with different spellings of the same college.
- **Sentence embeddings** compare meaning and not only keywords, and need no labelled hiring data.

## Good to know

- The score is a text similarity, not the chance of doing well in the job, even though the column is called `Job_Fit_Probability`.
- Resume layouts vary, so the regular expressions miss some fields. `Year` is simply the first year in the text.
- College tier can disadvantage good candidates from less known colleges. It is shown for information and is not part of the score. Don't use this to reject people without a human review. My [AI governance frameworks](https://github.com/Aaisha-Rani/ai-governance-frameworks) repo covers these risks.

## Author

**Aaisha Rani** · [LinkedIn](https://www.linkedin.com/in/aaisha-rani-499a5a128/) · [GitHub](https://github.com/Aaisha-Rani/)
