# SmartScrape AI 🚀

**Turn a URL into useful, analysis-ready web data.** SmartScrape AI is a
web scraping workspace that lets you create multiple jobs, run them
manually, or automate recurring extraction---all from a clean dashboard.

![SmartScrape AI dashboard](./smartscrape-dashboard.png)

## ✨ Features

-   **Simple URL-based scraping:** provide a target URL and run a
    scrape.
-   **Images and video discovery:** preview images in a gallery and view
    available video clips or follow links to the original page to play
    them.
-   **Analysis-ready exports:** download extracted results as **CSV** or
    **JSON** for your own analysis.
-   **Multiple saved jobs:** create, save, run, search, and delete
    reusable scraping jobs.
-   **Flexible automation:** run jobs manually or schedule them for
    **every 15 minutes, hourly, or daily**.
-   **Activity and overview:** review job status, run history, and
    result summaries from the dashboard.
-   **Result preview:** inspect extracted links, images, custom fields,
    and status information before exporting.

## 🧰 Tech Stack

-   **Frontend:** React + Vite
-   **Backend:** Python + Django REST Framework
-   **Data formats:** CSV and JSON

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/hemantkarne70-tech/SmartScrape-AI.git
cd SmartScrape-AI
```

### 2. Configure the environment

Configure the required environment variables in the backend and frontend `.env` files.

Install the required backend and frontend dependencies before starting the application.

### 3. Run the application

Open **three separate terminals** in VS Code.

**Terminal 1 — Start Django Backend**

```bash
cd SmartScrape-AI/backend
python manage.py runserver
```

Backend API will run at:

`http://127.0.0.1:8000/`

**Terminal 2 — Start React Frontend**

```bash
cd SmartScrape-AI/frontend
npm run dev
```

Open the frontend URL displayed in your terminal (usually `http://localhost:5173/`).

**Terminal 3 — Start the Scheduler**

Open a terminal in the project's root directory:

```bash
cd SmartScrape-AI
start_scheduler.bat
```

The scheduler enables automatic execution of your scheduled scraping jobs.

### 4. Start scraping!

Once all three services are running:

1. Open SmartScrape AI in your browser.
2. Enter a public website URL.
3. Configure your extraction options.
4. Run the scrape and preview the results.
5. Export your extracted data in CSV or JSON format.
6. Save jobs and configure recurring schedules.

> **Scheduling note:** Scheduled jobs run only while the backend and scheduler are running and configured correctly. Scraping results depend on each website and the scraper configuration. Respect website terms, robots.txt, privacy, and applicable laws. Do not bypass access controls or collect data you are not authorized to access.

## 🤝 Contributing

Suggestions, issues, and pull requests are welcome. Please open an issue
to discuss significant changes.

------------------------------------------------------------------------

## 👨‍💻 Author

**Hemant Karne**

Software Engineer | Python | Beautiful Soap | Scrape AI | Automation | Scheduler | JavaScript

GitHub: [@hemantkarne70-tech](https://github.com/hemantkarne70-tech)


⭐ If SmartScrape AI is useful to you, star the repository and share
your feedback!
