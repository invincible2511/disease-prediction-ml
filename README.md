# family-doctor-disease-prediction

Final-year undergraduate group project (2023): a Flask web app that predicts the likelihood of diabetes, breast cancer, heart disease, kidney disease and liver disease from form inputs, and COVID-19 from a chest X-ray image.

This is the primary copy of the project. [Final-Year-Project](https://github.com/invincible2511/Final-Year-Project) holds an earlier upload of the same code.

The project is adapted from [Medibuddy: Smart Disease Predictor](https://github.com/kanchitank/Medibuddy-Smart-Disease-Predictor) by Kanchi Tank (MIT License, see `LICENSE`). The team (Ajinkya, Pratik, Dhiraj, Vaibhav) replaced its malaria and pneumonia predictors with a COVID-19 X-ray predictor, retrained the diabetes, heart, kidney and liver models, and reworked the site as "Family Doctor".

## What it does

- One page per condition with a form of clinical inputs (for example glucose, BMI and insulin for diabetes).
- `POST /predict` picks the model by the number of submitted fields, runs it and shows a positive or negative result page.
- `POST /covidpredict` takes an uploaded image, converts it to 36x36 grayscale and classifies it with a small Keras CNN.
- The notebooks in `notebooks/` contain the data exploration and model training for each condition, and `outputs/` holds the ROC curves and evaluation plots they produced.

| Condition | Model file | Model type |
| --- | --- | --- |
| Diabetes | `models/diabetes.pkl` | scikit-learn random forest, with BMI, insulin and glucose bands added as features |
| Breast cancer | `models/breast_cancer.pkl` | scikit-learn SVM |
| Heart disease | `models/heart.pkl` | scikit-learn random forest |
| Kidney disease | `models/kidney.pkl` | scikit-learn random forest |
| Liver disease | `models/liver.pkl` | scikit-learn SVM |
| COVID-19 (X-ray) | `models/covid.h5` | Keras CNN |

## Tech stack

Python, Flask, scikit-learn, TensorFlow/Keras, NumPy, Pillow, Jupyter, HTML/CSS templates. A `Procfile` for gunicorn is included from an earlier Heroku-style deployment.

## How to run

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
pip install scikit-learn==1.2.2    # needed to load the pickled models, missing from requirements.txt
python app.py                      # http://127.0.0.1:5000
```

The breast cancer model was pickled with scikit-learn 0.24.2, so newer versions may print a version warning when loading it.

## Project structure

```
app.py          Flask routes and prediction logic
models/         trained models (.pkl and .h5)
notebooks/      training notebooks, one per condition
Datasets/       CSV datasets used for training
outputs/        ROC curves and evaluation plots
templates/      Jinja2 pages, one per condition plus result pages
static/         logo and favicon
```

## Notes and limitations

- This is a student project for learning. Its predictions are not medical advice and the models have not been clinically validated.
- Models are loaded from disk on every request, and the model is chosen by counting form fields, which breaks if two forms ever have the same number of inputs.
- Input validation is minimal: a bare `except` turns any error into "Please enter valid data".
- `requirements.txt` omits scikit-learn, and the app runs with Flask's debug server by default (`debug=True`). There are no tests.
