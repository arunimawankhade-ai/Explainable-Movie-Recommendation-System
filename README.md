# Movie Orbit 🎬
#Demo
Streamlit interface of Movie Orbit showing movie recommentations

Movie Orbit is a simple and intelligent movie recommendation system that helps users discover movies similar to the one they like.

Select a movie, and the system will suggest other movies with similar themes, genres, and content.

🚀 Features:

• Recommends movies similar to the selected movie  
• Uses movie metadata like genres, keywords, cast, and overview  
• Displays recommended movie posters  
• Clean and interactive interface built using Streamlit  

🧠 How It Works:

1. Movie datasets are cleaned and combined.
2. Important features like genres, keywords, cast, and overview are merged into a single text column.
3. The text is converted into numerical vectors using **CountVectorizer**.
4. **Cosine Similarity** is used to measure similarity between movies.
5. The system recommends the **top 5 most similar movies**.

🛠 Technologies I Used :
Python  
Pandas  
Scikit-learn  
NLTK  
Streamlit  

📊 Dataset :
This project uses the **TMDB 5000 Movie Dataset** from Kaggle.

 🎯 Goal of My Project
The goal of Movie Orbit is to demonstrate how **content-based recommendation systems** work and how machine learning can be used to improve user experience in entertainment platforms.

👩‍💻 Author
Arunima Wankhade  
AI Engineering Student
