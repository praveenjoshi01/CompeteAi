# CompeteAI: Competitive Intelligence Pipeline

CompeteAI is an end-to-end pipeline designed to automate competitive intelligence. It scrapes competitor websites, extracts structured data using LLMs (Large Language Models), generates AI-powered competitive summaries, and renders a visual dashboard with actionable insights.

## Project Overiew

- **Scraping:** Uses Selenium to capture HTML and screenshots from competitor product pages (e.g., Dell, HP, Lenovo).
- **Extraction:** Leverages the `instructor` library and OpenAI's GPT-4o to parse unstructured web content into clear, structured data points.
- **Analysis:** Generates an Executive Summary highlighting pricing trends, product positioning, and key competitive advantages.
- **Visualization:** Renders a rich dashboard within a Jupyter Notebook, featuring pricing comparison charts, hero banner galleries, and more.

## Files in this Repository

- `competeai_e2e_v3.ipynb`: The primary Jupyter Notebook containing the full pipeline execution and results.
- `competeai_e2e_v3.html`: A static HTML version of the notebook for easy viewing in a browser.
- `requirements.txt`: List of Python dependencies required to run the project.

## How to Use

1. **Install Dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
2. **Setup API Keys:** Ensure you have an `.env` file with your `OPENAI_API_KEY`.
3. **Run the Notebook:** Open `competeai_e2e_v3.ipynb` in your preferred Jupyter environment and execute the cells.

## Credits
Built as a demonstration of AI-driven competitive analysis.
