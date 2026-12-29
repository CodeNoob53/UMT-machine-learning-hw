# Машинне навчання: домашні завдання Neoversity

Домашні завдання з курсу «Машинне навчання». Кожне завдання виконано в окремому Jupyter Notebook, середовище для всіх спільне.

## Завдання

| Тема | Завдання | Ноутбук | Результат |
| --- | --- | --- | --- |
| 4 | Лінійна регресія: прогноз вартості житла (California Housing) | [dz_topic_4_Fedotov_Oleksandr.ipynb](dz_topic_4_Fedotov_Oleksandr.ipynb) | R² 0.70, MAE 0.45, MAPE 0.25 |

## Запуск

Потрібен Python 3.13 або новіший. Середовище створюється один раз у корені репозиторію.

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

На Linux і macOS активація інша: `source .venv/bin/activate`.

Далі відкрийте потрібний ноутбук у VS Code, виберіть ядро `.venv` і натисніть **Restart**, потім **Run All**. Для теми 4 під час першого запуску потрібен інтернет: `scikit-learn` завантажує набір даних.

## Як додати нове завдання

1. Покладіть ноутбук у корінь репозиторію з назвою `dz_topic_{номер теми}_Fedotov_Oleksandr.ipynb`.
2. Якщо потрібні нові пакети, додайте їх у `requirements.txt` і виконайте `pip install -r requirements.txt`.
3. Додайте рядок у таблицю завдань.
