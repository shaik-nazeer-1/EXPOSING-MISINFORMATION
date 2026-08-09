# EXPOSING-MISINFORMATION
# 🧠 Exposing Misinformation — AI Fact Checker

An AI-powered web application that analyzes user-provided claims and determines whether they are **REAL, FAKE, or UNKNOWN** by comparing the claim with current news articles and using an LLM-based fact-checking approach.

## 📌 Project Overview

**Exposing Misinformation** is designed to help users identify potentially misleading or false information.

The application:

1. Accepts a claim from the user.
2. Searches for relevant news articles using the **Serper News API**.
3. Extracts text features from the retrieved news.
4. Uses **Ollama with Qwen 2.5 14B** to analyze the relationship between the claim and the news articles.
5. Classifies each article as:

   * **SUPPORTS** — supports the claim
   * **REFUTES** — contradicts the claim
   * **NOT_ADDRESSED** — does not provide enough information
6. Aggregates the article-level results.
7. Produces a final verdict:

   * 🟢 **REAL**
   * 🔴 **FAKE**
   * 🟡 **UNKNOWN**
8. Displays the verdict, confidence score, and evidence analysis in a web interface.

---

## ✨ Features

* 🔍 **Claim-based fact checking**
* 📰 **Real-time news retrieval**
* 🤖 **LLM-powered claim analysis**
* 📊 **Confidence score**
* 🧠 **Text analysis features**
* 🌐 **Flask web application**
* 📑 **Article-by-article evidence analysis**
* 🎨 **Modern responsive web interface**

---

## 🏗️ System Architecture

```text
                    User
                     │
                     ▼
             ┌─────────────────┐
             │   Web Interface  │
             │ HTML / CSS / JS  │
             └────────┬────────┘
                      │
                 User Claim
                      │
                      ▼
             ┌─────────────────┐
             │   Flask Backend  │
             │     app.py       │
             └────────┬────────┘
                      │
              Search News Articles
                      │
                      ▼
             ┌─────────────────┐
             │ Serper News API │
             └────────┬────────┘
                      │
                 News Articles
                      │
          ┌───────────┴───────────┐
          ▼                       ▼
   Text Feature Analysis     LLM Analysis
          │                       │
          │              Ollama / Qwen 2.5
          │                       │
          └───────────┬───────────┘
                      ▼
             ┌─────────────────┐
             │ Verdict Analysis │
             └────────┬────────┘
                      │
             REAL / FAKE / UNKNOWN
                      │
                      ▼
                Web Interface
```

---

## 🛠️ Technologies Used

### Backend

* Python
* Flask
* Requests
* Ollama
* PyTorch

### Artificial Intelligence / NLP

* Qwen 2.5 14B
* Hugging Face Transformers
* GPT-2
* Toxic-BERT
* NLTK VADER
* TextStat
* SciPy

### Frontend

* HTML5
* CSS3
* JavaScript

### News Retrieval

* Serper News API

### Data

The project also contains several datasets used for experimentation and analysis:

* `Fake.csv`
* `True.csv`
* `crowdsourced.csv`
* `all_sentences.csv`
* `groundtruth.csv`
* `generative_ai_misinformation_dataset.csv`

---

## 📂 Project Structure

```text
EXPOSING-MISINFORMATION/
│
├── app.py
│
├── templates/
│   └── index.html
│
├── static/
│   ├── style.css
│   └── script.js
│
├── Fake.csv
├── True.csv
├── crowdsourced.csv
├── all_sentences.csv
├── groundtruth.csv
├── generative_ai_misinformation_dataset.csv
│
├── news misinformation.ipynb
├── llm.ipynb
└── Untitled.ipynb
```

---

## ⚙️ How the Application Works

### Step 1 — Enter a Claim

The user enters a statement into the web application.

Example:

```text
A new technology has been approved by the government.
```

### Step 2 — Search for News

The application sends the claim to the **Serper News API** and retrieves relevant news articles.

### Step 3 — Extract Text Features

The application analyzes the article title and snippet using several NLP features:

* Readability score
* Sentiment score
* Toxicity score
* Synthetic text probability
* Text length

### Step 4 — AI Analysis

The retrieved article and user claim are provided to the local **Qwen 2.5 14B model through Ollama**.

The model determines whether the article:

```text
SUPPORTS
REFUTES
NOT_ADDRESSED
```

### Step 5 — Final Verdict

The application aggregates the results from multiple articles.

For example:

```text
SUPPORTS: 1
REFUTES: 4
NOT_ADDRESSED: 0
```

The system may produce:

```text
FINAL VERDICT: FAKE
CONFIDENCE: 80%
```

### Step 6 — Display Evidence

