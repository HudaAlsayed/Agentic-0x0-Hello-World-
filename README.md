# Agentic 0x0 — Hello, World!

## About the Project

This project explores the basics of prompt engineering and AI-powered content generation.

Using a journalist persona, I experimented with different prompts to generate introductions, news headlines, and complete news articles.

The project progresses from simple browser-based AI prompts to Python scripts that communicate with the Groq API.

## Journalist Persona

- **Name:** Rachel Green
- **Publication:** The Circuit Journal
- **Specialty:** Artificial intelligence and emerging technologies
- **Writing Style:** Insightful, engaging, analytical, and accessible

## Project Structure

```text
agent0/
│
├── ex00/
│   └── SKILLS.md
│
├── ex01/
│   └── SKILLS.md
│
├── ex02/
│   ├── article.py
│   ├── style.css
│   ├── index.html
│   └── SKILLS.md
│
├── ex03/
│   ├── article.py
│   ├── style.css
│   ├── index.html
│   └── SKILLS.md
│
├── .env
├── .gitignore
└── README.md
```

## Exercises

### Exercise 00 — Journalist Identity

Created a journalist persona by experimenting with AI prompts.

**What I learned:**
- How to write a journalist introduction.
- How specific instructions influence AI responses.
- How to establish an AI persona using a prompt.

### Exercise 01 — Title Generation

Used different prompts to generate headlines for the same news event.

The selected event was about a new AI assistant designed to help students with their studies.

**What I learned:**
- How to generate different headlines.
- How adding context improves AI responses.
- How to compare and evaluate generated titles.

### Exercise 02 — First API Call

Created a Python script that communicates with the Groq API to generate a news title and introduction.

**What I learned:**
- How to use Python functions.
- How to separate system prompts and user prompts.
- How to make an API request.
- How to use environment variables to protect API keys.
- How to generate an HTML page using an AI response.

### Exercise 03 — Front Page

Extended the project to generate two complete articles using exactly two API calls.

The two versions cover the same event but use different writing styles:

**Serious Article**
- Professional and informative.
- Balanced journalistic tone.
- Focuses on the benefits and concerns surrounding AI in education.

**Satirical Article**
- Uses dry, deadpan humour.
- Presents the same event from a humorous perspective.
- Highlights concerns about students becoming dependent on AI.

**What I learned:**
- How to make multiple API calls.
- How to generate different writing styles.
- How to combine AI-generated responses.
- How to display generated content in HTML.
- Why AI-generated information must be fact-checked.

## Technologies Used

- **Python 3** — Programming language.
- **Groq API** — AI-powered text generation.
- **HTML** — Displaying generated articles.
- **CSS** — Styling the generated pages.
- **Markdown** — Project documentation.
- **VS Code** — Development environment.

## Setup and Installation

### 1. Clone the repository

```bash
git clone YOUR_REPOSITORY_URL
cd agent0
```

### 2. Install the required Python package

```bash
pip install groq python-dotenv
```

### 3. Configure your API key

Create a `.env` file in the project root:

```text
GROQ_API_KEY=your_groq_api_key
```

Replace `your_groq_api_key` with your own Groq API key.

**Important:** Never publish your API key or upload your `.env` file to GitHub.

### 4. Run Exercise 02

```bash
cd ex02
python3 article.py
```

Open the generated `index.html` file in your browser.

### 5. Run Exercise 03

```bash
cd ../ex03
python3 article.py
```

The script makes two API calls and generates an `index.html` page containing both article versions.

Open the generated page in your browser.

## Important Notes

- Exercises 00 and 01 focus on prompt engineering.
- Exercises 02 and 03 use the Groq API.
- Exercise 03 generates two different article styles using exactly two API calls.
- AI-generated content should always be reviewed for accuracy.
- Generated quotes and unsupported details must not be presented as verified facts.

## What I Learned Overall

Through this project, I learned how to:
- Design and improve AI prompts.
- Create and maintain a consistent journalist persona.
- Communicate with an AI model through an API.
- Use Python to process AI-generated responses.
- Generate and display HTML content.
- Compare different AI writing styles.
- Recognize the importance of fact-checking AI-generated information.

---

**Project:** Agentic 0x0 — Hello, World!  
**Publication:** The Circuit Journal  
**Journalist:** Rachel Green
