# 📰 T5 News Summarization

This project fine-tunes a **T5-small model** on the **CNN/DailyMail dataset** to generate concise summaries of long news articles. It uses Hugging Face Transformers and was trained in Kaggle.

## Features
- Fine-tuned T5-small for abstractive summarization  
- Data preprocessing with tokenization  
- Training & evaluation using Hugging Face Trainer  
- Example inference included  

## Project Files
- `t5-news-summarization.ipynb` → Notebook with training and testing  
- `requirements.txt` → Dependencies  
- `README.md` → Project description  

## Installation
```bash
pip install -r requirements.txt
```

## Usage
Open the notebook in Kaggle or Jupyter and run all cells. Provide any news article text to generate a summary.

## Example
**Input:**  
"Apple unveiled its latest iPhone 15 lineup at a special event in Cupertino on Tuesday. 
The new phones feature a titanium frame, improved cameras, and the long-awaited USB-C charging port, 
which replaces Apple’s proprietary Lightning connector after more than a decade. 
CEO Tim Cook said the change was driven by both customer demand and new European regulations requiring a universal charging standard. 
The iPhone 15 Pro models will also include the new A17 Bionic chip, making them the most powerful iPhones to date. 
Pre-orders begin Friday, and the devices will be available in stores next week."

**Output:**  
"Apple unveiled its latest iPhone 15 lineup at a special event in Cupertino on Tuesday . The new phones feature a titanium frame, improved cameras, and the long-awaited USB-C charging port ."

## Live Notebook
[Kaggle Notebook Link](https://www.kaggle.com/code/aaradhya2169/t5-news-summarization)

## Future Improvements
- Fine-tune on larger datasets or for more epochs
- Experiment with bigger models (T5-base / T5-large)

## Project Type
NLP, Transformers, Summarization

