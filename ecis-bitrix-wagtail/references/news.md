# Перенос новостей Битрикс → Wagtail — рабочие заметки
(справочная копия для скилла; в рабочей папке — `NOTES_news_import.md`)

Дата: 13.12.2026. Итог: **39 публикаций, 100 фото, 0 ошибок** (10–13.12.2026, 5 разделов).
Это шаблон для всех будущих переносов новостей (инфоблок 2). Проверен на бою.

---

## 1. Соответствие разделов

Битрикс (инфоблок **2 «Новости»**) → Wagtail (`PublicationPage.section`):

| Bitrix SECTION_ID | Wagtail `section` | Название |
|---|---|---|
| 564 | `news` | Новости СНГ |
| 566 | `analytics` | Аналитика и комментарии |
| 567 | `cis` | В странах Содружества |
| 568 | `integrations` | Содружество интеграций |
| 569 | `science` | Инновации и наука |

Wagtail-секции — `PublicationSectionPage` (id 11–15, EN 25506+), под `/news/`, `/analytics/` и т.д.

---

## 2. Порядок работы (проверенный)

```
1. Выгрузка Bitrix (PHP на FTP + браузер)           → news_export_raw.json
2. Анализ локально (источник, фото, даты, длины)     → _news_src.py, _news_analyze2.py
3. Сверка с Wagtail (что уже есть, дубли по title)   → _news_by_section.py, _news_dups.py
4. Сформировать список к созданию                    → _news_build.py → news_to_create.json
5. Скачать фото локально                             → _news_download.py → news_photos/<ID>/
6. Упаковать фото + JSON, залить на сервер, docker cp
7. Бэкап БД (pg_dump)
8. Dry-run импортёра → показать «было→стало»
9. Apply → проверка → правка единичных граблей
10. Удалить PHP-скрипт с FTP (делает пользователь)
```

---

## 3. Выгрузка из Bitrix (PHP)

Файл `_news_export.php` кладётся в **корень** `e-cis.info`, запускается через браузер:
`https://e-cis.info/_news_export.php?k=<KEY>` → скачать JSON.

Ключевые моменты скрипта:
- `header('Content-Type: application/json; charset=utf-8')`, защита по `?k=`.
- Ключ `?k=` задаётся в каждом PHP-скрипте выгрузки своим значением; в этом скилле он не хранится — возьми из рабочей папки `migration/` у пользователя.
- **Фильтр дат — в самом `GetList`** по `DATE_ACTIVE_FROM` (не в PHP-цикле).
- Разделы перебираются по одному (`SECTION_ID` + `INCLUDE_SUBSECTIONS=Y`), счётчик `counts[sid]`.
- Свойства: `CIBlockElement::GetProperty(2, id)` — собираются в `PROPS[CODE][]`.
- **Фото — из свойства `PHOTOS`** (галерея): `CFile::GetFileArray` → `{ID, SRC, NAME, DESC}`.
  `PREVIEW_PICTURE`/`DETAIL_PICTURE` в новостях пусты — не полагаться на них.
- `json_encode(..., JSON_UNESCAPED_UNICODE | JSON_PRETTY_PRINT)`.

Элемент в JSON: `ID, SECTION_ID, NAME, CODE, ACTIVE, DATE_ACTIVE_FROM, PREVIEW_TEXT,
DETAIL_TEXT, PREVIEW_PICTURE, DETAIL_PICTURE, PHOTOS[], PROPS{}, SORT, TIMESTAMP_X, CREATED`.

### Соответствие элементов разделам
JSON отдаёт элементы **плоским списком** `elements[]` + `counts[sid]`.
Раздел восстанавливается по порядку блоков:
```python
i = 0
for sid in ["564","566","567","568","569"]:
    for _ in range(counts[sid]):
        els[i]["_section"] = SECMAP[sid]; i += 1
```

---

## 4. Анализ и сверка (локально)

