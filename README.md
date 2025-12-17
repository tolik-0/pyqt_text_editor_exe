# pyqt_text_editor_exe

Windows standalone build of the PyQt text editor, packaged with PyInstaller.

## Download / Run

1. Download `pyqt_text_editor.exe` from this repository (or from Releases if you publish one).
2. Double-click it to run.

Notes:
- Built with `--windowed` (no console window).
- On first start, Windows SmartScreen may show a warning for unsigned executables.

## How it was built (for reference)

From the project folder:

```powershell
python -m PyInstaller --noconfirm --clean --name "pyqt_text_editor" --windowed --onefile --icon "favicon.ico" text_editor.py
```

The resulting file is:
- `dist/pyqt_text_editor.exe`
