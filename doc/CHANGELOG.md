# 1.0 (Init)

*commit: `d4314ef` | 12 Oct 2026*

- Its running. But you need to be in one folder with file `arial.ttf`, else it'll not run

- But you can't save text

- Code wrotten by standard of C++17

## 1.0.1 (Putty)

*commit: `3ba16e7` | 13 Oct 2026*

- Now you need to be in one folder with `etc/font.ttf`.

- Code have a commented lines for opening file. *Maybe in next update*

## 1.0.2 (Saving!)

*commit: `6d23fec` | 15 Oct 2026*

### Code

- Added 4 new includes to `main.cpp`

- New definition - `void save(const std::vector<std::string>& list)`

### Other

- New button on screen - `save`. Saving only to `etc/text.txt`

## 1.0.3 (Scrolling)

*commit: `54c5b04` | 16 Oct 2026*

### Code

- Again new definition - `void make_save_window()`

- Font now is path to `/usr/share/fonts/TTF/DejaVuSansMono.ttf` (Hardcode)

### Other

**Run Qalam anywhere!**

- Button size reducing x3

- Added Scroll

- Opening file with `qalam [filename]` - now working

- Right click to Save button - Advanced save. You can type path to save file

- Help menu. `qalam --help`

# 1.1 (First release)

*commit: `42c96b9` | 17 Oct 2026*

### Code

- Split to 3 src files (`main.cpp` `config.cpp` `saving.cpp`)

- Flag `--debug`

### Other

- README highly upgraded

- configuration file in path `~/.config/qalam/config.json`

- Window resolution raised to 1000x600

### Config

You can setup your:

- font path
- font size
- and theme

## 1.1.1 (Config changes)

*commit: `f5bb4e8` | 18 Oct 2026*

- 2 new values in config: `w_width` & `w_height`

# 1.2 (Highlight)

*commit: `b6bbfd6` | 19 Oct 2026*

- Added syntax highlight for **Assembly**

### in commit `e6a9579`

- Tab upgraded

- **CTRL+S** & **CTRL+SHIFT+S** hotkeys added

## 1.2.1 (Button = Class)

*commit: `1515b27` & `294759d` | 27 Oct 2026*

### Code

- file `saving.cpp` renamed to `dialogues.cpp`

- flags checking loop: before this commit it start checking from 0 (command). After - 1 (first flag)

- Added `std::max`s for windows size

- Creating a new button is **easy** now! Just 1 class

### Other

- Visualy button looks better now!

- 1 new button. Show cursor position. On click - moving cursor to center of screen

- 1 new hotkey - CTRL+U - moving cursor to center of screen (like click to new btn)

## 1.2.2 (config)

*commit: `d637547` | 4 Nov 2026*

- Added 2 new values to config: `placeholder` & `unnamed`.

- - placeholder: text thats will be in any empty file

- - unnamed: file if you saving it for the 1st time.

- removed all `using namespace ...` in hpp files

- buttons become 200 opacity from 255

### 1.3 (line nums)

*commit: `bd41c85` | 4 Nov 2026*

- Added line index to the left of lines

- New button (or label). Counts how many lines in file

- Control+Backspace = deleting a one word

## 1.3.1 (Cursor blinking)

*commit: `4aec8d6` | 4 Nov 2026*

- FPS parameter in config file

- Added cursor blinking

## 1.3.2 (Stricter)

### *commit: `09b4f01` | 8 Nov 2026*

- New file `helper.cpp`. For moving definitions from main, bo main.cpp have SO MANY lines (~500)

- SO many strict warning flags

- almost all `int` replaced by `size_t` or `unsigned int`

- new flag --version. Outputs copyright message.

- added check if you have non-mono font

### *commit: `3faca1d` | 9 Nov 2026*

- 2 new hotkeys: CTRL+C and CTRL+SHIFT+C

- - CTRL+C copying string under cursor

- - CTRL+SHIFT+C copying ALL file

- removed useless info in debug from 1.0

- returned `using namespace ...`, but only for `main.cpp`