The web interface displays:

* Final verdict
* Confidence
* Related articles
* AI reasoning
* Relationship between each article and the claim

---

## 🚀 Installation

### 1. Clone the repository

```bash
git clone https://github.com/shaik-nazeer-1/EXPOSING-MISINFORMATION.git
```

### 2. Open the project

```bash
cd EXPOSING-MISINFORMATION
```

### 3. Create a virtual environment

Windows:

```powershell
python -m venv venv
```

Activate it:

```powershell
venv\Scripts\activate
```

### 4. Install dependencies

Install the required Python libraries:

```bash
pip install flask requests ollama torch textstat nltk transformers scipy
```

---

## 🤖 Install and Run Ollama

Install Ollama and download the Qwen model used by the application.

```bash
ollama pull qwen2.5:14b
```

Start Ollama before running the Flask application.

The model configured in the project is:

```text
qwen2.5:14b
```

---

## 🔑 Configure Serper API

The application requires a **Serper API key** for retrieving news.

Set the API key as an environment variable.

### Windows PowerShell

```powershell
$env:SERPER_API_KEY="YOUR_SERPER_API_KEY"
```

Then run the application.

> **Important:** Never commit your real API key to GitHub. Store API keys in environment variables or a `.env` file that is included in `.gitignore`.

---

## ▶️ Run the Application

Run:

```bash
python app.py
```

The Flask server will start on:

```text
http://localhost:5000
```

Open this address in your browser.

---

## 🖥️ Example Workflow

```text
Enter Claim
     ↓
Verify Claim
     ↓
Search Relevant News
     ↓
Analyze Articles
     ↓
LLM Claim Verification
     ↓
Aggregate Results
     ↓
REAL / FAKE / UNKNOWN
     ↓
Display Evidence & Confidence
```

---

## 📊 Verdict Logic

The system compares the number of supporting and refuting articles.

### REAL

If supporting evidence is greater than refuting evidence:

```text
SUPPORTS > REFUTES
```

### FAKE

If refuting evidence is greater:

```text
REFUTES > SUPPORTS
```

### UNKNOWN

If there is no clear majority:

```text
SUPPORTS = REFUTES
```

---

## 🔬 NLP Features

The application uses several supporting text-analysis signals.

### Readability Score

Measures how easy the article text is to read using the Flesch Reading Ease score.

### Sentiment Analysis

Uses **VADER** to calculate the sentiment of the text.

### Toxicity Detection

Uses **Toxic-BERT** to estimate toxic language.

### Synthetic Text Detection

Uses GPT-2 perplexity as an auxiliary signal for estimating whether text has characteristics associated with synthetic/generated text.

> These features are supporting signals; the primary claim/article relationship is determined by the LLM analysis.

---

## 📓 Notebooks

The project contains Jupyter notebooks for experimentation and analysis:

```text
news misinformation.ipynb
llm.ipynb
Untitled.ipynb
```

These notebooks can be used to explore datasets, NLP processing, misinformation analysis, and LLM-based experiments.

---

## ⚠️ Limitations

This system should be treated as an **AI-assisted fact-checking tool**, not an absolute authority.

Possible limitations include:

* News search results may be incomplete.
* Search results can contain unreliable sources.
* LLM predictions can sometimes be incorrect.
* The system depends on the availability of the news API.
* Local LLM performance depends on available hardware.
* GPT-2 perplexity is not a definitive AI-generated-text detector.
* A claim may require domain-specific or primary-source verification.

Users should verify important claims using trustworthy primary sources.

---

## 🔮 Future Enhancements

Potential improvements include:

* Source credibility scoring
* Multi-source fact verification
* Better claim decomposition
* Evidence ranking
* Citation extraction
* Database storage of previous claims
* User authentication
* Fact-check history
* Advanced misinformation classification models
* Multilingual claim verification
* Explainable AI visualizations
* Integration with trusted fact-checking organizations
* Improved confidence calibration

---

## 🎯 Project Goal

The main goal of **Exposing Misinformation** is to provide an accessible AI-based tool that helps users evaluate online claims by combining:

**News Retrieval + NLP Features + Large Language Models + Evidence Analysis**

The project demonstrates how modern AI technologies can be combined to assist users in identifying potentially misleading information.

---

## 👨‍💻 Author

**Shaik Nazeer**

GitHub:
https://github.com/shaik-nazeer-1

Repository:
https://github.com/shaik-nazeer-1/EXPOSING-MISINFORMATION

---

## 📜 Disclaimer

This project is intended for **educational and research purposes**. The generated verdicts should not be considered definitive proof that a claim is true or false. Always consult reliable and authoritative sources for important information.
