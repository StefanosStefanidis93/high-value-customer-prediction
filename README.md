# Πρόβλεψη Πελατών Υψηλής Αξίας με Logistic Regression

## Περίληψη

Ανάπτυξη μοντέλου ταξινόμησης για την πρόβλεψη πελατών υψηλής αξίας (High Value Customers) βασισμένο σε δεδομένα ηλεκτρονικού λιανεμπορίου. Το μοντέλο επιτυγχάνει **94.5% ακρίβεια** και **AUC 0.987**, δείχνοντας εξαιρετική ικανότητα διάκρισης.

---

## Στόχος

Δοθέντων ιστορικών δεδομένων συναλλαγών (2009–2011), να εντοπιστούν οι πελάτες που βρίσκονται στο ανώτερο 25% εσόδων — οι λεγόμενοι **High Value Customers**.

---

## Dataset

- **Πηγή:** [UCI Online Retail II Dataset](https://archive.ics.uci.edu/ml/datasets/Online+Retail+II)
- **Μέγεθος:** 1.067.371 συναλλαγές, 5.942 μοναδικοί πελάτες
- **Περίοδος:** Δεκέμβριος 2009 – Δεκέμβριος 2011
- **Χώρα:** Κυρίως Ηνωμένο Βασίλειο

---

## Δομή Εργασίας

| Task | Περιγραφή |
|------|-----------|
| **A1** | Φόρτωση & καθαρισμός δεδομένων, δημιουργία μεταβλητής στόχου |
| **A2** | Feature Engineering — RFM features, χρονικές μεταβλητές |
| **B1** | Εκπαίδευση Logistic Regression (Pipeline με StandardScaler) |
| **B2** | Confusion Matrix για train και test set |
| **B3** | Μετρικές αξιολόγησης: Accuracy, Recall, Specificity, Precision |
| **B4** | Odds Ratios & Confidence Intervals με statsmodels |
| **C1** | ROC Curves για train και test set |
| **C2** | Υπολογισμός AUC |
| **C3** | Βέλτιστο threshold μέσω Youden's J Statistic |
| **D1** | Weight of Evidence (WOE) ανά μεταβλητή |
| **D2** | Information Value (IV) — κατηγοριοποίηση μεταβλητών |
| **D3** | Βελτιστοποιημένο μοντέλο με επιλεγμένα features (IV > 0.10) |
| **E1** | Correlation Heatmap |
| **E2** | Variance Inflation Factor (VIF) |

---

## Αποτελέσματα

### Αρχικό Μοντέλο (9 features)
| Μετρική | Train | Test |
|---------|-------|------|
| Accuracy | 94.45% | 94.50% |
| AUC | 0.9869 | 0.9865 |

### Βελτιστοποιημένο Μοντέλο (5 features — IV > 0.10)
| Μετρική | Train | Test |
|---------|-------|------|
| Accuracy | 93.99% | 94.56% |
| AUC | 0.9864 | 0.9867 |

### Βέλτιστο Threshold (Youden's J)
- **Threshold:** 0.241
- **Sensitivity:** 97.09%
- **Specificity:** 92.97%

### Σημαντικότερες Μεταβλητές (κατά IV)
1. `TotalQuantity` — IV: 6.76
2. `Frequency` — IV: 4.21
3. `ActiveMonths` — IV: 3.94
4. `Recency` — IV: 1.14
5. `AverageOrderValue` — IV: 1.09

---

## Τεχνολογίες

- **Python 3.14**
- `pandas`, `numpy` — επεξεργασία δεδομένων
- `scikit-learn` — μοντελοποίηση & αξιολόγηση
- `statsmodels` — Odds Ratios, Confidence Intervals, VIF
- `matplotlib`, `seaborn` — οπτικοποίηση

---

## Αρχεία

```
├── model optimisation project.ipynb   # Κύριο notebook με όλη την ανάλυση
└── README.md                          # Αυτό το αρχείο
```

> **Σημείωση:** Το dataset `online_retail_II.xlsx` δεν συμπεριλαμβάνεται λόγω μεγέθους. Μπορεί να ληφθεί από το [UCI ML Repository](https://archive.ics.uci.edu/ml/datasets/Online+Retail+II).

---

## Συγγραφέας

**Στεφανίδης Στέφανος**
