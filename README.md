# Automatic Text Summarization using NLP

## Project Overview
This project implements an Automatic Text Summarization system using Python and Natural Language Processing (NLP).

It extracts the content of a Wikipedia article about sports cars, processes the text, identifies important sentences using word frequency, and generates a concise summary automatically.

## Project Objective
The main objective is to reduce lengthy articles into shorter summaries while preserving the important information.

## Technologies Used
- Python
- Natural Language Processing (NLP)
- NLTK
- BeautifulSoup
- urllib
- Jupyter Notebook / VS Code

## Python Libraries
- `nltk` – Text processing and tokenization.
- `beautifulsoup4` – Extracting text from HTML webpages.
- `urllib` – Fetching webpage content.
- `PorterStemmer` – Reducing words to their root forms.
- `stopwords` – Removing common English words.

## Project Workflow
1. Fetch article content from a Wikipedia URL.
2. Extract paragraphs using BeautifulSoup.
3. Tokenize the article into individual words and sentences.
4. Remove common English stopwords.
5. Apply stemming using PorterStemmer.
6. Calculate word frequencies.
7. Calculate sentence importance scores.
8. Calculate the average sentence score.
9. Generate the final summary using a score threshold.

## Project Structure
```text
Automatic-Text-Summarization-NLP/
│
├── text_summarization.py
├── README.md
├── requirements.txt
│
└── screenshots/
    └── output.png
```

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/Automatic-Text-Summarization-NLP.git
```

Navigate to the project folder:

```bash
cd Automatic-Text-Summarization-NLP
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

Download the required NLTK datasets:

```python
import nltk

nltk.download('punkt')
nltk.download('punkt_tab')
nltk.download('stopwords')
```

## How to Run

Run the Python file:

```bash
python text_summarization.py
```

The program fetches the article from Wikipedia and prints the generated summary.

## Algorithm Used
This project uses an extractive summarization approach based on word frequency.

- Words appearing frequently are assigned higher importance.
- Sentences are scored based on the importance of their words.
- Sentences with scores above the selected threshold are included in the summary.

## Output
The program generates a shorter version of the original Wikipedia article by selecting important sentences.

Refer to the `screenshots/output.png` file for an example of the program output.

## Applications
- News article summarization
- Research paper summarization
- Document summarization
- Website content summarization
- Information extraction

## Future Improvements
- Add a graphical user interface (GUI).
- Allow users to upload TXT and PDF files.
- Support multiple languages.
- Improve sentence scoring and summarization accuracy.
- Explore transformer-based summarization models.

## Author
DIVYA DEVARASHETTI

## License
This project is created for educational and learning purposes.
