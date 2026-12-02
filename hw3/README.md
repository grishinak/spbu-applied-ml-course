# ДЗ № 3. Квантизация векторов

В [ноутбуке](hw3.ipynb) сравниваем Product, Additive и Tree на случайных
векторах, эмбеддингах текстов и искусственных кластерах. Методы получают
одинаковое разбиение каждого набора и бюджет 8 бит на код.

## Установка и запуск

Из корня репозитория выполните команды ниже. Окружение рассчитано на Python 3.12.

```bash
cd hw3
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pip check
python -m jupyterlab hw3.ipynb
```

Выберите ядро Python из `hw3/.venv` и выполните ячейки сверху вниз.
В VS Code используйте интерпретатор `hw3/.venv/bin/python`.

При первом запуске нужен интернет для загрузки 20 Newsgroups и весов
all-MiniLM-L6-v2. Они кэшируются в `hw3/.cache/`. Для получения
эмбеддингов по умолчанию используется CPU.
[20 Newsgroups](https://scikit-learn.org/1.6/modules/generated/sklearn.datasets.fetch_20newsgroups.html)
· [all-MiniLM-L6-v2](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2)

## Быстрая проверка окружения

В активированном окружении проверьте импорт библиотек и поиск ближайшего
центра на готовых векторах.

```bash
python - <<'PY'
import numpy as np
from sentence_transformers import SentenceTransformer
from sklearn.metrics import pairwise_distances_argmin

vectors = np.array([[-2.0, 1.0], [0.4, -0.5], [2.0, 3.0]])
centers = np.array([[-1.0, 0.0], [0.0, 0.0], [1.0, 2.0]])
codes = pairwise_distances_argmin(vectors, centers)
print("Коды", codes.tolist())
print("Загрузчик эмбеддингов", SentenceTransformer.__name__)
PY
```

Ожидаемый результат — коды `[0, 1, 2]` и имя `SentenceTransformer`.
Таблица ошибок и выводы формируются в разделах 3 и 4 ноутбука.
