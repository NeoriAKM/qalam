![C++](https://img.shields.io/badge/C%2B%2B-17-blue)
![SFML](https://img.shields.io/badge/SFML-3.1-green)
![License](https://img.shields.io/badge/License-MIT-yellow)
![Last commit](https://img.shields.io/github/last-commit/NeoriAKM/qalam?color=red)

[Русский README здесь](doc/README.RU.md)

[Esperanta README çi tie (Coming soon...)](doc/README.EO.md)

# Qalam - Text editor (v1.4.01)

My first C++ project. A lightweight text editor written in C++ using SFML.

As of today, it contains **1.1K** lines of C++ code (and 169 in hpp files).

The name comes from the Arabic word **قلم** (qalam), meaning "*pen*".

## Features
- Basic work with lines and saving, like any other text editor
- Custom font, font size, and color manipulations via config file
- syntax highlight (only for NASM, and some for C++/C)
- (soon) Mods on Wren language

## Using

- C++17
- CMake for building
- [SFML 3](https://www.sfml-dev.org/) (Graphics, Window, System)
- [nlohmann/json](https://github.com/nlohmann/json)
- [wren](https://wren.io)
- [TinyFileDialogs](https://sourceforge.net/projects/tinyfiledialogs)

## Dependencies
- C++17 compiler (GCC/Clang)
- CMake (3.16+)
- [SFML 3](https://www.sfml-dev.org/) (Graphics, Window, System)
- [nlohmann/json](https://github.com/nlohmann/json)
- [wren](https://wren.io)

> And: recommended OS is linux. Often - Arch

*Install all on Arch Linux:*

```bash
sudo pacman -S cmake sfml nlohmann-json
yay -S wren
```

## Build

```bash
cmake -B build # once
cmake --build build
```

## Run

```bash
./build/qalam [filename]
```

## Hotkeys

|    Hotkey    |                    Doing                   |
|:-------------|:------------------------------------------:|
| Ctrl+Scroll  | scrolling 2x faster                        |
| Ctrl+S       | saving file                                |
| Ctrl+Shift+S | choosing a dir to save file                |
| Ctrl+U       | moving cursor to center of screen          |
| Ctrl+C       | Copying string under cursor                |
| Ctrl+Shift+C | Copying all file to clipboard              |
| Ctrl+V       | pasting text from clipboard                |
| Ctrl+D       | copying string under cursor to next string |
| Ctrl+O       | open file                                  |

## Flags

You can use some flags. Thats **tab** of all flags

| flag | 1-letter flag | doing |
|:----:|:-------------:|:-----:|
| `--help` | `-h` | for reference |
| `--debug` | `-d` | for debug msgs in shell |
| `--version` | `-v` | shows version and license |
| `--nomods` | `-m` | turn off mods launch |

## Configuration

config file is located at `~/.config/qalam/config.json`. Sorry, windows users, I don't know how to make configs for windows.

Standard config:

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

- `font_size` - size for your font. type - unsigned int
- `font` - absolute path to your font. `/usr/share/fonts/TTF/DejaVuSansMono.ttf` - path only for Arch linux
- `fps` - unsigned int typed value. Contains max FPS for Qalam window

- `w_width` and `w_height` - resolution of window. Dynamic window resizing is not realized yet

- `unnamed` - string-value. If you opening Qalam without specifying a file, you will open this file

- `fg_c` & `bg_c` - colors for background and foreground. Values are stored with decimal RGB

## Mods

Mods are VERY simple. Mod need to be in `~/.config/mod1.wren` Have only 1 command - `System.print`. I don't realized it to end yet. Who can help me pliz

## Changelog

### 1.4.01

**Information about file**

- Removed useless button thats shows count of lines in file. Removed, because cursor-pos button can do the same and more.

- Added info label that showing filename, and little star if not saved.

### 1.4

**open button and file dialogs**

- New button for users who launching file from **desktop icon** or **rofi/wofi** *(and etc.)* - ***Open button***

- Output of lines now doing by-words

### 1.3.4

**Themes micro patch**

- New values in JSON config

- themes officially removed, and replaced by manual redacting decimal RGB color in config

- Optimisation for mouse scrolling

### 1.3.3

**Mods origin**

- More definitions been moved to helper file

- Added MODS!

### 1.3.2

**Life quality**

- 2 new hotkeys. Ctrl+C copying string under cursor, Ctrl+Shift+C - copying all file.

- Added so many warning flags to CMakeLists.txt

- Fixed visual bug: It is draws lines over the background of numbers.

- Messages moved to new file - `helper.cpp` (--help, --version)

### 1.3 & 1.3.1

**BIG life quality**

- Added string indexes lefter from text

- Added 2x modifier to scroll with pressed control

- Added label thats showing strings count

- Fixed bug, thats going segfault if you press backspace on empty last line. Now thats okay

### 1.2.1 & 1.2.2

**Parameters n Buttons**

- For contributors: You can make button with 1 variable. I made class Button

- added "unnamed" & "placeholder" parameters to config.

- fixed few bugs in `dialogues.cpp`

### 1.2

Syntax highlight

## Milestones

### normal
- [x] split draw cycle to tokens

### lines count
> **You can check lines count with command** `find src -type f -name "*.cpp" -exec cat {} + | wc -l`

- [x] get 1000 lines
- [ ] get 1500 lines
- [ ] get 2000 lines
- [ ] get 5000 lines

## Gallery

![](img/img1.png)

![](img/img2.png)

![](img/img3.png)

---
---

Copyright NeoriAKM(c) | made with **love** and **C++**
