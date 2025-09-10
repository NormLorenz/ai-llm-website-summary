# ai-llm-website-summary

This project is a Python application that summarizes the contents of any website using OpenAI's language models. It fetches a website, extracts its main text content, and generates a concise summary in Markdown format.

## Features
- Fetches and parses website content using BeautifulSoup
- Removes irrelevant elements (scripts, styles, images, inputs)
- Uses OpenAI's API to generate a summary
- Outputs the summary in Markdown
- Command-line interface for user input

## How it works
1. The user provides a website URL.
2. The app fetches and parses the website, extracting the main text and title.
3. It constructs a prompt and sends it to OpenAI's chat completion API.
4. The model returns a Markdown summary, which is displayed to the user.

## Usage
Run the application and enter a URL when prompted:

```
uv run main.py
```

## Requirements
- Python 3.8+
- OpenAI API key (set in a `.env` file)
- Packages: requests, beautifulsoup4, python-dotenv, openai, IPython

## Example
```
Enter a URL to summarize: https://sullivanexcavatinginc.com
```

The app will print a Markdown summary of the website.
