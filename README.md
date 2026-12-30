# Machine Learning for Occupational Health and Safety

**Python ile Uygulamalı Makine Öğrenmesi | Google Colab**

Educational notebooks for classification, model evaluation and class imbalance using a synthetic occupational health and safety (OHS) dataset.

İş sağlığı ve güvenliği alanında sentetik olay kayıtları üzerinden sınıflandırma, model değerlendirme ve sınıf dengesizliği konularını ele alan açık erişimli eğitim materyalleri.

**Author / Hazırlayan:** Assoc. Prof. Dr. Erdem Ateş — Munzur University, Türkiye

## Tutorials | Eğitim uygulamaları

| No | Topic / Konu | Notebook | Google Colab | YouTube |
|---|---|---|---|---|
| 1 | Logistic Regression | [Notebook](01_ISG_Logistic_Regression.ipynb) | [Open in Colab](https://colab.research.google.com/github/erdmmates/machine-learning-for-occupational-safety/blob/main/01_ISG_Logistic_Regression.ipynb) | [Watch / İzle](https://youtu.be/Iwq_Xp_T8Aw) |
| 2 | Random Forest | [Notebook](02_ISG_Random_Forest.ipynb) | [Open in Colab](https://colab.research.google.com/github/erdmmates/machine-learning-for-occupational-safety/blob/main/02_ISG_Random_Forest.ipynb) | [Watch / İzle](https://youtu.be/g2LU9FUlgak) |
| 3 | Model Comparison | [Notebook](03_ISG_Model_Karsilastirma.ipynb) | [Open in Colab](https://colab.research.google.com/github/erdmmates/machine-learning-for-occupational-safety/blob/main/03_ISG_Model_Karsilastirma.ipynb) | [Watch / İzle](https://youtu.be/Pr-kIIA6dBM) |
| 4 | Decision Tree | [Notebook](04_ISG_Decision_Tree.ipynb) | [Open in Colab](https://colab.research.google.com/github/erdmmates/machine-learning-for-occupational-safety/blob/main/04_ISG_Decision_Tree.ipynb) | — |
| 5 | Imbalanced Classification | [Notebook](05_ISG_Imbalanced_Classification.ipynb) | [Open in Colab](https://colab.research.google.com/github/erdmmates/machine-learning-for-occupational-safety/blob/main/05_ISG_Imbalanced_Classification.ipynb) | — |
| 6 | Comparative Model Evaluation | [Notebook](06_ISG_Comparative_Model_Evaluation.ipynb) | [Open in Colab](https://colab.research.google.com/github/erdmmates/machine-learning-for-occupational-safety/blob/main/06_ISG_Comparative_Model_Evaluation.ipynb) | — |

## Dataset | Veri seti

[synthetic_ohs_dataset.csv](synthetic_ohs_dataset.csv) — 500 synthetic incident records: 410 near misses and 90 accidents, 11 columns.

| Variable | Description / Açıklama |
|---|---|
| Incident_ID | Synthetic record ID / Kayıt kimliği |
| Department | Department / Bölüm |
| Shift | Work shift / Vardiya |
| Experience_Years | Years of experience / Deneyim yılı |
| Working_Hours | Work hours / Çalışma süresi |
| Overtime_Hours | Overtime / Fazla mesai |
| Safety_Training_Hours | Safety training hours / İSG eğitim süresi |
| Fatigue_Level | Synthetic fatigue level / Yorgunluk düzeyi |
| PPE_Usage | PPE usage / KKD kullanımı |
| Workplace_Risk | Synthetic risk category / Risk kategorisi |
| Incident_Class | Target: Accident or Near miss / Hedef olay sınıfı |

## Running the notebooks | Uygulamaları çalıştırma

1. Download the CSV dataset. / CSV dosyasını indirin.
2. Open the relevant notebook in Google Colab. / İlgili notebook'u Colab'da açın.
3. Upload the CSV when prompted, then run the cells from top to bottom. / İstendiğinde CSV dosyasını yükleyin ve hücreleri sırayla çalıştırın.

Libraries: pandas, NumPy, scikit-learn, Matplotlib. The updated results below were verified with scikit-learn 1.8.0.

The same stratified 80/20 split (random_state=42) is used. The ID and Working_Hours columns are excluded and the overtime variable is retained. Preprocessing is fitted on the training data via pipelines.

## Model comparison | Model karşılaştırması

Three algorithms (Decision Tree, Logistic Regression, Random Forest) are compared in standard and class-weighted versions. A majority-class baseline is included as a reference. The two versions of each algorithm differ only in class_weight (None vs balanced).

Reference results on the same 100 test observations (82 near misses, 18 accidents):

| Model | Accuracy | Precision | Recall | F1 | FN | FP |
|---|---:|---:|---:|---:|---:|---:|
| Baseline | 82.0% | — | 0.0% | 0.0% | 18 | 0 |
| Decision Tree | 82.0% | 50.0% | 5.6% | 10.0% | 17 | 1 |
| Logistic Regression | 79.0% | 28.6% | 11.1% | 16.0% | 16 | 5 |
| Random Forest | 78.0% | 30.0% | 16.7% | 21.4% | 15 | 7 |
| Weighted Decision Tree | 67.0% | 24.1% | 38.9% | 29.8% | 11 | 22 |
| Weighted Logistic Regression | 70.0% | 31.2% | 55.6% | 40.0% | 8 | 22 |
| Weighted Random Forest | 80.0% | 33.3% | 11.1% | 16.7% | 16 | 4 |

Precision is undefined when no positive prediction is made (—). Values may vary with environment or parameter settings. The weighted versions here use the same hyperparameters as their standard counterparts; these results are from the updated notebooks, not a verbatim replication of every earlier lecture configuration.

[Download the updated model results / Güncel sonuçlar](isg_six_model_results.csv)

## Key findings | Temel bulgular

- Accuracy alone may mask poor minority-class classification.
- Weighted Logistic Regression increases recall on this specific test set, at the cost of additional false positives.
- Class weighting does not guarantee improvement for every algorithm or metric.
- No model is validated for a real operational safety decision.

## Limitations | Sınırlılıklar

This is a synthetic incident-classification exercise, not a prediction of future workplace accident risk. Results do not establish causality or real-world effectiveness. Independent validation and relevant data are needed before any practical use.

Bu uygulama sentetik olay kayıtlarının sınıflandırılmasıdır; gerçek iş kazası riskini tahmin etmez. Bulgular nedensellik veya gerçek işletmelerde etkinlik kanıtı değildir.

## License | Lisans

[MIT License](LICENSE)

## Further learning | Diğer eğitim içerikleri

[YouTube — Doç. Dr. Erdem Ateş](https://www.youtube.com/@drerdemates)
