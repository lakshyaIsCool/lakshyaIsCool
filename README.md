<h1 align="center">Hi, I'm Lakshya Pratap Singh</h1>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=2F81F7&center=true&vCenter=true&width=640&lines=I+build+machine+learning+projects+in+Python;Satellite+images%2C+text+and+documents;From+trained+model+to+working+app" alt="I build machine learning projects in Python. Satellite images, text and documents. From trained model to working app.">
</p>

<p align="center">
  <a href="https://lakshyaiscool.github.io"><img src="https://img.shields.io/badge/Portfolio-lakshyaiscool.github.io-FF6B2C?style=for-the-badge" alt="Portfolio website"></a>
  <a href="https://github.com/lakshyaIsCool/disasterops"><img src="https://img.shields.io/badge/Featured-DisasterOps-2EA043?style=for-the-badge" alt="Featured project: DisasterOps"></a>
  <a href="https://www.linkedin.com/in/lakshya-pratap-singh-185780331/"><img src="https://img.shields.io/badge/LinkedIn-Lakshya%20Pratap%20Singh-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:lakshyachandel08012005@gmail.com"><img src="https://img.shields.io/badge/Email-lakshyachandel08012005%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://github.com/lakshyaIsCool/disasterops/actions"><img src="https://img.shields.io/github/actions/workflow/status/lakshyaIsCool/disasterops/ci.yml?branch=main&style=for-the-badge&label=DisasterOps%20tests" alt="DisasterOps test status"></a>
  <a href="https://github.com/lakshyaIsCool?tab=repositories"><img src="https://img.shields.io/badge/GitHub-All%20projects-1F6FEB?style=for-the-badge&logo=github&logoColor=white" alt="All projects"></a>
</p>

### About me

- I build **machine learning projects**: flood decision support, captions for satellite images, a movie recommender and a spam filter
- I turn models into **apps people can use**, with Streamlit, Gradio, FastAPI and React
- My largest project, **DisasterOps**, comes with automated tests, measured results and a list of its limits
- Try three of my projects in the browser on **[my portfolio](https://lakshyaiscool.github.io)**
- Reach me at **lakshyachandel08012005@gmail.com**

## Satellite images and disaster response

<table>
<tr>
<td width="45%" valign="top"><a href="https://github.com/lakshyaIsCool/disasterops"><img src="https://raw.githubusercontent.com/lakshyaIsCool/disasterops/main/docs/images/sri-lanka.jpg" alt="DisasterOps: a flood map with shelter routes, the report and the approval bar"></a></td>
<td valign="top">

### [DisasterOps](https://github.com/lakshyaIsCool/disasterops)
**Decision support for floods, with a person in charge.** Small agents read satellite images, river
data, public posts, population and roads, then write one report. Every figure links to its evidence
and shows its range, and nothing is released until a person approves it.

- Flood mapping on a flood it never trained on: **0.46 IoU**, against 0.17 for a simple threshold
- Sorting public posts from that flood: **0.67 macro F1**, against 0.59 for a word-count model
- **263 automated tests** run on every change

`Python` `LangGraph` `PyTorch` `FastAPI` `PostGIS` `React`

</td>
</tr>
<tr>
<td width="45%" valign="top"><a href="https://github.com/lakshyaIsCool/RSICC-Project"><img src="assets/change-captioning.png" alt="Diagram: before and after images pass through ResNet-50 and a Transformer decoder that writes a caption"></a></td>
<td valign="top">

### [Change captioning](https://github.com/lakshyaIsCool/RSICC-Project)
**Describes in one sentence what changed between two satellite or aerial images.** A Transformer
decoder looks at the before image, the after image and the difference between them. A vision-language
model describes the same pair without any training on the dataset, so the two can be compared.

- Covers the whole path: dataset checks, training with early stopping, BLEU scoring and a web demo
- Trains on a reduced set of 1,000 image pairs, so it fits on a normal PC

`Python` `PyTorch` `ResNet-50` `Transformers` `Qwen2-VL` `Gradio`

</td>
</tr>
</table>

## Search, recommendations and text

<table>
<tr>
<td width="45%" valign="top"><a href="https://github.com/lakshyaIsCool/company-pdf-search-agent"><img src="assets/pdf-search.png" alt="PDF search finding a sample gate pass by its number"></a></td>
<td valign="top">

### [Company PDF Search](https://github.com/lakshyaIsCool/company-pdf-search-agent)
**Finds the right page in folders full of PDFs.** Search for an invoice number, a gate pass or a
material, and it shows the file, the page and the matching text. Scanned pages are read with OCR.

- Documents and the search index **stay on the computer**
- Files that have not changed are skipped when the index is updated

`Python` `Streamlit` `PyMuPDF` `Tesseract OCR` `SQLite`

</td>
</tr>
<tr>
<td width="45%" valign="top"><a href="https://github.com/lakshyaIsCool/Movie-Recommendation-Systems"><img src="assets/movie-similarity.png" alt="Bar chart of the five movies closest to The Dark Knight Rises"></a></td>
<td valign="top">

### [Movie Recommendation System](https://github.com/lakshyaIsCool/Movie-Recommendation-Systems)
**Pick a movie and get the five most similar ones.** It compares the plot, genres, keywords, cast and
director of about 4,800 movies, and can add posters and ratings from OMDb.

Made with [@indrajeet120](https://github.com/indrajeet120), who wrote most of the code.

`Python` `scikit-learn` `pandas` `Streamlit` `OMDb API`

</td>
</tr>
<tr>
<td width="45%" valign="top"><a href="https://github.com/lakshyaIsCool/spam-detection"><img src="assets/spam-detection.png" alt="The spam classifier marking a prize message as spam"></a></td>
<td valign="top">

### [Spam Detection](https://github.com/lakshyaIsCool/spam-detection)
**Tells spam from normal messages.** Several models were compared. The app uses Naive Bayes, which did not
block a single normal message in the test.

- **97.1% accuracy** on 1,034 test messages
- Caught **108 of 138** spam messages, with **no false alarms**

`Python` `scikit-learn` `NLTK` `TF-IDF` `Streamlit`

</td>
</tr>
</table>

## Tech stack

**Languages**<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)

**Machine learning**<br>
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)

**Apps and data**<br>
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

**Tooling**<br>
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)

<p align="center">
  <a href="https://lakshyaiscool.github.io">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/lakshya-pratap-singh-185780331/">LinkedIn</a> ·
  <a href="mailto:lakshyachandel08012005@gmail.com">Email</a> ·
  <a href="https://github.com/lakshyaIsCool?tab=repositories">All projects</a>
</p>
