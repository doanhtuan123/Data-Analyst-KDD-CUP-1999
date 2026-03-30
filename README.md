# Data Analyst - KDD Cup 1999

Data analysis and machine learning on the KDD Cup 1999 network intrusion detection dataset.

## Features
- Exploratory Data Analysis
- Feature engineering and preprocessing
- ML model training and evaluation
- Flask web prediction interface
- OpenSearch integration

## Setup

### 1. Clone
`ash
git clone https://github.com/doanhtuan123/Data-Analyst-KDD-CUP-1999.git
cd Data-Analyst-KDD-CUP-1999
```

### 2. Virtual environment
`ash
python -m venv .venv
.venv\Scripts\activate
```

### 3. Install dependencies
`ash
pip install -r requirements.txt
```

### 4. Configure .env
`env
OPENDISTROES_ADDRESS=localhost
OPENDISTROES_PORT=9200
OPENDISTROES_USERNAME=admin
OPENDISTROES_PASSWORD=admin
```

### 5. Run
`ash
python app.py
```

## Tech Stack
- Python 3.8+, Flask 3.0.3, OpenSearch, scikit-learn, pandas

## Dataset
KDD Cup 1999 - network intrusion detection (~5M records, 22 attack types)

http://kdd.ics.uci.edu/databases/kddcup99/kddcup99.html

## License
MIT