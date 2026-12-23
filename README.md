# SmartAssist | AI-Powered Customer Support & Laptop Recommendation System

SmartAssist is an AI-based system that combines an intelligent customer support chatbot with a laptop recommendation engine.

The project integrates Natural Language Processing (NLP), transformer-based language models, semantic embeddings, and conversational memory to understand customer requests, handle support-related queries, and recommend laptops based on user requirements.

The system also includes Telegram bot integration to provide an interactive interface for customer support and laptop recommendations.

---

## Project Features

### 1. Customer Support Intent Classification

SmartAssist uses transformer-based models to understand customer messages and identify their intent.

The implemented functionality includes:

- Customer intent classification using **DistilBERT**.
- Classification across 27 customer-support intent categories.
- Text preprocessing and tokenization.
- Fine-tuning a pretrained transformer model.
- Evaluation using accuracy and classification reports.
- Experimentation with different learning rates.
- Comparison between DistilBERT and BERT-base.
- Layer-freezing experiments.
- Five-fold cross-validation using KFold.

### 2. Intelligent Laptop Recommendation System

The system analyzes user requirements and recommends laptops from the available dataset.

It supports extracting and processing criteria such as:

- Budget and brand.
- Screen size and resolution.
- RAM and storage type.
- Operating system.
- Laptop weight.
- CPU and GPU preferences.
- Intended usage category.

The recommendation process includes:

- Laptop dataset preprocessing.
- Conversion of laptop specifications into structured features.
- Usage-category classification.
- Filtering laptops according to user requirements.
- Ranking matching devices.
- Displaying laptop specifications and estimated prices.

### 3. Semantic Laptop Search

In addition to criteria-based filtering, SmartAssist implements semantic search to identify laptops that are similar to a user's natural-language description.

The process uses:

- DistilBERT embeddings.
- BERT-base embeddings for comparison.
- Text representations of laptop specifications.
- Cosine Similarity to measure semantic similarity.
- Retrieval of the top matching laptops.

### 4. Conversational Memory

The chatbot maintains conversation-related information for each user through an in-memory conversation dictionary.

This allows it to:

- Maintain conversational context.
- Handle multi-step interactions.
- Remember previously provided search criteria.
- Continue certain order-related interactions.
- Process follow-up messages.

### 5. Telegram Bot Integration

The project includes Telegram bot implementations that connect the chatbot functionality to a messaging interface.

The interactive version provides menu-based navigation for:

- Order management.
- Laptop recommendations.
- Payment and refunds.
- Delivery and shipping.
- Account support.
- Similar laptop searches.

Users can also send normal text messages instead of selecting menu options.

---

## Machine Learning Models

| Model | Application |
|---|---|
| DistilBERT | Customer intent classification |
| BERT-base | Comparative intent classification |
| DistilBERT embeddings | Semantic laptop representation and search |
| BERT-base embeddings | Embedding performance comparison |

The notebook includes experiments comparing model accuracy, parameter counts, and embedding extraction performance.

---

## Datasets

### Customer Support Dataset

The project uses the Bitext Generative AI Chatbot Customer Support dataset.

| Property | Value |
|---|---:|
| Total records | 26,872 |
| Intent categories | 27 |
| Training samples | 21,497 |
| Validation samples | 5,375 |
| Train/validation split | 80% / 20% |

The dataset contains customer instructions and corresponding intent labels. Missing values are removed before processing.

The train/validation split uses stratification to preserve the distribution of intent classes.

