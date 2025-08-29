# 🏡 AI-Driven Virtual Interior Designer  

An intelligent, interactive web-based assistant that simplifies the process of room design and decoration using **Artificial Intelligence, Computer Vision, and 3D Visualization**.  

This project empowers everyday users to visualize, personalize, and experiment with different interior design styles without needing professional expertise.  

---

## ✨ Features  
- 📷 **Room Image Upload** – Upload a photo or enter dimensions of your room.  
- 🎨 **Style Recommendations** – Choose from styles like *Modern, Traditional, Industrial, Scandinavian, Minimalist, Bohemian*.  
- 🛋️ **Furniture & Decor Suggestions** – AI recommends layouts, furniture, and color palettes.  
- 🖼️ **Real-Time Visualization** – Preview styled rooms through interactive 3D models and AR support.  
- 🔄 **Feedback Loop** – User feedback refines future suggestions for personalization.  
- 💰 **Cost Estimation** – Budget planning with cost-effective alternatives.  

---

## 🛠 Tech Stack  
- **Frontend:** Streamlit, HTML5, CSS3, JavaScript (Three.js for 3D rendering)  
- **Backend:** Python, Flask/Django, TensorFlow/PyTorch, OpenCV, NLP APIs  
- **Database:** PostgreSQL / MySQL / MongoDB  
- **Other Tools:** Docker, Git, AR/VR SDKs  

---

## 📐 System Architecture  
1. **User Input** – Upload photo / enter dimensions / describe style.  
2. **AI Engine** – Processes input using computer vision & ML models.  
3. **Design Generation** – Suggests furniture, layout, and colors.  
4. **Visualization** – Interactive 3D/AR preview of styled room.  
5. **Feedback & Personalization** – User feedback improves future results.  

---

## 🚀 How to Run Locally  
```bash
# Clone the repository
git clone https://github.com/Pragnavi07/AI-Interior-Designer.git
cd AI-Interior-Designer

# Create virtual environment
python -m venv interior_env
source interior_env/bin/activate   # On Windows: interior_env\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run the app
streamlit run app.py
