# How to run the program

1. Open cmd on Windows, or Terminal on Mac.

2. Type this command to go to the Python folder inside your program (if you saved it on your Desktop):

```
cd Desktop/sky-python-music-sheet-maker/python
```

Notes for troubleshooting:

This `cd` (change directory) command is to change your current folder to the Python folder inside `sky-python-music-sheet-maker`. Replace the filepath with where the Python folder is located on your computer if your folder structure turns out to be different.

This folder will have files called `main.py`,  `instrument.py`, `modes.py`, `notes.py` `parser.py`,  `render.py`. You can type `ls -la` to check the contents of the current folder.

3. Type this command to run the program:

  - **Windows:** 

```
python main.py
```

  - **Mac:** 

```
python3 main.py
```

Prompts will appear asking for input mode and notation. Press <kbd>Enter ↲ </kbd> to submit.

```text
===== NEW SONG =====
Choose input mode:

1) Use QWERT ASDFG ZXCVB/AZERT  as keyboard.
2) Type in the command line.
3) Import a text file.
Mode (1-3): 
```

```text
Choose your notation:

1) Sky notation (A1 A2 A3 A4 A5, B1 B2 B3 B4 B5, C1 C2 C3 C4 C5)
2) Western (C4 D4 E4 F4 G4 A4 B4)
3) Jianpu (1 2 3 4 5 6 7, followed by + or - for octaves)
Mode (1-3): 

```

See below for a cheatsheet. When your song is done, it will tell you where your song is located. Double-click on the HTML file to open it in a web browser. 

(You may want to zoom out in the browser for smaller icons.)