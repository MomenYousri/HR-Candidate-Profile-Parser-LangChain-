# HR-Candidate-Profile-Parser-LangChain-
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:4F46E5,100:06B6D4&height=200&section=header&text=HR%20Candidate%20Profile%20Parser&fontSize=40&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Turn%20any%20CV%20into%20clean%2C%20structured%20JSON&descAlignY=58&descSize=18" alt="header" />

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1000&color=4F46E5&center=true&vCenter=true&width=620&lines=Upload+a+CV+%F0%9F%93%84;AI+extracts+the+key+details+%F0%9F%A4%96;Get+a+clean+JSON+profile+%E2%9C%85" alt="Typing SVG" />
</a>

<br/>

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

</div>

---

## ✨ Overview

CVs come in every shape and layout, which makes them slow to read and hard to compare.
**HR Candidate Profile Parser** is a notebook that reads a CV and instantly turns it into a **clean, structured profile** that can be searched, filtered or stored in a database.

Powered by an open-source LLM (**Mistral-7B-Instruct**) and **LangChain's Output Parser**, everything runs on a free Kaggle GPU. No paid API required.

---

## 🚀 Highlights

| | Feature | Description |
|:-:|---|---|
| 📄 | **Multiple formats** | Works with PDF, DOCX and TXT CVs |
| 🧠 | **Open-source AI** | Mistral-7B runs on a free Kaggle T4 GPU |
| 🧩 | **Structured output** | Consistent schema every time |
| 🧹 | **Auto-cleaning** | Removes duplicates and fixes formatting |
| ✅ | **Validated data** | Output is checked before it is saved |
| 🔁 | **Self-healing** | Retries automatically if the AI slips |
| 📊 | **Readable results** | Neat tables plus a downloadable JSON |

---

## 🔄 How It Works

```mermaid
flowchart LR
    A[📄 CV<br/>PDF / DOCX / TXT] --> B[🔍 Text Extraction]
    B --> C[🤖 Mistral-7B<br/>+ LangChain]
    C --> D[🧹 Clean & Validate]
    D --> E[📊 Readable Tables]
    D --> F[💾 JSON File]

    style A fill:#EEF2FF,stroke:#4F46E5,stroke-width:2px
    style C fill:#ECFEFF,stroke:#06B6D4,stroke-width:2px
    style F fill:#F0FDF4,stroke:#22C55E,stroke-width:2px
```

---

## 🧾 What You Get

Every CV is converted into the same five fields:

| Field | Type |
|---|---|
| 👤 `full_name` | text |
| 📧 `email` | text |
| 🎓 `education` | list of `{degree, institution, year}` |
| 🛠️ `skills` | list of text |
| 💼 `experience` | list of `{role, company, years}` |

---

## 🎬 Before & After

<table>
<tr>
<td width="50%" valign="top">

**📄 Raw CV text**

```text
John Smith – john.smith@email.com
Education: B.Sc. Computer Science, MIT, 2020
Skills: Python, Machine Learning, Data Analysis
Experience:
- Software Engineer at Google (2020–2023)
- Data Scientist at OpenAI (2023–Present)
```

</td>
<td width="50%" valign="top">

**✅ Structured profile**

```json
{
  "full_name": "John Smith",
  "email": "john.smith@email.com",
  "education": [
    {
      "degree": "B.Sc. Computer Science",
      "institution": "MIT",
      "year": 2020
    }
  ],
  "skills": [
    "Python",
    "Machine Learning",
    "Data Analysis"
  ],
  "experience": [
    {
      "role": "Software Engineer",
      "company": "Google",
      "years": "2020-2023"
    },
    {
      "role": "Data Scientist",
      "company": "OpenAI",
      "years": "2023-Present"
    }
  ]
}
```

</td>
</tr>
</table>

---

## ⚡ Quick Start

1. 📥 Import `Lab_3_HR_Candidate_Parser_Kaggle.ipynb` into a new **Kaggle** notebook.
2. ⚙️ Turn on **GPU T4** and **Internet** in the notebook settings.
3. 🔑 Add your Hugging Face token as a Kaggle secret named `HF_TOKEN` and accept the [Mistral-7B model terms](https://huggingface.co/mistralai/Mistral-7B-Instruct-v0.2).
4. 📤 Upload your CV with **Add Input → Upload**.
5. ▶️ Click **Run All**.
6. 💾 Grab `candidate_profile.json` from the **Output** tab.

---

<details>
<summary><b>🛠️ Built With</b></summary>

<br/>

- **LangChain**: structured output parsing
- **Hugging Face Transformers**: model loading and inference
- **Mistral-7B-Instruct-v0.2**: the language model
- **bitsandbytes**: 4-bit quantization for low GPU memory
- **Pydantic**: data validation
- **pypdf / python-docx**: text extraction
- **pandas**: result tables

</details>

<details>
<summary><b>⚠️ Limitations</b></summary>

<br/>

- Scanned (image-only) PDFs need OCR first.
- A 7B model can occasionally miss or merge entries, so review results before using them in hiring decisions.
- Dates are kept as text (for example `2020-2023`).
- Very long CVs are truncated to fit GPU memory.
- CVs contain personal data. Never commit real CVs or generated profiles to a public repository.

</details>

<details>
<summary><b>🗺️ Roadmap</b></summary>

<br/>

- [ ] OCR support for scanned CVs
- [ ] Batch processing for many CVs at once
- [ ] Extra fields (phone, languages, certifications, projects)
- [ ] Simple web interface

</details>

---

## 📜 License

Released under the **MIT License**.

<div align="center">

### 👨‍💻 Author

**Your Name** · [@your-username](https://github.com/your-momenyousri)

⭐ If you found this useful, consider giving the repo a star!

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:06B6D4,100:4F46E5&height=100&section=footer" alt="footer" />

</div>
