# Simple bot for `worm` program from classic `bsdgames`

> Make sure to have `curses.h` library installed in your system to compile these programs
- [STACK OVERFLOW LINK](https://stackoverflow.com/questions/18277192/how-to-install-curses-h-header-fileor-the-package-including-itin-linux)
- for ubuntu
```bash
sudo apt install libncurses5-dev
```
----
## worm.c
- actual worm program in c
- to compile
```bash
gcc worm.c -o worm -lncurses
```
----
## 1d-worm.c
- worm with only head and a body `o@`
- doesn't grow in size
- allows not crashing in itself
```bash
gcc 1d-worm.c -o 1dworm -lncurses
```
----
## 1d-worm-bot.c
- automatically get's the next move based on simple calculations in `get_next_bot_move` function
- you can control the speed by changing input in `usleep()` function in while loop in main function
```bash
gcc 1d-worm-bot.c -o 1dwormbot -lncurses
```
----
## worm-bot.c
- currently same logic from `1d-worm-bot.c` but the worm will crash into itself eventually
- you can control the speed by changing input in `usleep()` function in while loop in main function
```bash
gcc worm-bot.c -o wormbot -lncurses
```
----
### ***HAPPY PROGRAMMING***		
