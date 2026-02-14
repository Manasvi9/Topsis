# TOPSIS – Technique for Order Preference by Similarity to Ideal Solution

This project provides a Python implementation of the TOPSIS multi-criteria
decision-making method. It is distributed as an installable package and
can be executed through a command line interface.

Available on PyPI:  
https://pypi.org/project/Topsis-Manasvi-102317206/

---

## Features

- Accepts input data in CSV format
- User-defined weights
- Supports positive (+) and negative (-) impacts
- Calculates TOPSIS score
- Generates ranking of alternatives
- Simple CLI usage
- Installable from PyPI

---

## Installation

Install directly from PyPI:

```bash
pip install topsis-manasvi-102317206
```

---

## How to Run

```bash
topsis <InputDataFile> <Weights> <Impacts> <OutputFile>
```

Example:

```bash
topsis data.csv "1,1,1,2" "+,+,-,+" result.csv
```

If the command is not available in your system PATH, use:

```bash
python -m topsis.topsis data.csv "1,1,1,2" "+,+,-,+" result.csv
```

---

## Input File Format

The input CSV must follow this structure:

- Column 1 → Alternative names (non-numeric)
- Remaining columns → Numeric criteria values

Example:

```
Model,A,B,C,D
M1,250,16,12,5
M2,200,16,8,3
M3,300,32,16,4
```

---

## Output

The program generates an output CSV containing:

- Original data
- Topsis Score
- Rank (1 = best)

---

## Method Summary

TOPSIS works by:

1. Normalizing the decision matrix  
2. Applying weights  
3. Determining ideal best and worst  
4. Computing distances  
5. Ranking based on relative closeness  

---

## Author

Manasvi

---

## Project Structure

```
setup.py
requirements.txt
README.md
topsis/
   __init__.py
   topsis.py
```
