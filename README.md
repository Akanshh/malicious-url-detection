# Malicious URL Detection

Classifies URLs as malicious or safe using features taken from the URL text, without visiting the site.

## Approach
- Features: length, special characters, suspicious keywords, IP-based domains
- Models: Random Forest and XGBoost
- Dataset: 650K+ labelled URLs (not included because of size)

## Results
- Random Forest: 84.3% accuracy
- XGBoost: 81.9% accuracy

## Tools
Python, pandas, scikit-learn, XGBoost
