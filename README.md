<div align="center">

# SHABASH

**Три героя. Один лес. Сколько волн ты переживёшь?**

![Python](https://img.shields.io/badge/Python-3-35668C?style=flat-square&logo=python&logoColor=white) ![Pygame](https://img.shields.io/badge/Pygame-2-645297?style=flat-square) ![2D](https://img.shields.io/badge/2D-Arcade-247364?style=flat-square)

[Скачать ZIP](https://github.com/VladXX0/FUN-GAME/archive/refs/heads/main.zip) · [Управление](#управление) · [Запуск](#запуск) · [Исходный код](Shabash-new-main/pgame/game.py)

</div>

| Начало забега | 5 очков | 10 очков |
| :---: | :---: | :---: |
| ![Первый лес](Shabash-new-main/pgame/data/фон.png) | ![Второй лес](Shabash-new-main/pgame/data/лес_2.webp) | ![Третий лес](Shabash-new-main/pgame/data/лес_3.png) |

В **Shabash** один удачный прыжок может начать целую серию побед. Приземлись противнику на голову, получи **+1 очко** и используй отскок, чтобы добраться до следующей цели. Столкновение сбоку заканчивает забег.

## Управление

Нажми **Choose**, чтобы выбрать героя, или сразу жми **Play** и начинай за Pink.

<div align="center">

<img src="Shabash-new-main/pgame/data/Pink.стоит.png" height="64" alt="Pink">　　<img src="Shabash-new-main/pgame/data/Dude.стоит.png" height="64" alt="Dude">　　<img src="Shabash-new-main/pgame/data/Owlet.стоит.png" height="64" alt="Owlet">

**Pink　 ·　 Dude　 ·　 Owlet**

</div>

| Действие | Клавиша |
| --- | --- |
| Двигаться влево и вправо | <kbd>←</kbd> <kbd>→</kbd> |
| Прыгать | <kbd>↑</kbd> |

## Волны

Каждые две секунды появляется новая волна. С ростом счёта в ней становится больше противников.

| Счёт | Кто выходит на поле |
| :---: | --- |
| 0–5 | Летающий монстр |
| 6–10 | Летающий монстр и NightBorne |
| 11+ | Летающий монстр, NightBorne и скелет |

<details>
<summary>Посмотреть спрайты противников</summary>

**Летающий монстр**

![Кадры полёта](Shabash-new-main/pgame/data/FLYING.png)

**NightBorne**

![Кадры движения NightBorne](Shabash-new-main/pgame/data/NightBorne.png)

**Скелет**

![Кадры ходьбы скелета](Shabash-new-main/pgame/data/Skeleton_01_Yellow_Walk%20%281%29.png)

</details>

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
