# GradeSphere – Universal GPA Calculator

GradeSphere is a modern, responsive, and robust Flask-based web application to calculate Semester Grade Point Average (SGPA) and Cumulative Grade Point Average (CGPA) effortlessly.

## Requirements
- Python 3.8+
- pip (Python package installer)

## Local Setup Instructions

1. **Clone or Download the Repository**
   Ensure you have downloaded all files into a directory (e.g., `gradesphere`).

2. **Set Up a Virtual Environment** (Optional but recommended)
   ```bash
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate
   ```

3. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the Application**
   ```bash
   python app.py
   ```

5. **Access the App**
   Open your browser and navigate to `http://127.0.0.1:5000/`.

## Deployment Instructions

### Deploying to Render (Free Tier)
1. Push your code to a GitHub repository.
2. Sign up on [Render.com](https://render.com) and click **New > Web Service**.
3. Connect your GitHub repository.
4. Set the following options:
   - **Environment**: Python
   - **Build Command**: `pip install -r requirements.txt`
   - **Start Command**: `gunicorn app:app`
5. Click **Create Web Service**. Render will automatically deploy your app and provide a live URL.

### Deploying to Railway
1. Push your code to a GitHub repository.
2. Sign up on [Railway.app](https://railway.app/).
3. Click **New Project** and choose **Deploy from GitHub repo**.
4. Railway will automatically detect the Python environment from `requirements.txt` and install everything.
5. In the Railway dashboard for your service, go to **Settings > Domains** and click **Generate Domain** to get a public URL for your application.

## Directory Structure
- `app.py`: Main Flask application handling routing and API endpoints.
- `utils/calculator.py`: Core logic for mathematical GPA calculations.
- `static/`: Contains Custom CSS (`style.css`) and JavaScript logic (`script.js`).
- `templates/`: Jinja HTML templates (UI).
- `requirements.txt`: Python dependencies.

## Key Technical Features
- **Frontend Engine**: Fast Jinja2 Templating
- **UI Architecture**: Tailwind CSS + Glassmorphism / Neumorphism Styling
- **Async Interactions**: Modern Fetch API with backend interactions
- **State Persistence**: Uses Flask sessions locally and browser LocalStorage for User Theme preferences
