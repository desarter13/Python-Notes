# Работа с файлами и первичный осмотр DataFrame

## Теория

После загрузки данных обычно выполняют четыре шага:

1. Загружают файл в DataFrame.
2. Смотрят первые строки.
3. Проверяют размер таблицы.
4. Изучают названия столбцов.

Основной метод загрузки CSV-файлов:

```python
pd.read_csv()
```

---

## read_csv()

Загрузка CSV-файла в DataFrame.

### Пример

```python
import pandas as pd

df = pd.read_csv(
    "https://code.s3.yandex.net/datasets/hotel_dataset.csv"
)

print(df)
```

### Часто используемые параметры

| Параметр | Назначение |
|-----------|-----------|
| `filepath_or_buffer` | путь или URL файла |
| `sep` | разделитель |
| `delimiter` | аналог `sep` |
| `header` | строка с названиями столбцов |
| `encoding` | кодировка файла |
| `on_bad_lines` | обработка ошибочных строк |

### CSV с нестандартным разделителем

```python
df = pd.read_csv(
    "https://code.s3.yandex.net/datasets/hotel_dataset_tab.csv",
    sep="\t"
)
```

### Пример с дополнительными параметрами

```python
df = pd.read_csv(
    "https://code.s3.yandex.net/datasets/sample_data_ru.csv",
    sep="|",
    encoding="cp1251",
    on_bad_lines="warn"
)
```

### Возможные значения `on_bad_lines`

| Значение | Поведение |
|-----------|-----------|
| `"error"` | остановить выполнение |
| `"warn"` | вывести предупреждение |
| `"skip"` | пропустить строку |

---

## head() и tail()

Используются для быстрого просмотра данных.

### Первые 5 строк

```python
df.head()
```

### Первые 15 строк

```python
df.head(15)
```

### Последние 5 строк

```python
df.tail()
```

---

## shape

Показывает размер DataFrame.

Возвращает кортеж:

```python
(строки, столбцы)
```

### Пример

```python
df.shape
```

Результат:

```python
(1688, 18)
```

### Получение количества строк и столбцов

```python
rows = df.shape[0]
columns = df.shape[1]

print(rows)
print(columns)
```

---

## columns

Хранит названия всех столбцов.

### Просмотр названий столбцов

```python
df.columns
```

### Пример результата

```python
Index([
    'client id',
    'hotel id',
    'hotel Name',
    ...
])
```

### Тип объекта

```python
type(df.columns)
```

Результат:

```python
pandas.core.indexes.base.Index
```

---

## rename()

Позволяет переименовать отдельные столбцы.

### Синтаксис

```python
df = df.rename(
    columns={
        "старое_имя": "новое_имя"
    }
)
```

### Пример

```python
df = df.rename(
    columns={
        "client id": "client_id",
        "hotel id": "hotel_id"
    }
)
```

---

## Полное переименование столбцов

Если нужно заменить все названия сразу:

```python
df.columns = [
    "client_id",
    "hotel_id",
    "hotel_name",
    "number_of_rooms",
    ...
]
```

Важно: количество новых названий должно совпадать с количеством столбцов.

---

## Шпаргалка

```python
import pandas as pd

# загрузка файла
df = pd.read_csv("file.csv")

# первые строки
df.head()

# последние строки
df.tail()

# размер таблицы
df.shape

# названия столбцов
df.columns

# переименование столбцов
df = df.rename(
    columns={
        "old_name": "new_name"
    }
)
```
