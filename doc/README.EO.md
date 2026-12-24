![C++](https://img.shields.io/badge/C%2B%2B-17-blue)
![SFML](https://img.shields.io/badge/SFML-3.1-green)
![Licenco](https://img.shields.io/badge/License-MIT-yellow)
![Lasta kommito](https://img.shields.io/github/last-commit/NeoriAKM/qalam?color=red)

[Русский README здесь](doc/README.RU.md)
[English README here](README.md)

# Qalam - Tekstredaktilo (v1.4.01)

> Atento: Çi tiu dokumentado eble ne estas aktuala. En kazo de malkongruaĵoj, bonvolu rilati al la angla versio.

Mia unua projekto skribita en C++. Malpeza tekstredaktilo, sktibita en C++ kaj SFML.

Ĝis hoidaŭ li enhavas **1.1K** linio de C++ kodo (kaj 169 en la hpp fajloj).

La nomo devenas araba **قلم** (qalam), kion ĝi sagnifas en traduko "*kalligrafio*". 

## Fritoj
- Baza manipulado de linioj kaj konservado, Kiel iu ajn alia redaktilo.
- Kastoma fontoj, litergrandecoj, kaj koloroj  в конфигурационном файле
- Подсветка синтаксиса (только для NASM, и немного для C++/C)
- (soon) Моды на языке программирования Wren

## Использует:

- C++17
- CMake для сборки
- [SFML 3](https://www.sfml-dev.org/) (разделы Graphics, Window, System)
- [nlohmann/json](https://github.com/nlohmann/json)
- [wren](https://wren.io)
- [TinyFileDialogs](https://sourceforge.net/projects/tinyfiledialogs)

## Зависимости
- C++17 компилятор (GCC/Clang)
- CMake (3.16+)
- [SFML 3](https://www.sfml-dev.org/) (разделы Graphics, Window, System)
- [nlohmann/json](https://github.com/nlohmann/json)
- [wren](https://wren.io)

> Также: рекомендуемая OS - Linux. А ещё желательнее - Arch

*Установка зависимостей для Arch Linux:*

```bash
sudo pacman -S cmake sfml nlohmann-json
yay -S wren
```

## Build

```bash
cmake -B build # единожды
cmake --build build
```

## Run

```bash
./build/qalam [filename]
```

## Hotkeys

|    Хоткей    |              Его работа              |
|:-------------|:------------------------------------:|
| Ctrl+Scroll  | Ускоряет скроллинг мышью в 2 раза    |
| Ctrl+S       | Сохраняет файл                       |
| Ctrl+Shift+S | Сохранение файла, но с выбором куда  |
| Ctrl+U       | Переносит курсор в центр экрана      |
| Ctrl+C       | Копирует строку под курсором в буфер |
| Ctrl+Shift+C | Копирует файл в буфер                |
| Ctrl+V       | Вставляет то что было в буфере       |
| Ctrl+D       | копирует строку под курсором и вставляет на следующую |
| Ctrl+O       | Открывает файл                       |

## Flags

Да, вы можете использовать флаги. Это **таблица** доступных флагов

| флаг | краткая запись флага | делает |
|:----:|:--------------------:|:------:|
| `--help` | `-h` | Показывает документацию |
| `--debug` | `-d` | Включает дебаг фичи |
| `--version` | `-v` | Показывает версию с лицензией |
| `--nomods` | `-m` | Выключает моды |

## Конфигурация

Конфигурационный файл находится на пути `~/.config/qalam/config.json`. Извините, виндузоиды, я не знаю как добавить поддержку для вас братья.

Стандартный конфиг:

```json
{
    "font": "/usr/share/fonts/TTF/DejaVuSansMono.ttf",
    "font_size": 20,
    "fps": 60,

    "w_width": 1000,
    "w_height": 600,

    "placeholder": "Qalam. Live long and prosper!",
    "unnamed": "unnamed.txt",

    "fg_c": [50,  50,  50],
    "bg_c": [255, 255, 255]
}
```

- `font_size` - Размер вашего шрифта. Типизирован как `unsigned int`
- `font` - Полный путь к шрифту. `/usr/share/fonts/TTF/DejaVuSansMono.ttf` - Путь только для Arch Linux
- `fps` - типизирован как `unsigned int`. Ограничивает максимальный FPS для Qalam окна
- `w_width` & `w_height` - разрешение окна. Динамический ресайз не реализован, пока что
- `unnamed` - типизирован как `std::string`. При открытии файла без указания его имени вы откроете пустой файл с вот таким именем. Кстати, типизирован как `std::string`
- `fg_c` & `bg_c` - Цвета для заднего фона и переднего фона. Значения хранятся как десятичный RGB

## Моды

Моды до ужаса просты. Находятся по пути `~/.config/mod1.wren` Имеют только 1 функцию - `System.print`. Я не доделал это до конца. Помогите мне с этим пж

## Changelog

### 1.4.01

**Новая лабель**

- Удалена неиспользуемая лабель которая показывала количество строк в файле. Удалена за ненадобность, потому что cursor-pos кнопка делает то же самое, и даже больше.

- Добавлена новая лабель которая показывает имя файла, и маленькую звёздочку если файл не сохранён.

### 1.4

**TinyFilesDialogs и открытие файлов**

- Новая кнопка для пользователей которые запускают файл из **ярлыка на рабочем столе** или **rofi/wofi** *(и т.д.)* - ***кнопка открытия файлов***

- Вывод строк переделан, теперь строки выводятся пословно

### 1.3.4

**Микропатч касательно тем**

- Новые значения в JSON конфиге

- Темы оффициально удалены и заменены ручным редактированием десятичных RGB цветов в конфиге

- Оптимизации для скроллинга мышью

### 1.3.3

**Рождение модов**

- Ещё больше определений были передвинуты в `helper.cpp`

- Добавленны МОДЫ!!!

### 1.3.2

**Life quality обновление**

- 2 новых хоткея. Ctrl+C копирует строку под курсором, Ctrl+Shift+C - копирует файл целиком.

- Добавленно много W-флагов в CMakeLists.txt

- Исправлен визуальный баг: Рисование номеров строк поверх фона для них.

- Сообщения передвинуты в `helper.cpp` (--help, --version)

### 1.3 & 1.3.1

**Огромное life quality обновление**

- Добавлена рисовка номеров строк левее от текста на специальной панели

- Добавлен ускоренный скролл мышью с помощью шифта

- Добавленна лабель что показывает количество строк в файле

- Исправлен баг, который возвращал сегфолт, если вы нажимаете backspace на пустой последней строке. Теперь и с этим нет проблем

### 1.2.1 & 1.2.2

**Параметры и кнопочки**

- Для контрибьюторов: Вы можете сделать новую кнопку, изменив всего пару мест в `main.cpp` (кстати, в 1.4.x это упростилось ещё сильнее). Вкратце: кнопка - теперь **класс**

- Добавлены "unnamed" & "placeholder" параметры в конфиг.

- Исправлено пару багов в `dialogues.cpp`

### 1.2

**Подсветка синтаксиса**

## Достижения

### Обычные
- [x] поделить рисовку на слова

### Достижения касательно количества кода
> **Вы можете посмотреть количество строк кода командой** `find src -type f -name "*.cpp" -exec cat {} + | wc -l`

- [x] написать 1000 строк
- [ ] написать 1500 строк
- [ ] написать 2000 строк
- [ ] написать 5000 строк

## Галлерея

![](img/img1.png)

![](img/img2.png)

![](img/img3.png)

---
---

Copyright NeoriAKM(c) | Сделано с **любовью** и **C++**
