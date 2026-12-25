# Dungeon crawler

A terminal game split into a C++ game loop, map helpers and gameplay logic. The loop reads commands and advances through numbered level files.

## Build

~~~sh
g++ -std=c++17 dungeoncrawler.cpp helper.cpp logic.cpp -o dungeon
./dungeon
~~~

## Level files required

The game prompts for a dungeon name and a number of levels. It combines the name, current room number and .txt extension to find each file. The original level files are absent from this repository. A compatible map set is required to play. Check the loadLevel implementation for the expected format.

| Keys | Action |
|---|---|
| W, A, S, D (lowercase) | Move |
| e | Wait |
| q | Quit |
