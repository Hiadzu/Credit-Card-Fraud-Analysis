# Credit Card Fraud Detection

Проект по обнаружению мошеннических транзакций (бинарная классификация с сильным дисбалансом классов).

## Описание задачи

Нужно предсказать, является ли транзакция мошеннической (`Class = 1`) или нет (`Class = 0`).

Особенность датасета — сильный дисбаланс:
- нормальные транзакции ≈ 99.83%
- мошеннические ≈ 0.17%

Поэтому основная метрика не Accuracy, а Precision / Recall / F1 / ROC-AUC.

## Этапы работы

1. EDA и проверка дисбаланса классов
2. Train/test split со `stratify`
3. Обучение моделей:
   - Logistic Regression
   - Random Forest
   - CatBoost
4. Сравнение по ROC-AUC, Precision, Recall, F1
5. Матрицы ошибок

## Результаты

| Модель | ROC-AUC | Precision (fraud) | Recall (fraud) | F1 (fraud) |
|--------|---------|-------------------|----------------|------------|
| Logistic Regression | 0.9605 | 0.827 | 0.633 | 0.717 |
| Random Forest | 0.9714 | **0.951** | **0.786** | **0.860** |
| CatBoost | **0.9805** | 0.917 | **0.786** | 0.846 |

## Выводы

- Accuracy в этой задаче почти бесполезна из-за дисбаланса
- CatBoost лучше ранжирует транзакции (ROC-AUC = 0.980)
- Random Forest даёт лучший F1 для fraud-класса
- Обе модели находят около 79% мошенничеств

## Технологии

- Python
- pandas, matplotlib, seaborn
- scikit-learn
- CatBoost

## Как запустить

```bash
pip install -r requirements.txt
jupyter notebook fraud_detection.ipynb
