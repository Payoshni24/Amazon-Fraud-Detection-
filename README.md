# Amazon Fraud Detection using WGAN-GP

This project implements **fraud detection** on Amazon-like financial transaction data using a **Wasserstein GAN with Gradient Penalty (WGAN-GP)** for fraud data augmentation and a **Random Forest classifier** for detection.

## Project Structure
```
├── src/                  # Source code (main pipeline)
├── notebooks/            # Jupyter notebooks for experiments
├── data/                 # Dataset storage
├── models/               # Trained models
├── outputs/              # Logs and evaluation metrics
├── figures/              # Plots and visualizations
├── README.md             # Project description
├── requirements.txt      # Python dependencies
├── LICENSE               # License file (MIT)
├── .gitignore            # Ignore unnecessary files
```

## Setup
```bash
git clone <repo_url>
cd Amazon_Fraud_Detection_GAN
pip install -r requirements.txt
```

## Usage
- Place dataset inside `data/`
- Run the notebook: `notebooks/Amazon_Fraud_GAN_Notebook.ipynb`
- Or execute pipeline: `python src/amazon_fraud_gan.py`

## License
MIT License
