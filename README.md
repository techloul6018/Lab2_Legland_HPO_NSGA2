# Lab 2 – When does an evolutionary algorithm beat the classic methods?
**Evolutionary Machine Learning · S. Ben Hamida · IAD-5 ESILV · 2026-2027**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/techloul6018/Lab2_Legland_HPO_NSGA2/blob/main/Lab2_HPO_NSGA2_student.ipynb)

`Lab2_HPO_NSGA2_student.ipynb`: completed notebook (all `TODO` cells, answers Q1–Q8, executed outputs).
- Part 1: tuning an MLP (6 hyperparameters) with a genetic algorithm (`GASearchCV`) vs random search, same budget (135 evaluations).
- Part 2: two-objective feature selection (accuracy vs number of features) with NSGA-II (Optuna) vs filters, RFE, forward selection and random search.

Note: the install cell pins `scikit-learn<1.10` (scikit-learn 1.10 removed APIs used by the lab).
