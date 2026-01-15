# VOIS-AI-Network-Intrusion-Detection-System

AI-Based Network Intrusion Detection System (NIDS)
📌 Project Overview
This project is an AI-based Network Intrusion Detection System developed during my internship. It uses Machine Learning (Random Forest) to detect whether network traffic is normal (benign) or an attack. The project is built using Python and Streamlit.

🚀 Features

Detects network attacks using ML
Uses Random Forest algorithm
Simple and interactive Streamlit web app
Displays prediction results clearly
Explains detected packets using Groq AI (optional)


🛠️ Technologies Used

Python
Streamlit
Scikit-learn
Pandas
NumPy
Groq API (for explanation)


📂 Project Structure
VOIS_Project_code/
│── app.py
│── Friday-WorkingHours-Afternoon-DDoS.pcap_ISCX.csv
│── README.md

⚙️ Installation
Make sure Python is installed on your system.
Install required packages:
pip install streamlit pandas numpy scikit-learn groq

▶️ How to Run the Project

Open Command Prompt
Go to project folder:

cd path_to_project_folder

Run the app:

python -m streamlit run app.py

App will open in browser at:

http://localhost:8501

🔑 Groq API Key (Optional)
This project can use Groq AI to explain the detected network packets.
Steps:

Create a free Groq account
Generate an API key
Enter the API key in the Streamlit sidebar

If you do not add the key, the project will still run normally.

🧪 How It Works

The dataset is loaded into the system
Data is cleaned and prepared
Random Forest model is trained
A random network packet is selected
The model predicts whether it is:

BENIGN (Safe)
ATTACK (Malicious)


Result is shown on the screen


📊 Dataset

CICIDS 2017 Dataset
File used: Friday-WorkingHours-Afternoon-DDoS.pcap_ISCX.csv


📌 Use Case

Learning cybersecurity
Understanding network attacks
Internship and academic project
Machine learning practical application


⚠️ Note

Run this project only using Streamlit
Do not run using python app.py
Always use:

python -m streamlit run app.py

📈 Future Improvements

Add more attack types
Improve model accuracy
Add real-time packet capture
Store logs in database


🎓 Internship Note
This project was created as part of my internship to understand:

Cybersecurity concepts
Network intrusion detection
Practical use of Machine Learning


👤 Author
Shivraj Gupta
BSc Computer Science Student

📜 License
This project is for educational and internship purposes only.

🙌 Acknowledgement

CICIDS 2017 Dataset
Streamlit Community
Scikit-learn Documentation
