# AICTE - Face Attendance

A simple **Face Recognition Attendance System** built with **Flask, OpenCV, and face_recognition**.  
This project allows students/teachers to mark attendance by scanning their face through a webcam.

---

## 🚀 Features
- Face recognition-based attendance marking.
- Real-time camera capture and matching.
- Attendance stored in **SQLite Database**.
- Simple and responsive web interface.
- Confidence score for recognition accuracy.

---

## 📸 Demo
![App Screenshot](./6ff91b17-cb54-442e-ac48-28e6a0a134e1.png)

---

## 🛠️ Tech Stack
- **Frontend**: HTML, CSS (Flask templates)
- **Backend**: Flask (Python)
- **Database**: SQLite
- **Libraries**:
  - OpenCV
  - face_recognition
  - dlib
  - sqlite3

---

## ⚙️ Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/AICTE-Face-Attendance.git
   cd AICTE-Face-Attendance
Create virtual environment

bash
Copy
Edit
python -m venv venv
source venv/bin/activate   # On Linux/Mac
venv\Scripts\activate      # On Windows
Install dependencies

bash
Copy
Edit
pip install -r requirements.txt
Run the app

bash
Copy
Edit
python app.py
Open browser and go to:

cpp
Copy
Edit
http://127.0.0.1:5000
📂 Project Structure
csharp
Copy
Edit
AICTE-Face-Attendance/
│-- app.py                 # Main Flask app
│-- attendance.db          # SQLite Database
│-- static/                # CSS, JS, images
│-- templates/             # HTML templates
│-- dataset/               # Face images
│-- requirements.txt       # Dependencies
│-- README.md              # Project documentation
📊 Database Schema (SQLite)
attendance

id (Primary Key)

name

date

time

📝 Usage
Start the app and click "Scan & Mark".

The system captures a photo and checks against stored dataset.

If matched, attendance is marked with a confidence score.

🔮 Future Enhancements
Fingerprint + Face hybrid attendance.

Cloud database (Firebase / MySQL).

Live dashboard for admin.

Export attendance in Excel/CSV.
