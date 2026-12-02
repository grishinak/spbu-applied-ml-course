# ДЗ № 2. Агрегация асессорских оценок

В [ноутбуке](hw2.ipynb) исследуем голоса асессоров, применяем Majority Vote, Weighted Majority Vote и Dawid–Skene, сравниваем предсказания с эталоном.

Используем Toloka Relevance 2. Это оценки релевантности поисковых результатов с эталонной разметкой для части заданий. [Описание датасета от Толоки](https://habr.com/ru/companies/yandex/articles/458326/)

## Установка и запуск

Из корня репозитория выполните команды ниже. Окружение рассчитано на Python 3.12.

```bash
cd hw2
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pip check
python -m jupyterlab hw2.ipynb
```

Выберите ядро Python из `hw2/.venv` и выполните ячейки сверху вниз. В VS Code можно открыть тот же ноутбук и выбрать интерпретатор `hw2/.venv/bin/python`.

При первой загрузке Crowd-Kit скачивает данные по HTTPS в `.cache/crowdkit/` внутри `hw2`. Если стандартные пути Python к корневым сертификатам отсутствуют, ноутбук использует доверенный набор `certifi`. Повторные запуски читают локальную копию.

## Быстрая проверка загрузки

Из каталога `hw2` в активированном окружении проверьте доступность датасета.

```bash
SSL_CERT_FILE="${SSL_CERT_FILE-$(python -m certifi)}" python - <<'PY'
from crowdkit.datasets import load_dataset

votes, gold = load_dataset("relevance-2", data_dir=".cache/crowdkit")
print("Размер таблицы голосов", votes.shape)
print("Число строк с эталонами", gold.size)
PY
```

Команда выведет размеры исходных данных. Метрики и выводы появятся в разделе 3 после выполнения ноутбука.
