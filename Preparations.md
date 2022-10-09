## 31. July '22
Alright, here we go. Yet I have decided to use C++ and created the project files and this repo but didn't start do develop the code. First I want to talk to a friend of mine about GUIs, so I can adjust how I will code everything to the GUI - if necessary. Until then I will use the time to think about a general structure. My plan is to check out namespaces in order to create a namespace for my chess game. There wasn't much more to prepare, so I'll edit this page next time when I have decided on a GUI.

## 01. August '22
After talking with Stax once more, I join him in creating the chess game based on the console first using unicode symbols for the pieces. Later on I might add a classic GUI.

## 09. October '22
Within the past week I have added functions to check if the pieces are on the field, moves are forbidden, etc. (still have to be completed partially). Furthermore, I decided to only offer an English version of the game for now. Later on I might add German as second language - we'll see. Besides that, I encountered a major issue with MSVC. It bothered me with an error that a class wouldn't be part of the namespace, which is completely wrong. I double-checked everything and even re-coded it. Deleting all .vscode and build/ files didn't help either. So I guess I'm stuck with adding my tui class to the main header (FC-Chess.h) for now, unless I use another compiler.
The next steps are finishing the movement checks and then I'll have to take a look at the tui. Stax recommended me to check out cpp-terminal, which I'll be doing.
Regardless of that, I wanna thank Stax for the support during this still starting project. I'm continuously chatting with him about questions or issues I have and his expertise really helps me.