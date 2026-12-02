# ДЗ № 3. Квантизация векторов

В [ноутбуке](hw3.ipynb) сравниваем Product, Additive и Tree на случайных
векторах, эмбеддингах запросов CLINC150 и искусственных кластерах.
В каждом наборе по 600 векторов размерности 384. Для каждого набора
все методы используют одно разбиение 480/120 и бюджет 8 бит на код.

Для CLINC150 берём по 150 уникальных запросов четырёх намерений — бросок
монеты, имя ассистента, давление в шинах и правописание.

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

При первом запуске нужен интернет для загрузки фиксированной ревизии
CLINC150 и весов all-MiniLM-L6-v2. Они кэшируются в `hw3/.cache/`.
Для получения эмбеддингов по умолчанию используется CPU.
[CLINC150](https://github.com/clinc/oos-eval/tree/828f8093932c8fe6ca7936c3d2e52903b1c523de)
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
Таблица, график ошибок и сводка формируются в разделах 3 и 4 после запуска
квантизации в разделе 2.
