
## What We'll Be Building

An intelligent data analytics assistant that can:
- Load and explore datasets through natural language
- Generate pandas code from your questions
- Perform complex data analysis without memorizing syntax
- Create visualizations automatically

Example: Instead of writing `df.groupby('category')['sales'].mean()`, you'll just ask: *"What's the average sales by category?"*

## Environment Setup

### Prerequisites
- Python 3.11 or higher
- OpenAI API key (If you don't have one, send an email to your Build Fellow and they will help you get one to use for this project)
- Basic familiarity with Python and pandas

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd build-ai-explorer-starter
   ```

2. **Install uv (Python package manager)**
   
   We use `uv` for fast, reliable package management, and it's a great way to manage Python dependencies.
   Please follow the instructions [here](https://docs.astral.sh/uv/getting-started/installation/#installing-uv) to install `uv`.

3. **Set up your OpenAI API key**
   
   Copy the sample environment file:
   ```bash
   cp .env.sample .env
   ```
   
   Edit `.env` and add your OpenAI API key:
   ```
   OPENAI_API_KEY=<add your OpenAI API key here>
   ```

4. **Install dependencies**
   ```bash
   uv sync
   ```

5. **Test your setup**
   ```bash
   uv run python test_setup.py
   ```
   
   You should see a joke about Large Language Models!

## Project Structure

```
build-ai-explorer-starter/
├── .env.sample          # Template for API keys
├── test_openai.py       # Test script for OpenAI connection
├── pyproject.toml       # Project dependencies
└── README.md            # This file
```

As we progress, we'll add:
- `notebooks/` - Weekly Jupyter notebooks for each session
- `src/` - Core agent code
- `data/` - Sample datasets
- `docs/` - Documentation/slides for the project

## Working with the Project

### Running Jupyter Notebooks
```bash
uv run jupyter lab
```
This opens JupyterLab in your browser where you can run the code in the notebooks.

### Running Python Scripts
```bash
uv run python your_script.py
```

### Adding New Dependencies
```bash
uv add package-name
```

## Troubleshooting

### "API key not found" error
- Make sure you created a `.env` file (not `.env.sample`)
- Check that your API key starts with `sk-`
- Ensure the `.env` file is in the project root directory

### "Module not found" errors
- Run the Python script with `uv run python` instead of just `python`
- Make sure you ran `uv sync` to install dependencies

### "Connection error" with OpenAI
- Verify your API key is valid at [platform.openai.com](https://platform.openai.com)
- Check your internet connection
- Ensure you have credits in your OpenAI account

## Getting Help

- **During class**: Ask questions! No question is too basic
- **Between classes**: Use the course Discord/Slack channel to ask questions, or email your Build Fellow
