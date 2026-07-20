# BENCHMARKS_TODO — подбор бенчмарков для даунстрим-тасков (LT / LV / ET / EN)

> **Статус: черновик-исследование.** Финальный список даунстрим-тасков ещё НЕ зафиксирован —
> текущий набор из тезиса (NER, sentiment, retrieval + POS/parsing/word analogy) может быть
> скорректирован: количество, состав, возможна замена/добавление тасков. Поэтому структура ниже —
> «по таскам», и для каждого таска собраны кандидаты; вычёркивать/добавлять таски — дёшево.
>
> EN-бенчмарки Денис ищет сам (их много в открытом доступе) — раздел EN здесь как стартовый список.

---

## 0. Решения, которые надо принять ДО детальной работы

- [ ] **Зафиксировать финальный список даунстрим-тасков** (сейчас в тезисе §1.6: NER, sentiment, retrieval; морфосинтаксис: POS, dep parsing, word analogy). Критерии выбора: есть ли данные на всех 3 балтийских языках + EN, сопоставимость с бейзлайнами из литературы, трудоёмкость.
- [ ] **Для каждого таска решить: existing / собственный / оба.** По тезису собственные бенчмарки (Baltic-CrossNER, Baltic-GLUE, Baltic-MTEB, ≤1000 примеров/язык) — обязательная часть работы. Существующие датасеты нужны как (а) доп. оценка, (б) сопоставимость с опубликованными числами бейзлайнов (LitLat BERT, Est-RoBERTa, LV-BERT оценивались на конкретных датасетах — если взять те же, числа из статей можно переиспользовать напрямую).
- [ ] **Единый чеклист проверки на каждый датасет-кандидат** (применять ко всему списку ниже):
  - доступность (HF / github / по запросу?), лицензия (можно ли использовать и перепубликовать сплиты);
  - размер и готовые train/dev/test сплиты (если нет — как резать);
  - схема разметки (совместима ли между языками: напр. PER/LOC/ORG у всех NER-датасетов?);
  - качество (gold ручная разметка vs silver автоматическая, напр. WikiANN);
  - на чём меряли бейзлайны из Appendix 1 тезиса — совпадает ли.

---

## 1. NER (entity-level macro-F1) — основной таск

**Собственный бенчмарк: Baltic-CrossNER** (см. STATUS.md §300.D — annotation protocol, QC, splits, HF).

Существующие кандидаты:

