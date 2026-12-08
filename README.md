# LinkedList Visualization

A Qt desktop app that visualizes a doubly linked list — see insertions, deletions and searches happen live.

## What it does

A graphical doubly linked list with:

- **Insert** — at head, at tail, or at a position
- **Delete** — head, tail, or at a position
- **Search** — find a value in the list
- **Clear** — empty the whole list

Each node stores an `int` with `prev` / `next` pointers, visualized in the Qt window.

## Build & run

Requires Qt 5/6 with Widgets and a C++17 compiler.

Open `LinkedList_visualization.pro` in Qt Creator and run it, or from the command line:

```bash
qmake LinkedList_visualization.pro
make
./LinkedList_visualization
```

## Project structure

- `main.cpp` — Qt application entry point
- `mainwindow.h` / `mainwindow.cpp` / `mainwindow.ui` — GUI
- `doublylinkedlist.h` / `doublylinkedlist.cpp` — `Node` and `DoublyLinkedList` (`insertHead`, `insertTail`, `insertAt`, `deleteHead`, `deleteTail`, `deleteAt`, `search`, `clear`)
- `LinkedList_visualization.pro` — qmake project, Qt core + gui + widgets, C++17

## Author

Mohamed Abed ([@M5Abed](https://github.com/M5Abed))