### Источник (`source-button`)
- Источник в Bitrix — `<a href="URL" target="_blank" class="source-button">НАЗВАНИЕ</a>`.
- **Атрибуты в любом порядке** → regex: `<a\b[^>]*\bclass="source-button"[^>]*>(.*?)</a>`.
- Обычно стоит в **первом `<p>…</p>`** — вырезается вместе с `<p>`.
- Но бывает **без `<p>`** (прямо `<a>…</a><br>`) — это надо ловить отдельно (см. грабли).
- Бывает **два** `source-button`: первый → `source_url`, второй (врезка в середине, после `<hr>`) — **оставляем** в body.
- Заглушка `href="ССЫЛКА"` → `source_url` НЕ заполнять.

### Фото
- Скачивать локально по `https://e-cis.info` + `SRC` (с контейнера Wagtail сайт Bitrix недоступен — таймаут).
- Проверять реальный формат по первым байтам, а не по расширению (встречался WebP под `.jpg` → переименовать в `.webp`).
- Упаковать в zip → `pscp` → `unzip` в `/tmp` → `docker cp` в контейнер.

### Дубли
- Модель **не хранит ID Bitrix** → единственный ключ — **заголовок**.
- Нормализация: `NFKC`, lower, `ё→е`, убрать кавычки `«»""`, тире → `-`, схлопнуть пробелы.
- Сравнивать **в пределах раздела** `(section, norm(title))`.
- Одинаковые заголовки у разных событий (напр. «Итоги заседания…») — **решение за человеком**: если это новое событие, создаём вручную.
- Проверять «почти совпадения» (первые 40 символов) — вдруг тот же материал с другим хвостом.

---

## 5. Импортёр (`_news_import.py`)

Читает `/tmp/news_to_create.json` + фото `/tmp/news_photos/<ID>/` **внутри контейнера**.
**DRY-RUN по умолчанию**, запись с `--apply`.

### Поля PublicationPage
| Поле | Откуда |
|---|---|
| `title` | `NAME` (до 255 символов — влезает всегда, max_length=255) |
| `slug` | транслитерация заголовка (латиница/цифры/дефисы, до 200, при коллизии `-2`, `-3`) |
| `section` | по карте разделов |
| `entry_type` | `"news"` |
| `published_at` | `DATE_ACTIVE_FROM` (МСК, UTC+3) → **UTC** |
| `excerpt` | `PREVIEW_TEXT`, обрезать до 500 |
| `source_url` | href из `source-button` (только `http…`) |
| `body` | `DETAIL_TEXT` без блока источника |
| `is_active` | `True` |

### Создание
```python
page = PubPage(title=..., slug=..., section=..., entry_type="news",
               published_at=..., excerpt=..., source_url=..., body=..., is_active=True)
parent.add_child(instance=page)
page.save_revision()

if published_at > now:            # отложенная публикация — штатный механизм Wagtail
    page.live = False
    page.go_live_at = published_at
    page.save()                    # clean() сам выставит live/go_live_at
else:
    page.save_revision().publish()
    PubPage.objects.filter(pk=page.pk).update(published_at=published_at)  # не дать Wagtail перезаписать
```

### Фото
```python
from django.core.files import File
img = Image(title=(...)[:255])
with open(path, "rb") as fh:
    img.file.save(fname, File(fh), save=True)     # ОБЯЗАТЕЛЬНО File(fh), не fh!
PubPhoto.objects.create(page=page, image=img, sort_order=order, caption="")
```

### Отложенная публикация
**Отдельная категория НЕ нужна.** `PublicationPage.clean()` при `published_at > now`
ставит `go_live_at`, `live=False`; Wagtail публикует сам; списки фильтруют
`published_at__lte=now()`. Никаких cron.

---

## 6. Грабли (все встречены на бою)

1. **`img.file.save(fh)` падает** `AttributeError: BufferedReader has no attribute 'width'`.
   → `from django.core.files import File; img.file.save(name, File(fh))`.
   Транзакция откатывается целиком — мусора не остаётся (проверять `Image.objects.filter(created_at__gte=...)`).

2. **Источник без `<p>`** (прямо `<a class="source-button">…</a><br>`) — regex по `<p>` не сработает,
   тег останется в body, `source_url` пустой. → Второй проход: искать `<a…source-button…>…</a>` где угодно.

3. **Битый href с кириллицей**: `https://Постпредство России при СНГt.me/...`
   → вытаскивать реальный URL regex `https?://(t\.me|telegram\.me)/[\w/]+`, мусор отбрасывать.

