# PCR Primer Designer

Suggests and ranks PCR primer pairs to amplify a selected region of a sequence.

**Status:** in progress · Level 2 · Libraries and web apps · Project 6 of my [bioinformatics portfolio](https://github.com/ElpidioG?tab=repositories)

**Live demo:** coming soon

## Features

- [ ] Select the target region of a pasted sequence
- [ ] Generate forward and reverse primer candidates (18–25 bases)
- [ ] Score by melting temperature, GC content, GC clamp and repeats
- [ ] Ranked primer pairs with the reasoning for each score

## Tech stack

- Python 3
- Streamlit
- Biopython
- pandas
- pytest

**Concepts:** Melting temperature, reverse complement, rule-based scoring

## Run locally

```bash
git clone https://github.com/ElpidioG/pcr-primer-designer.git
cd pcr-primer-designer
pip install -r requirements.txt
streamlit run app.py
```

Run the tests with `pytest`.

## Project structure

```
pcr-primer-designer/
├── app.py              # Streamlit app
├── data/               # sample input files
├── tests/              # pytest tests
├── requirements.txt
└── README.md
```

## What I learned

_To be written when the project is finished._

## Author

**Elpidio Marquez** · [Portfolio](https://elpidiomarquez.com/) · [LinkedIn](https://www.linkedin.com/in/elpidio-guillermo-marquez-166bb3241/) · [GitHub](https://github.com/ElpidioG)
