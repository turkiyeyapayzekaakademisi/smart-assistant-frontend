Streamlit ile Chatbot Arayüzü
    pip install streamlit requests
    streamlit run app.py
Frontend Uygulamasını Docker ile Test Et
    requirements.txt
    docker build -t smart-assistant-frontend .
    docker run -d -p 8501:8501 --name smart-assistant-frontend-container smart-assistant-frontend
    http://localhost:8501
Frontend Github'a Yükle ve Streamlit Cloud'da Yayınlama
    .gitignore

    git init
    git add .
    git commit -m "first commit"
    git branch -M main
    git remote add origin https://github.com/turkiyeyapayzekaakademisi/smart-assistant-frontend.git
    git push -u origin main