# 3. Getting Started
## 3.1 Prerequisites

Before you begin, make sure you have the following installed:


- [Node.js (LTS version)](https://nodejs.org/)
- [Python 3.8+](https://www.python.org/)
- [npm](https://www.npmjs.com/)
- A code editor of your choice (e.g., [VS Code](https://code.visualstudio.com/))
- [uvicorn](https://www.uvicorn.org/)  
  Install with:  
  ```bash
  pip install uvicorn
  ```


## 3.2 Project Structure

```
green-cars-esg/
├── app/                           # App Router structure 
│   ├── page.tsx                   # Entry page for frontend
│   └── ...                        # Other route files/components
├── components/                    # Frontend components
├── data/                          # CSVs, datasets
├── public/                        # Static files (images, fonts, etc.)
├── styles/                        # Tailwind & global styles
├── main.py                        # FastAPI backend
├── ...
```


## 3.3 Run the Project Locally

### 3.3.1 Clone the Repository

```bash
git clone https://github.com/Yqi111/DSS5105.git
cd green-cars-esg
```

### 3.3.2 Create Python Virtual Environment
```bash
python -m venv venv
source venv/bin/activate
```

### 3.3.3 Install Python Dependencies
```bash
pip install -r requirements.txt
```

### 3.3.4 Start the Frontend (Next.js + Tailwind)

Open the `green-cars-esg` folder in your preferred code editor or terminal. Then:


- Open **Terminal A**
- Run:

```bash
brew install node
pip install node
pip install next
npm run dev
```

The frontend will run at:  
http://localhost:3000

### 3.3.5 Start the Backend (FastAPI)

- Open **Terminal B** in the same folder
- Run:

```bash
uvicorn main:app --reload
```

The backend API will run at:  
http://127.0.0.1:8000


## 3.4 All Set!

You can now access the full system at [http://localhost:3000](http://localhost:3000).  
The frontend will connect automatically to the FastAPI backend running on port 8000.


## 3.5 Quick Test

Try the following steps:

- Select a car brand and model
- View its performance and ESG metrics
- Explore sentiment analysis
- Try Chat-GPT investment recommendation


## 3.6 Troubleshooting

- **Port already in use**  
  Kill the existing process or change the port in config

- **Backend not responding**  
  Make sure FastAPI is running at `http://127.0.0.1:8000`


