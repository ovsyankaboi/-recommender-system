# Рекомендательная модель ленты (`recomend.ipynb`)

Ноутбук строит бинарную рекомендательную модель для ленты новостей.  
Модель по паре (`user_id`, `post_id`) предсказывает вероятность целевого действия пользователя с постом.

## Описание

Проект решает задачу рекомендации постов в ленте:  
для каждого показа поста пользователю необходимо оценить вероятность целевого действия (`target`).

Модель обучается на логах взаимодействий, профиле пользователя и текстовых признаках поста, извлечённых из базы PostgreSQL.

---

## Стек технологий

В ноутбуке используются:

- **Python 3**
- **PostgreSQL** (доступ через `pandas.read_sql`)
- **pandas**, **numpy**
- **SQLAlchemy `< 2.0`**
- **nltk** (лемматизация через `WordNetLemmatizer`)
- **scikit-learn**:
  - `TfidfVectorizer`
  - `PCA`
  - `KMeans`
  - `ColumnTransformer`
  - `DecisionTreeClassifier`
  - `Pipeline`
  - `roc_auc_score`
- **category_encoders**:
  - `OneHotEncoder` (из `category_encoders.one_hot`)
  - `TargetEncoder`
- **catboost**:
  - `CatBoostClassifier`
- **matplotlib**, **seaborn** — визуализация важности признаков

