# Loan Approval Predictor (Flask + Machine Learning)

🇬🇧 [English](#-english) · 🇮🇹 [Italiano](#-italiano)

---

## 🇬🇧 English

### Description

A Flask web app that uses a trained scikit-learn model to predict whether a mortgage application would be approved. Built as a final project for a Programming 2 course.

### Features

- Application form
- Real-time prediction
- Separate approval and rejection pages

### Tech stack

Python 3 · Flask · scikit-learn · pandas · joblib · Jinja2

### Project structure

```text
requirements.txt
restful/
├── mutual.py               # Flask app and prediction
├── modello_mutuo.joblib    # Trained model
└── templates/              # index, success, fail
```

### Requirements

Python 3 and the versions listed in `requirements.txt`.

### Installation and usage

```bash
git clone https://github.com/pierfrancescoblancato/mortgage_app_flask.git
cd mortgage_app_flask
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python restful/mutual.py
```

Run it from the main folder, because the model path is relative to it. Then open http://127.0.0.1:5000.

### How it works

1. The user fills in the form.
2. Flask converts the fields to the expected types (for example `3+` dependents becomes `3`).
3. The data goes into a pandas DataFrame.
4. The model returns the prediction.
5. The user is redirected to the approval or rejection page.

The model is a scikit-learn `Pipeline`: median imputation and `StandardScaler` for numbers, most-frequent imputation and `OneHotEncoder` for categories, then `LogisticRegression`.

### Notes and known issues

- Educational model: do not use it for real credit decisions.
- Invalid input brings back the form without an error message.

### License

Educational project.

---

## 🇮🇹 Italiano

### Descrizione

Web app Flask che usa un modello scikit-learn addestrato per prevedere se una richiesta di mutuo verrebbe approvata. Progetto finale del corso di Programmazione 2.

### Funzionalità

- Form di richiesta
- Previsione in tempo reale
- Pagine distinte per approvazione e rifiuto

### Tecnologie

Python 3 · Flask · scikit-learn · pandas · joblib · Jinja2

### Struttura del progetto

```text
requirements.txt
restful/
├── mutual.py               # App Flask e previsione
├── modello_mutuo.joblib    # Modello addestrato
└── templates/              # index, success, fail
```

### Requisiti

Python 3 e le versioni indicate in `requirements.txt`.

### Installazione e avvio

```bash
git clone https://github.com/pierfrancescoblancato/mortgage_app_flask.git
cd mortgage_app_flask
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python restful/mutual.py
```

Avvia dalla cartella principale, perché il percorso del modello è relativo a questa. Poi apri http://127.0.0.1:5000.

### Come funziona

1. L'utente compila il form.
2. Flask converte i campi nei tipi attesi (per esempio `3+` figli diventa `3`).
3. I dati vengono messi in un DataFrame pandas.
4. Il modello restituisce la previsione.
5. L'utente viene reindirizzato alla pagina di approvazione o di rifiuto.

Il modello è una `Pipeline` di scikit-learn: imputazione con mediana e `StandardScaler` per i numeri, imputazione con valore più frequente e `OneHotEncoder` per le categorie, poi `LogisticRegression`.

### Note e problemi noti

- Modello didattico: non usarlo per decisioni di credito reali.
- Con dati non validi si torna al form senza un messaggio di errore.

### Licenza

Progetto didattico.

---

## Contacts · Contatti

**Pierfrancesco Blancato**

- 📧 Email: [pierfrancescoblancato@gmail.com](mailto:pierfrancescoblancato@gmail.com)
- 💼 LinkedIn: [pierfrancesco-blancato](https://www.linkedin.com/in/pierfrancesco-blancato/)
- 🐙 GitHub: [pierfrancescoblancato](https://github.com/pierfrancescoblancato)