4. **Второй `source-button` в середине текста** — это врезка-контент, НЕ трогать.
   Проверка «в body остался source-button» даёт ложное срабатывание — смотреть позицию.

5. **Время**: Bitrix МСК = UTC+3. `13.12.2026 00:00:03 МСК` = `12.12 21:00 UTC` — это не ошибка.
   У существующих Wagtail-публикаций часто `09:00 UTC` (12:00 МСК, шаблон) — наши с реальным временем, это нормально.

6. **Раздел восстановлен по `counts`** — если в PHP поменять порядок разделов, сбить маппинг.

7. **`/tmp` хоста ≠ `/tmp` контейнера** — JSON и фото класть `docker cp` в `portal-web-1:/tmp/`.

8. **Не запускать Django-скрипты от root** — кэш `/tmp/portal_page_cache` станет недоступен → 500.
   Только `-u appuser` (это делает `_wg.ps1`).

9. **PowerShell портит кириллицу в выводе** — результат писать в файл UTF-8 и читать оттуда.

10. **`$(...)` в удалённых командах plink** подставляется локально — экранировать `\$(...)`.

---

## 7. Проверка после импорта

Скрипт `_news_final_verify.py` (запускается через `_wg.ps1`), критерии:
- число созданных = число в `news_to_create.json`;
- `photos.count()` = число `PHOTOS` в Bitrix;
- `live == True` для прошедших дат;
- `published_at` в диапазоне периода;
- `source_url` начинается с `http` (если заполнен);
- на сайте: `new.e-cis.info/<section>/<slug>/` отдаёт 200, фото в HTML, блок «Источник:» в футере
  (класс `publication-source`, не `source-button`).

Контроль дублей после импорта: повторный `_news_dups.py` должен дать «новых: 0».

---

## 8. Бэкап и откат

```bash
TS=$(date +%Y%m%d_%H%M%S)
docker exec portal-db-1 pg_dump -U portal -d portal > /tmp/portal_backup_news_$TS.sql
```
Проверять, что размер ~800 МБ и файл не пустой. Бэкап 13.12.2026:
`/tmp/portal_backup_news_20261213_134930.sql`.

---

## 9. Инструменты

| Файл | Назначение |
|---|---|
| `_news_export.php` | выгрузка с Bitrix (кладём в корень, браузер, `?k=`; `&from=`/`&to=`) — v1, фото пустые (18.12) |
| `_news_export2.php` | **актуальная выгрузка (v3)**: новые имена (`_news_export2.php` → `news_export2.json`), фото тремя способами (GetProperty → GetProperties → GetProperty-запрос), `photos_debug` в ответе |
| `_news_dups.py` | сверка с Wagtail, почти-совпадения + `/tmp/news_dup_ids.json` (читает `/tmp/news_export2.json`) |
| `_news_build.py` | формирует `news_to_create.json` (дубли из `/tmp/news_dup_ids.json`, `--force-create`, читает `news_export2.json`) |
| `_news_src.py` | разбор `source-button` (правильный regex, атрибуты в любом порядке) |
| `_news_analyze2.py` | неактивные, длины заголовков, анонсы |
| `_news_photocount.py` | подсчёт фото (на случай большого объёма) |
| `_news_by_section.py` | распределение всего/есть/новых по разделам |
| `_news_dups.py`, `_news_dups2.py` | сверка с Wagtail, почти-совпадения |
| `_news_build.py` | формирует `news_to_create.json` |
| `_news_download.py` | скачивает фото локально |
| `_news_import.py` | импортёр (dry-run / `--apply`) |
| `_news_verify.py`, `_news_final_verify.py` | проверка результата |
| `_news_fix542.py`, `_news_fix542b.py` | пример точечной правки источника |
| `_wg.ps1` | запуск Django-скрипта от `appuser` (`-Script`, `-ScriptArgs`, `-ExtraFiles`, `-Fetch`) |

Артефакты: `news_export_raw.json` (сырая выгрузка), `news_to_create.json` (список к созданию),
`news_photos/` (фото по `ID`), `news_photo_map.json`.

---

## 10. Остаётся за человеком

