# Video to ASCII Art Player
A Python-based application that converts local video files into animated ASCII art and plays them directly in the Windows Command Prompt or Windows Terminal.
## Features
- Converts video frames into ASCII characters.
- Supports RGB-colored ASCII output.
- Supports monochrome mode.
- Adjustable playback speed.
- Customizable ASCII character palette.
- Supports inverted brightness.
- Automatic terminal-size adjustment.
- Full-screen terminal playback.
- Keyboard interruption using `Ctrl + C`.
## Technologies Used
- Python
- OpenCV (`cv2`)
- NumPy
- argparse
- ANSI Escape Codes
## Requirements
Install the required Python libraries:
```bash
pip install opencv-python numpy
```
## Project Structure
```text
Video-to-ASCII-Art/
│
├── main.py
├── video.mp4
├── README.md
└── requirements.txt
```

## How to Run
1. Clone or download this repository.
2. Install the required libraries.
3. Place your video in the project folder and name it `video.mp4`.
4. Run:
```bash
python main.py
```
You can also specify a video file:
```bash
python main.py myvideo.mp4
```
## Customization
```bash
python main.py video.mp4 --speed 1
python main.py video.mp4 --mono
python main.py video.mp4 --invert
python main.py video.mp4 --width 100
python main.py video.mp4 --fill
```
## Controls
- `Ctrl + C` – Stop playback.
## Project Objective

The objective of this project is to demonstrate video processing and image-to-text conversion using Python, transforming ordinary video frames into animated ASCII art.
