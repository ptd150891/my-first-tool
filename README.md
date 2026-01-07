# 🎬 Image & Audio to Video Converter

A simple and efficient Python utility that merges a static image and an audio file into a video file (`.mp4`) using **FFmpeg**.

## 🚀 Features

- **Automated Looping:** Loops the image to match the length of the audio.
- **Auto-Stop:** Automatically cuts the video when the audio ends (using `-shortest`).
- **High Compatibility:** Uses `H.264` (video) and `AAC` (audio) codecs with `yuv420p` pixel format, ensuring the video plays on all devices and browsers.
- **Optimization:** Tuned for still images to keep file size low.

## 🛠️ Prerequisites

Before running this script, ensure you have the following installed:

1.  **Python 3.x**: [Download Python](https://www.python.org/downloads/)
2.  **FFmpeg**: This is the core engine. You must install it and add it to your system's PATH.
    *   *Windows:* [Guide to install FFmpeg](https://ffmpeg.org/download.html)
    *   *Mac:* `brew install ffmpeg`
    *   *Linux:* `sudo apt install ffmpeg`

To verify if FFmpeg is installed, run this in your terminal:
```bash
ffmpeg -version


📂 Project Structure
code
Code
├── input.jpg         # Your source image
├── input.mp3         # Your source audio
├── main.py           # The Python script
└── README.md         # Documentation
📖 How to Use
Clone this repository or download the source code.
Place your image file in the project folder and rename it to input.jpg.
Place your audio file in the project folder and rename it to input.mp3.
(Alternatively, edit the main.py file to change the input filenames).
Run the script:
code
Bash
python main.py
Wait for the process to finish. The output file video_output.mp4 will appear in the same directory.
⚙️ How it Works
The script constructs and executes the following FFmpeg command:
code
Bash
ffmpeg -loop 1 -i input.jpg -i input.mp3 -c:v libx264 -tune stillimage -c:a aac -b:a 192k -pix_fmt yuv420p -shortest video_output.mp4
-loop 1: Creates a video stream from the single image.
-tune stillimage: Optimizes compression for non-moving content.
-shortest: Ends the video stream when the audio stream finishes.
📝 License
This project is open-source and available for personal or educational use.
