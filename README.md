# **🏥 HealthCare ChatBot 🤖**

**A Python AI chatbot** that predicts diseases from symptoms, provides descriptions, recommends precautions, and optionally speaks using `pyttsx3`.

---

## **✨ Features**
🤒 Predict diseases | 📖 Disease descriptions | 🛡️ Precautions | ⚠️ Symptom severity | 🔊 Voice support (optional)

---

## **📂 Dataset**
`Data/Training.csv` | `Data/Testing.csv` | `MasterData/symptom_Description.csv` | `MasterData/symptom_severity.csv` | `MasterData/symptom_precaution.csv`

---

## **🛠 Installation**
1️⃣ Clone: `git clone https://github.com/your-username/healthcare-chatbot.git && cd healthcare-chatbot`  
2️⃣ Install packages: `pip install -r requirements.txt`  
3️⃣ Ensure dataset folder structure as above.

---

## **▶️ Usage**
Run: `python chatbot.py` → Enter **name** 🧑‍⚕️ → Enter **symptom** 🤕 → Enter **days** ⏳ → Answer **yes/no** questions → Get disease prediction 🩺, description 📖, precautions 🛡️, and consultation advice ⚠️.

---

## **🧠 ML Models**
Decision Tree Classifier (main) | SVM (comparison) | Accuracy printed on run

---

## **🔧 Functions**
`getSeverityDict()`, `getDescription()`, `getprecautionDict()`, `tree_to_code()`, `sec_predict()`, `calc_condition()`

---

## **🔊 Voice Feature**
Uses `pyttsx3` for text-to-speech; enable by uncommenting `readn()` calls in code.

---

## **⚖️ License**
For **educational purposes only**
