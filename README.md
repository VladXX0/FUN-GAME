<div align="center">

# SHABASH

**Выбери героя и попробуй пережить волну из трёх врагов.**

![Python](https://img.shields.io/badge/Python-3-35668C?style=flat-square&logo=python&logoColor=white) ![Pygame](https://img.shields.io/badge/Pygame-2-645297?style=flat-square) ![2D](https://img.shields.io/badge/2D-Arcade-247364?style=flat-square)

[Скачать ZIP](https://github.com/VladXX0/FUN-GAME/archive/refs/heads/main.zip) · [Управление](#управление) · [Запуск](#запуск) · [Исходный код](Shabash-new-main/pgame/game.py)

</div>

В **Shabash** побеждают прыжком. Приземлись врагу на голову, получи **+1 очко** и используй отскок для следующей атаки. Столкновение сбоку заканчивает забег.

| Главное меню | Выбор Редскарфа |
| :---: | :---: |
| ![Главное меню Shabash](docs/screenshots/menu.png) | ![Выбор героя и описание Редскарфа](docs/screenshots/choose.png) |

## Выбор персонажа

Нажми **Choose**, чтобы сравнить персонажей. Щёлкни по портрету, чтобы прочитать описание, а затем нажми **«Выбрать»** рядом с нужным героем. Закрой окно выбора и нажми **Play**. По умолчанию выбран Pink.

Сравнение по параметрам из `game.py`. У Редскарфа цифры на свитке отличаются от тех, которые игра применяет при выборе.

| Герой | Скорость | Прыжок |
| --- | --- | --- |
| <img src="Shabash-new-main/pgame/data/Pink.стоит.png" width="40" alt=""> **Pink** | Средняя | Средний |
| <img src="Shabash-new-main/pgame/data/Dude.стоит.png" width="40" alt=""> **Редскарф** | Самая низкая | Самый высокий |
| <img src="Shabash-new-main/pgame/data/Owlet.стоит.png" width="40" alt=""> **Бяша** | Самая высокая | Самый низкий |

## Управление

Двигайся стрелками <kbd>←</kbd> и <kbd>→</kbd>. Нажми <kbd>↑</kbd>, чтобы прыгнуть. После отскока можно сменить направление прямо в воздухе.

## Волны противников

Каждые две секунды на поле выходит новая волна. С ростом счёта к первому противнику присоединяются ещё двое.

| Первая волна | Три противника · тестовый счёт 11 |
| :---: | :---: |
| ![Редскарф и Чёрт](docs/screenshots/play.png) | ![Чёрт, Ниндзя и Скелет в одной волне](docs/screenshots/wave.png) |

| Счёт | Кто появляется в каждой волне |
| :---: | --- |
| 0–5 | Чёрт |
| 6–10 | Чёрт и Ниндзя |
| 11+ | Чёрт, Ниндзя и Скелет |

## Запуск

Установи [Python 3](https://www.python.org/downloads/). Скачай и распакуй [ZIP](https://github.com/VladXX0/FUN-GAME/archive/refs/heads/main.zip) или клонируй проект через Git.

```bash
git clone https://github.com/VladXX0/FUN-GAME.git
cd FUN-GAME
```

Открой терминал в корне проекта, где лежит папка `Shabash-new-main`.

**macOS и Linux**

```bash
cd Shabash-new-main/pgame
python3 -m venv .venv
.venv/bin/python -m pip install pygame
.venv/bin/python game.py
```

**Windows · PowerShell**

```powershell
cd Shabash-new-main/pgame
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install pygame
.\.venv\Scripts\python.exe game.py
```

При повторном запуске из папки `pgame` достаточно последней команды. Если игра не находит музыку или шрифт, проверь, что рядом с `game.py` есть папки [music](Shabash-new-main/pgame/music), [data](Shabash-new-main/pgame/data) и файл `PanterA.ttf`.
