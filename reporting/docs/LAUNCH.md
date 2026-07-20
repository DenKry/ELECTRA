# Запуск тренинга на удалённой машине

## Машина
- **GPU**: RTX PRO 6000 Blackwell (96 GB VRAM)
- **IP**: 34.86.90.125
- **User**: biomike
- **Репо на машине**: `/home/biomike/preliminary-mmbert-electra/`

---

## Шаг 1 — Сохранить SSH-ключ

Коллега прислал приватный ключ в Telegram. Сохранить его в файл:

```bash
nano ~/.ssh/biomike
# вставить ключ (от -----BEGIN до -----END OPENSSH PRIVATE KEY-----)
# Ctrl+O → Enter → Ctrl+X
```

Выставить правильные права (обязательно, иначе SSH откажет):

```bash
chmod 600 ~/.ssh/biomike
```

---

## Шаг 2 — Добавить запись в SSH-конфиг

```bash
nano ~/.ssh/config
```

Вставить в конец файла:

```
Host biomike-rtx6kpro-x1-spot
  HostName 34.86.90.125
  IdentityFile ~/.ssh/biomike
  User biomike
```

---

## Шаг 3 — Проверить подключение

```bash
ssh biomike-rtx6kpro-x1-spot
```

Если зашёл — всё ок. Выйти: `exit`

---

## Шаг 4 — Подключиться через VS Code

1. Открыть VS Code
2. `Ctrl+Shift+P` → **Remote-SSH: Connect to Host**
3. Выбрать `biomike-rtx6kpro-x1-spot`
4. Открыть папку: `/home/biomike/preliminary-mmbert-electra/`

---

## Шаг 5 — Прочитать OPTIMIZATION.md

Посмотреть что именно изменил коллега (конфиг, гиперпараметры):

```bash
cat /home/biomike/preliminary-mmbert-electra/OPTIMIZATION.md
```

---

## Шаг 6 — Добавить WandB

```bash
wandb login
# ввести API-ключ с https://wandb.ai/authorize
```

---

## Шаг 7 — Запустить тренинг в screen

```bash
cd /home/biomike/preliminary-mmbert-electra/

# Создать screen-сессию
screen -S training

# Запустить тренинг
python train.py configs/train.yaml

# Отсоединиться от сессии (тренинг продолжается в фоне):
# Ctrl+A, затем D
```

Вернуться к сессии позже:

```bash
screen -r training
```

Посмотреть все активные сессии:

```bash
screen -ls
```

---

## Шаг 8 — Мониторинг

- **WandB**: метрики в реальном времени на wandb.ai
- **GPU**: `watch -n 2 nvidia-smi` (в отдельном терминале)
- **Логи**: видны прямо в screen-сессии

---

## Важно

- Не трогать ничего вне `/home/biomike/preliminary-mmbert-electra/` — это рабочая машина коллеги
- На машине есть `claude-kg` — запустить и выбрать дефолтную модель если нужна помощь прямо там