- **EN-локали** публикаций — добавляет пользователь вручную.
- **Удаление PHP-скрипта с FTP** после выгрузки.
- Неактивные элементы Bitrix (`ACTIVE=N`) — **пропускаем**.
- Неоднозначные дубли по заголовку (одно имя, разные события) — решает человек.

---

## Итог 13.12.2026

| Раздел | Создано |
|---|---|
| news | 13 |
| analytics | 7 |
| cis | 6 |
| integrations | 8 (включая 140503 — новое заседание при старом заголовке) |
| science | 5 |
| **Всего** | **39** (100 фото, 24 с источником) |

Бэкап: `/tmp/portal_backup_news_20261213_134930.sql` (826 МБ).

---

## Повторный перенос (17–18.12.2026) — что доработано и как теперь работать

### Доработано 18.12.2026 (протестировано на прошлой выгрузке: 96 элементов → 95 дублей → 0 новых)

1. **`_news_export.php` восстановлен** (в проекте не было; был удалён с FTP). Ключ `?k=<KEY>` (см. рабочий скрипт в `migration/`),
   необязательные `&from=13.12.2026&to=19.12.2026` (фильтр `DATE_ACTIVE_FROM` в `GetList`), фото из свойства `PHOTOS`,
   `counts[sid]` в фиксированном порядке 564, 566, 567, 568, 569. Ответ — `news_export_raw.json`.
2. **`_news_dups.py`** — теперь пишет `/tmp/news_dup_ids.json` (ID дублей) и печатает почти-совпадения;
   сравнивает только `ACTIVE=Y`.
3. **`_news_build.py`** — список дублей берётся из `/tmp/news_dup_ids.json` (жёсткий список прошлого прогона убран);
   ручной список «создать несмотря на совпадение заголовка» — `--force-create 140503,140504`;
   предупреждает о дублях внутри списка.
4. **`_news_import.py`**:
   - **защита от дублей**: если `(section, norm(title))` уже есть в Wagtail (или уже был в этом прогоне) → `SKIP`;
     отключить: `--no-dedup`;
   - **источник** — `extract_source()` ловит и `<p>…<a class="source-button">…</a>…</p>`, и вариант без `<p>`
     (`<a …>…</a><br>` — вырезает тег и следующий `<br>`); второй source-button (врезка) не трогается;
   - **битый href** (`https://Постпредство России при СНГt.me/…`) чинится в `clean_href()` → `https://t.me/…`;
     `ССЫЛКА` и прочий не-http → пустой `source_url`;
   - **фото**: расширение определяется по первым байтам (`sniff_ext`: WebP/PNG/JPEG/GIF) — WebP под `.jpg` станет `.webp`;
   - аргументы: `--json`, `--photos`, `--no-dedup`; в dry-run печатает `SKIP` дублей и «в body остался source-button (врезка)».
5. **`_news_final_verify.py`** — обобщён (не зашиты 39 id): берёт `/tmp/news_to_create.json`, проверяет фото/live/source_url/
   дату/source-button в начале body, печатает ссылки «откуда → куда» (`https://new.e-cis.info/…`).

### Порядок следующего прогона (актуально после 18.12.2026)

```
1. Залить _news_export2.php в корень e-cis.info (FTP), открыть в браузере:
   https://e-cis.info/_news_export2.php?k=<KEY>&from=19.12.2026&to=26.12.2026
   (from/to — дд.мм.гггг; to исключающий: to=26.12.2026 захватит 25.12; без параметров — всё) → news_export2.json
   Проверить: v=3, PHOTOS не пуст, photos_debug.
2. docker cp news_export2.json portal-web-1:/tmp/ (chown appuser)
3. _wg.ps1 -Script _news_dups.py          → дубли (W-id) + /tmp/news_dup_ids.json + почти-совпадения
4. локально: python _news_build.py [--force-create ID,...] [--skip ID,...] → news_to_create.json
5. python _news_download.py               → news_photos/<ID>/ (WebP переименовать .jpg→.webp по первым байтам)
6. zip/tar → pscp → unzip в /tmp → docker cp /tmp/news_photos/. portal-web-1:/tmp/news_photos/ (+ news_to_create.json)
   ВАЖНО: точка в конце источника — иначе вложится news_photos/news_photos/
7. Бэкап БД: pg_dump → /tmp/portal_backup_news_<TS>.sql (проверить размер и «dump complete»)
8. _wg.ps1 -Script _news_import.py -ScriptArgs "--json /tmp/news_to_create.json [--force-create ID]"
   (DRY-RUN: SKIP дублей, список к созданию, фото, анонсы)
9. _wg.ps1 -Script _news_import.py -ScriptArgs "--apply --json /tmp/news_to_create.json [--force-create ID]"
10. _wg.ps1 -Script _news_final_verify.py   (0 проблем, ссылки «откуда → куда»)
11. повторно _news_dups.py → «новых: 0»; HTTP-проверка URL (200)
12. Удалить PHP-скрипт с FTP (пользователь); уборка /tmp (хост + контейнер), бэкап — по подтверждению
```

