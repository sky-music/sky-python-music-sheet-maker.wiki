Notes for troubleshooting:

This `cd` (change directory) command is to change your current folder to the Python folder inside `sky-python-music-sheet-maker`. Replace the filepath with where the Python folder is located on your computer if your folder structure turns out to be different.

This folder will have files called `main.py`,  `instrument.py`, `modes.py`, `notes.py` `parser.py`,  `render.py`. You can type `ls -la` to check the contents of the current folder.

***

'Can't find module named PIL':

> In shell, run:
>
> ```
> pip install Pillow
> ```
>
> Attention: PIL is deprecated, and pillow is the successor.

from http://stackoverflow.com/questions/8863917/ddg#22722950