Dataset source: [Bitext Customer Support Dataset](https://www.kaggle.com/datasets/bitext/bitext-gen-ai-chatbot-customer-support-dataset)

### Laptop Dataset

The laptop recommendation component uses the cleaned laptop dataset downloaded through KaggleHub.

It contains laptop specifications used for filtering, description generation, and semantic recommendation.

Dataset source: [Cleaned Laptop Dataset](https://www.kaggle.com/datasets/xzsh440/cleaned-laptop-dataset)

---

## Methodology

The notebook follows these main stages:

1. **Data Acquisition:** Downloading customer-support and laptop datasets.
2. **Data Preprocessing:** Cleaning data, encoding intent labels, and preparing laptop specifications.
3. **Intent Classification:** Fine-tuning DistilBERT for customer-support intent recognition.
4. **Model Evaluation:** Evaluating classification performance and generating classification reports.
5. **Model Comparison:** Comparing DistilBERT and BERT-base.
6. **Layer Freezing:** Experimenting with partially frozen DistilBERT layers.
7. **Cross-Validation:** Evaluating the layer-freezing experiment using five-fold KFold.
8. **Laptop Processing:** Extracting and preparing structured laptop features.
9. **Recommendation:** Filtering and ranking laptops based on extracted user criteria.
10. **Semantic Search:** Generating embeddings and retrieving similar laptops using Cosine Similarity.
11. **Conversational Interaction:** Managing user context and multi-step chatbot interactions.
12. **Telegram Integration:** Connecting chatbot functionality to Telegram.

---

## Technologies & Libraries

- Python
- PyTorch
- Hugging Face Transformers
- DistilBERT
- BERT-base
- Pandas
- NumPy
- Scikit-learn
- Hugging Face Datasets
- KaggleHub
- Joblib
- python-telegram-bot
- nest_asyncio
- Google Colab

---

## Project Structure

```text
SmartAssist/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── notebooks/
│   └── SmartAssist.ipynb
│
└── docs/
    ├── SmartAssist_Project_Report.pdf
    └── SmartAssist_Presentation.pdf
```

---

## Installation & Execution

The project notebook was developed using **Google Colab** and relies on its environment for certain operations.

### 1. Open the Notebook

Open `notebooks/SmartAssist.ipynb` in Google Colab.

### 2. Install Dependencies

Install the libraries listed in `requirements.txt` and any additional packages required by the notebook.

### 3. Configure Dataset Access

The notebook uses KaggleHub to download the required datasets.

Ensure that the required Kaggle access configuration is available in the Colab environment.

### 4. Execute the Notebook

Run the notebook cells in their intended order, since later stages depend on models, datasets, variables, and functions created in earlier stages.

### 5. Google Drive Integration

The notebook includes Google Drive mounting and uses it to save the trained model, tokenizer, label encoder, and processed results.

### 6. Telegram Configuration

For Telegram integration, add a secret named:

`TELEGRAM_BOT_TOKEN`

to Google Colab Secrets and enable notebook access to the secret.

Do not publish private tokens or credentials in the repository.

---

## Model Evaluation & Experiments

The notebook implements several evaluation and comparison experiments:

- DistilBERT intent-classification evaluation.
- BERT-base intent-classification evaluation.
- Learning-rate experimentation.
- Comparison of model accuracy and parameter counts.
- Layer-freezing experiments.
- Five-fold cross-validation.
- Comparison of DistilBERT and BERT-base embedding extraction time.

The numerical results are generated by executing the corresponding notebook cells and depend on the runtime environment and experiment configuration.

---

## Documentation

Additional project documentation is available in the `docs/` directory:

- **Project Report:** Detailed academic documentation of the project.
- **Presentation:** Project overview and presentation material.

---

## Important Notes

- The repository contains the project notebook and supporting academic documentation.
- The notebook is designed for Google Colab and uses Google Colab-specific services.
- Dataset access and Telegram integration require their respective configurations.
- The exchange-rate conversion in the laptop-processing code uses a fixed value defined in the notebook.
- Cross-validation and model-comparison results should be interpreted according to the implemented experimental settings.
- The project is presented as an academic implementation and does not claim production deployment.

---

## Project Purpose

SmartAssist demonstrates the application of transformer-based NLP models in customer-support automation and semantic product recommendation.

By combining intent classification, conversational memory, structured filtering, semantic similarity, and Telegram integration, the project brings together multiple AI techniques in one practical system.

