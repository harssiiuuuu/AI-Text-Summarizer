# AI Text Summarizer

An AI-powered text summarization web application that uses a
fine-tuned T5 Transformer model to generate concise and meaningful
summaries of textual conversations.

The project combines Natural Language Processing (NLP), Deep
Learning, and web development to provide an interactive text
summarization experience.

## Project Objective

The primary objective of this project is to reduce lengthy
conversations into shorter summaries while preserving their
essential information and context.

## Key Features

- AI-powered text summarization
- Fine-tuned T5 Transformer model
- Abstractive text summarization
- FastAPI-based backend
- Interactive HTML-based user interface
- Automatic CPU, CUDA and Apple MPS device selection
- REST API-based architecture
- Large model weight management using Git LFS

## Technologies Used

| Technology | Purpose |
|------------|---------|
| Python | Core programming language |
| PyTorch | Deep learning framework |
| T5 Transformer | Text summarization model |
| Hugging Face Transformers | Model training and inference |
| FastAPI | Backend and REST API development |
| Uvicorn | ASGI web server |
| HTML | Frontend development |
| Jinja2 | HTML template rendering |
| Pandas | Dataset processing |
| Jupyter Notebook | Model development and training |
| Git LFS | Large model file management |

## Dataset

The project uses the SAMSum dataset, which consists of
conversations paired with human-written summaries.

The dataset is divided into three subsets:

- Training dataset
- Validation dataset
- Testing dataset

## Model Architecture

The project utilizes T5 (Text-to-Text Transfer Transformer),
an encoder-decoder Transformer architecture that treats
Natural Language Processing tasks as text-to-text problems.

The model is fine-tuned for dialogue summarization using
the SAMSum dataset.

## Application Workflow

1. The user enters text through the web interface.
2. FastAPI receives the input text.
3. The T5 tokenizer converts the text into tokens.
4. The fine-tuned T5 model processes the tokens.
5. The model generates a concise summary.
6. The generated summary is displayed to the user.

## Project Structure

```text
TEXTSUMMARIZERAPP/
│
├── saved_summary_model/
│   ├── config.json
│   ├── generation_config.json
│   ├── model.safetensors
│   ├── tokenizer.json
│   └── tokenizer_config.json
│
├── app.py
├── index.html
├── text_summarizer.ipynb
├── requirements.txt
├── .gitattributes
├── .gitignore
└── README.md
```

## Future Improvements

- Improve summarization accuracy and quality
- Add PDF and document summarization
- Support multilingual text summarization
- Add customizable summary lengths
- Improve the user interface
- Deploy the application on a cloud platform

## Learning Outcomes

Through this project, I gained practical experience in:

- Natural Language Processing
- Transformer architectures
- Transfer learning and model fine-tuning
- Text tokenization and preprocessing
- Deep learning model inference
- REST API development using FastAPI
- Frontend and backend integration
- Large model management using Git LFS

## Author

**Harsh Yadav**

Computer Science Engineering (Artificial Intelligence & Machine Learning)
