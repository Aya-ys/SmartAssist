# SmartAssist – Intelligent Assistant for an Online Laptop Store

SmartAssist is an NLP-powered customer-support assistant for an online laptop store. It classifies customer intents, handles common store-support questions, and recommends laptops based on users' requirements and semantic similarity.

> **Academic project evaluation: 90/100**  
> Academic year: 2025–2026  
> Latakia University – Faculty of Informatics Engineering

## My Contribution

I worked on the end-to-end project implementation and its academic deliverables, including model experimentation, the laptop recommendation pipeline, chatbot functionality, theoretical documentation, and the final presentation.

## Main Features

- Customer-intent classification using a fine-tuned DistilBERT model.
- Experimental comparison with BERT-base.
- Experiments with learning rates, partial encoder freezing, and five-fold cross-validation.
- Laptop data preparation and feature-based filtering.
- Semantic product representations (embeddings) and cosine-similarity search.
- Conversational handling for laptop recommendations and common customer-service requests.
- Optional Telegram bot interface.

## Technologies

Python · PyTorch · Hugging Face Transformers · Hugging Face Datasets · scikit-learn · pandas · NumPy · KaggleHub · python-telegram-bot

## Repository Structure

```text
SmartAssist/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── SmartAssist.ipynb
└── docs/
    ├── SmartAssist_Project_Report.pdf
    └── SmartAssist_Presentation.pdf
```

## Datasets

The notebook downloads the datasets from KaggleHub:

- `bitext/bitext-gen-ai-chatbot-customer-support-dataset`
- `xzsh440/cleaned-laptop-dataset`

You may need to configure Kaggle access in your environment before running the notebook.

## Running the Notebook

The submitted notebook was originally developed for Google Colab and includes Colab-specific cells for Google Drive and Colab Secrets. The training stages also download pretrained Transformer models and datasets, so an internet connection is required.

1. Open `notebooks/SmartAssist.ipynb` in Google Colab or Jupyter.
2. Install the dependencies listed in `requirements.txt`.
3. Configure Kaggle access if prompted.
4. Run the notebook cells in order.
5. For the optional Telegram integration, configure a bot token as an environment secret named `TELEGRAM_BOT_TOKEN`. Never commit a real token to GitHub.

**Note:** The notebook is provided as the original project notebook. Some paths and secret retrieval cells are Colab-specific and may need adaptation outside Colab.

## Experimental Notes

The notebook contains experiments comparing DistilBERT and BERT-base for intent classification and product-embedding extraction. Reported values should be taken from the executed notebook outputs and project report; results can vary with the runtime, hardware, and package versions.

## Academic Documentation

The `docs/` directory contains the project report and presentation supplied with the project.

## Security

Do not upload API keys, Telegram bot tokens, private credentials, personal data, or downloaded datasets unless you have checked their licenses and removed sensitive information.
