# 👁 People Counting System using Computer Vision

A Python-based *real-time people counting system* that detects, tracks, and counts people crossing a defined line using *OpenCV* and *deep learning models* (MobileNet SSD or YOLO).

---

## 🚀 Features

- 🧠 *Real-time person detection* using deep learning  
- 🎯 *Accurate tracking* with centroid tracking algorithm  
- 📊 *Entry/Exit counting* across a customizable line  
- ⚙ Configurable detection confidence, model, and frame skip  
- 💾 Option to *save processed video and statistics*  
- 🖥 Works with *video files* or *live webcam feed*

---

## 🛠 Requirements

Make sure you have Python 3.8+ installed.  
Then install dependencies:

```bash
pip install -r requirements.txt

Or install manually:

pip install opencv-python numpy imutils


---

🧩 Project Structure

PeopleCountingSystem/
│
├── people_counter.py         # Main application
├── src/
│   ├── detector.py           # Handles person detection
│   ├── tracker.py            # Tracks people across frames
│   ├── counter.py            # Entry/Exit counting logic
│   ├── visualizer.py         # Draws results on video
│   └── config.py             # Configuration constants
│
└── output/
    ├── output_video.mp4      # Optional saved output
    └── statistics.txt        # Auto-generated report


---

▶ How to Run

🎥 From Webcam

python people_counter.py -i 0

📂 From Video File

python people_counter.py -i path/to/video.mp4

💾 Save Output Video

python people_counter.py -i video.mp4 -o output/output.mp4

⚡ Skip Frames for Speed

python people_counter.py -i 0 -s 2


---

⚙ Command Line Options

Flag	Description	Example

-i, --input	Input source (video path or camera index)	-i 0
-o, --output	Save processed video output	-o output/output.mp4
-m, --model	Detection model (mobilenet_ssd or yolo)	-m yolo
-c, --confidence	Minimum detection confidence	-c 0.5
-l, --line-position	Counting line position (0.0 to 1.0)	-l 0.5
-s, --skip-frames	Skip frames for faster performance	-s 2
--no-display	Disable display window	--no-display



---

📈 Example Output

When running, you’ll see live updates like:

[INFO] Starting People Counting System...
[INFO] Model: mobilenet_ssd
[INFO] Video properties: 1280x720 @ 30 FPS
[INFO] Counting line at Y=360
[INFO] Processing video... Press 'q' to quit

At the end, a summary like:

==========================================
FINAL STATISTICS
==========================================
Total Entries: 15
Total Exits: 13
Current Inside: 2
Frames Processed: 1200
Average FPS: 27.4
Total Time: 43.8 seconds
==========================================


---

💡 Future Improvements

🧩 Add custom deep learning model (YOLOv8 / EfficientDet)

🌐 Web-based dashboard for remote monitoring

📦 Integration with Raspberry Pi or edge devices

🔊 Voice alerts when crowd limit is reached



---

🤝 Contributing

Pull requests are welcome!
If you'd like to improve detection accuracy or optimize performance, feel free to fork the project and contribute.


---

🧑‍💻 Author

Md Zeesan Khan
💼 Computer Vision & Machine Learning Enthusiast
🌐 [github.com/zeesankhan]
mail - kzeesan12@gmail.com

---

🪪 License

This project is licensed under the MIT License — feel free to use and modify it.


---

⭐ If you like this project, give it a star on GitHub — it motivates me to build more awesome stuff!
