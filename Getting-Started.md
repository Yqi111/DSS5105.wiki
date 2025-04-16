# Getting Started

This guide walks you through setting up and running the **Green Cars ESG System** locally.

---

## Prerequisites

Before you begin, make sure you have the following installed:

- [Node.js (LTS version)](https://nodejs.org/)
- [Python 3.8+](https://www.python.org/)
- [VS Code](https://code.visualstudio.com/)
- [npm](https://www.npmjs.com/)
- [uvicorn](https://www.uvicorn.org/)  
  Install with:  
  ```bash
  pip install uvicorn
  ```

---

## Project Structure

```
green-cars-esg/
├── app/                 # FastAPI backend (main.py)
├── components/          # Frontend components
├── data/                # CSVs, datasets
├── public/              # Static files
├── styles/              # Tailwind & global styles
├── page.tsx             # Entry page for frontend
├── ...
```

---

## Run the Project Locally

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/green-cars-esg.git
cd green-cars-esg
```

### 2. Start the Frontend (Next.js + Tailwind)

In VS Code, open the `green-cars-esg` folder. Then:

- Open **Terminal A**
- Run:

```bash
npm install
npm run dev
```

The frontend will run at:  
👉 http://localhost:3000

### 3. Start the Backend (FastAPI)

- Open **Terminal B** in the same folder
- Run:

```bash
uvicorn main:app --reload
```

The backend API will run at:  
👉 http://127.0.0.1:8000

---

## All Set!

You can now access the full system at [http://localhost:3000](http://localhost:3000).  
The frontend will connect automatically to the FastAPI backend running on port 8000.

---

## Quick Test

Try the following steps:

- Select a car brand and model
- View its performance and ESG metrics
- Explore sentiment analysis
- Try Chat-GPT investment recommendation

---

## Troubleshooting

- **Port already in use**  
  Kill the existing process or change the port in config

- **Backend not responding**  
  Make sure FastAPI is running at `http://127.0.0.1:8000`

---

## Contact

For setup issues or feedback, feel free to raise an issue or reach out to the maintainer.