| Язык | Датасет | Заметки |
|---|---|---|
| LT | **TildeNER (LT)** | использовался в статье LitLat BERT (F1 0.847) — проверить текущую доступность/лицензию |
| LV | **TildeNER (LV)** | там же (F1 0.875); альтернатива — LUMII FullStack Latvian corpus (слой NER) |
| ET | **Estonian NER corpus** (Tkachenko et al. 2013) + **EstNER v2** (переразмеченная новая версия) | Est-RoBERTa: F1 0.928; проверить какая версия где лежит |
| LT/LV/ET | **WikiANN / PAN-X** | есть все 3 языка, но silver-разметка (автогенерация из Wikipedia) — годится как доп. сигнал, не как главный бенчмарк |
| LT/LV/ET? | **Universal NER (UNER) v1/v2** — [HF](https://huggingface.co/datasets/universalner/universal_ner), [v2 paper](https://arxiv.org/html/2604.12744v1) | gold, кросс-язычно согласованная схема — **проверить, покрыты ли балтийские языки** (в v2 расширение покрытия) |

TODO:
- [ ] Проверить покрытие UNER v2 (если LT/LV/ET там есть — это лучший кандидат: gold + единая схема).
- [ ] Найти и скачать TildeNER LT/LV (репо Tilde / MODEL / CLARIN), сверить схему тегов с ET-корпусом.
- [ ] Решить: маппинг всех схем в общий тегсет PER/LOC/ORG (как в тезисе) — задокументировать потери.
- [ ] Каталог: [juand-r/entity-recognition-datasets](https://github.com/juand-r/entity-recognition-datasets) — пройтись по разделам lt/lv/et.

EN (стартовый список): **CoNLL-2003** (канон, entity-level F1), **OntoNotes 5.0** (крупнее, 18 типов).

---

## 2. Sentiment analysis (sentence-level macro-F1) — основной таск

**Собственный бенчмарк: Baltic-GLUE (sentiment)** (STATUS.md §300.D).

Существующие кандидаты:

| Язык | Датасет | Размер | Заметки |
|---|---|---|---|
| LT | **Lithuanian Internet comments** (Kapočiūtė-Dzikienė et al.) | ~10 570 | канонический LT sentiment; [обзор методов](https://www.mdpi.com/2073-431X/8/1/4) |
| LT | Lithuanian online reviews ([arXiv 2407.19914](https://arxiv.org/pdf/2407.19914)) | ? | свежий, проверить публикацию данных |
| LV | **Latvian Tweet Sentiment Corpus** ([github](https://github.com/pmarcis/latvian-tweet-corpus)) | 1 177 разм. | полный корпус 4.6M твитов закрыт, размеченная часть доступна |
| LV | LV-twitter-sentiment / LV Twitter Eater / LVReddit | 2 272 / 5 420 / 91 821 | см. [BJMC-статью](https://www.bjmc.lu.lv/fileadmin/user_upload/lu_portal/projekti/bjmc/Contents/12_2_03_Purvins.pdf) — там сводка LV-датасетов |
| ET | **Estonian Valence Corpus** | 4 086 | комменты+новости; есть на HF (`estonian_valence` — проверить точное имя) |

TODO:
- [ ] Свести label-схемы (pos/neg/neutral vs valence-шкала у эстонского) к единой — иначе macro-F1 несопоставим между языками.
- [ ] Проверить домены: твиты (LV) vs комменты (LT) vs новости (ET) — домен-сдвиг между языками надо явно оговорить в тезисе (или строить свой Baltic-GLUE из одного домена для всех трёх).
- [ ] Проверить, на чём меряли sentiment у бейзлайнов (LitLat BERT paper?) — для прямой сопоставимости.

EN (стартовый список): **SST-2** (GLUE, бинарный), **IMDB** (длинные отзывы), опц. Amazon Reviews / TweetEval-sentiment (по домену ближе к LV-твитам).

---

## 3. Retrieval (nDCG@k) — основной таск

**Собственный бенчмарк: Baltic-MTEB (retrieval)** (STATUS.md §300.D — query–doc pairs + relevance judgments).

Существующие кандидаты (все — через фреймворк MTEB/MMTEB, [paper](https://arxiv.org/pdf/2502.13595), [leaderboard](https://huggingface.co/spaces/mteb/leaderboard)):

| Датасет | Покрытие LT/LV/ET | Заметки |
|---|---|---|
| **BelebeleRetrieval** | ✅ все 3 (FLORES-200) | вопрос=query, пассаж=документ; полностью параллелен между 122 языками → идеален для кросс-язычного сравнения качества |
| **WebFAQRetrieval** | проверить (заявлено ~75 языков) | натуральные Q-A пары с FAQ-страниц |
| WikipediaRetrievalMultilingual | проверить | скорее всего балтийских нет |
| Tatoeba (bitext mining) | ✅ | это bitext mining, не retrieval — только как доп. метрика, если решим добавить таск |

TODO:
- [ ] Проверить точное покрытие WebFAQ и WikipediaRetrievalMultilingual по lt/lv/et (в реестре задач `mteb`).
- [ ] Решить протокол: у mmBERT-подобных энкодеров нет retrieval-дообучения → нужен единый лёгкий fine-tune (напр. на mMARCO-EN / contrastive) или zero-shot mean-pooling — зафиксировать один протокол для модели и всех бейзлайнов.
- [ ] Прописать k для nDCG@k (в MTEB стандарт nDCG@10).
- [ ] Оценить, не заменяет ли BelebeleRetrieval собственный Baltic-MTEB целиком — или свой строить на другом домене (новости/веб), чтобы был вклад.

EN (стартовый список): **MS MARCO** (dev, канон), **BEIR** — малые подмножества (SciFact, NFCorpus, FiQA), **NanoBEIR** (быстрая оценка), BelebeleRetrieval-eng (для параллельности с балтийскими).

---

## 4. Морфосинтаксис (уже зафиксировано, строить ничего не надо)

- **POS tagging (accuracy) + dependency parsing (UAS/LAS)**: UD-тribanки — **lt_alksnis (Lithuanian-ALKSNIS)**, **lv_lvtb (Latvian-LVTB)**, **et_edt (Estonian-EDT)**; EN — **en_ewt (English-EWT)**.
  - [ ] Зафиксировать версию UD (напр. 2.15+) и скачать; сплиты уже готовые.
- **Word analogy (accuracy, embedding probe без fine-tune)**: **EMBEDDIA word-analogy datasets** (Ulčar et al.) для LT/LV/ET; EN — Google analogy (Mikolov) или BATS.
  - [ ] Проверить доступность EMBEDDIA-датасетов (github EMBEDDIA / CLARIN.SI) и формат.

---

## 5. Запасные / альтернативные таски (если состав поменяется)

Все проверенно покрывают LT/LV/ET, «дешёвые» в подключении:

- **Belebele** (multiple-choice reading comprehension, 122 языка, параллельный) — [paper](https://aclanthology.org/2024.acl-long.44/). Для энкодера — как классификация выбора ответа.
- **SIB-200** (topic classification, 200+ языков, на базе FLORES) — [paper](https://arxiv.org/html/2309.07445). Простой и полностью параллельный — хороший кандидат, если нужен ещё один classification-таск.
- **FLORES-200 / Tatoeba** — bitext mining / cross-lingual alignment (accuracy) — почти бесплатно при уже подключённом MTEB.
- QA: **EstQA** (эстонский SQuAD-style, TalTech — проверить) — но LT/LV аналогов нет → таск неполный, скорее нет.
- Обзорные источники для поиска ещё: [NB-ReAL 2025 «Multilingual LLM Evaluation for Baltic and Nordic»](https://aclanthology.org/2025.nbreal-1.1.pdf), [taltechnlp/lm-eval-harness-tasks-estonian](https://github.com/taltechnlp/lm-eval-harness-tasks-estonian), [Estonian Native LLM Benchmark](https://arxiv.org/pdf/2510.21193), [«Localizing AI: Evaluating Open-Weight LLMs for Baltic States»](https://www.researchgate.net/publication/387797477).

---

## 6. Сквозные TODO (после фиксации тасков)

- [ ] Итоговая таблица «таск × язык × датасет × метрика × источник чисел бейзлайнов» → в тезис §1.6.3.
- [ ] Все выбранные датасеты: скачать, зафиксировать версии/commit-hash, сложить loader-скрипты в `src/benchmarks/`.
- [ ] Проверить лицензии на перепубликацию сплитов на HF (для собственных бенчмарков — обязательно datasheet).
- [ ] Ограничение из тезиса «≤1000 примеров/язык» относится к *собственным* бенчмаркам — решить, семплировать ли existing-датасеты до сопоставимого размера или использовать целиком.
- [ ] Один fine-tuning-протокол (LR, epochs, seeds×N) для всех моделей и датасетов — иначе сравнение с бейзлайнами невалидно.
