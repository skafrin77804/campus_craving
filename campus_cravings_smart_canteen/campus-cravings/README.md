# Campus Cravings – Smart Canteen Management App

A Streamlit + Pandas smart canteen application.

## Features
- Food menu with prices, categories and availability
- Search and category filtering
- Add to cart, remove items and change quantities
- Bill generation and order placement
- Order status tracking: Placed, Preparing, Ready, Completed, Cancelled
- Dashboard with total orders, sales, popular food items and order history
- Food management to add items and control availability
- SQLite storage for the starter project

## Run locally

```bash
pip install -r requirements.txt
streamlit run app.py
```

## GitHub

```bash
git init
git add .
git commit -m "Campus Cravings smart canteen app"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/campus-cravings.git
git push -u origin main
```

## Deploy on Render

1. Push this project to GitHub.
2. In Render, choose **New + → Blueprint**.
3. Connect the repository.
4. Render reads `render.yaml`; click **Apply**.

Note: SQLite files on a free Render instance may be lost after restart/redeploy. For permanent order history, connect PostgreSQL or a persistent disk.