### Что остаётся решать человеку

- Одноимённые разные события (как 140503, 140678) — `--force-create <ID>` в `_news_build.py` и `_news_import.py`;
- Дубли внутри Bitrix (как B140636/B140598, B140623/B140548) — `--skip <ID,...>` в `_news_build.py`;
- EN-локали публикаций;
- удаление PHP с FTP.

### Прогон 18.12.2026 (12–18 декабря): 117 публикаций

- Выгрузка: `_news_export2.php` (v3) → `news_export2.json` (140 элементов, 242 фото, 49 анонсов).
- Сверка: 139 активных; дублей 21 (19 прошлых + B140713 + B140607); **B140678** — разные события с W2509 (апрель/декабрь) →
  создан принудительно (`--force-create 140678` в `_news_build.py` и `_news_import.py`).
- Решение пользователя по дублям внутри Bitrix: из пары B140636/B140598 — оставлено позднее **B140636** (B140598
  пропущен); из пары B140623/B140548 — оставлено **B140548** (B140623 пропущен) → в `_news_build.py` добавлен `--skip 140598,140623`.
- Создано: **117** PublicationPage (W25971…W26087), 219 Image, 219 PublicationPhoto; 90 source_url; 39 анонсов;
  0 проблем; повторная сверка: «новых: 0»; HTTP 200 — 117/117.
- 4 фото были WebP под `.jpg` — переименованы в `.webp` локально, импортёр и так определяет `sniff_ext`.
- Бэкапы `/tmp/portal_backup_news_test_20261218_115959.sql` и `/tmp/portal_backup_news_20261218_125337.sql` удалены
  по подтверждению пользователя (18.12.2026); ночью создаются штатные бэкапы.
- Уборка: `/tmp` хоста и контейнера — чисто (кроме чужого `_wg_cmd.py`); локальный мусор удалён.
- Коммит: `1a073f0 «Новости: перенос публикаций от 12–18.12.2026 (117 шт., W25971–W26087)»` — только
  `migration/NOTES_news_import.md` (скрипты и выгрузки в git не идут).

### Грабли (повторно)

- **Фото пустые в выгрузке (18.12.2026)**: `$e->GetProperty('PHOTOS')` после `GetList` с ограниченным `select` вернул пустой `VALUE`
  (значения были только в `~VALUE`). Исправлено: свойство берётся через `$e->GetProperties()` (как в `_info_export.php`),
  а значения — из `VALUE`, иначе `~VALUE`; описания — из `DESCRIPTION`/`~DESCRIPTION`. **Проверять выгрузку: `PHOTOS` не пуст.**
- **Анонс (`PREVIEW_TEXT`)**: у ~40% записей непустой (чистый текст, ≤311 знаков) — импортёр уже переносит его в `excerpt`
  (обрезка только >500). Не выдумывать анонс, если `PREVIEW_TEXT` пуст.

- `_wg.ps1 -ExtraFiles` кладёт файл в контейнер как `<basename>` (uid 1002) — удалять `docker exec -u 0 portal-web-1 rm -f`,
  а `appuser` может читать, но не перезаписать;
- после `_wg.ps1` в `/tmp` хоста остаются копии ExtraFiles — убирать;
- скрипт, запущенный через `_wg.ps1`, исполняется как `manage.py shell -c exec(open('/tmp/_wg_cmd.py'))` — внутри
  доступны все модели Django (импорт в начале скрипта); `runpy.run_path` для импортёра работает (проверено).
