# Машинне навчання: домашні завдання Neoversity

Домашні завдання з курсу «Машинне навчання». Кожне завдання виконано в окремому Jupyter Notebook, середовище для всіх спільне.

## Завдання

| Тема | Завдання | Ноутбук | Результат |
| --- | --- | --- | --- |
| 4 | Лінійна регресія: прогноз вартості житла (California Housing) | [dz_topic_4_Fedotov_Oleksandr.ipynb](dz_topic_4_Fedotov_Oleksandr.ipynb) | R² 0.70, MAE 0.45, MAPE 0.25 |
| 6 | Логістична регресія: прогноз дощу на завтра (Rain in Australia) | [dz_topic_6_Fedotov_Oleksandr.ipynb](dz_topic_6_Fedotov_Oleksandr.ipynb) | Accuracy 0.80, recall «Yes» 0.72 |
| 8 | Метод kNN: прогноз заробітної плати | [dz_topic_8_Fedotov_Oleksandr.ipynb](dz_topic_8_Fedotov_Oleksandr.ipynb) | MAPE 4.81% на валідації |
| 10 | Взаємна інформація та важливість ознак (Autos) | [dz_topic_10_Fedotov_Oleksandr.ipynb](dz_topic_10_Fedotov_Oleksandr.ipynb) | Кореляція рангів MI та моделі 0.82 |
| 12 | Метод k-середніх: кластеризація рецептур бетону (Concrete) | [dz_topic_12_Fedotov_Oleksandr.ipynb](dz_topic_12_Fedotov_Oleksandr.ipynb) | 5 кластерів, медіанна міцність 32–59 |

У [розширеній версії теми 8](dz_topic_8_Fedotov_Oleksandr_review.ipynb) перевірено стійкість результату на 10 повтореннях групової крос-валідації. У розділі 8 порівняно 128 конфігурацій kNN і розглянуто, чому найкраща за крос-валідацією модель дала більшу помилку на семи працівниках.

## Запуск

Потрібен Python 3.13 або новіший. Середовище створюється один раз у корені репозиторію.

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

На Linux і macOS активація інша: `source .venv/bin/activate`.

Далі відкрийте потрібний ноутбук у VS Code, виберіть ядро `.venv` і натисніть **Restart**, потім **Run All**. Під час першого запуску потрібен інтернет: ноутбуки самі завантажують набори даних (тема 4 через `scikit-learn`, тема 6 з Kaggle у папку `data`, вхід не потрібен, теми 8, 10 і 12 з GitHub-репозиторію курсу).
