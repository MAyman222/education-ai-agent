
# Quiz Coach — Local

An AI-powered Chrome extension that assists students with online practice quizzes using locally hosted Large Language Models (LLMs).

Quiz Coach detects questions directly from supported webpages, generates suggested answers using a local AI model, and helps users complete and review practice quizzes without manually copying questions into a chatbot.

## Key Features

- **Automatic Question Detection** — Identifies multiple-choice and short-answer questions directly from webpages.
- **Local AI Integration** — Connects to Ollama and OpenAI-compatible local model servers.
- **AI-Powered Answering** — Generates answers and can automatically select options or fill answer fields.
- **Automated Quiz Navigation** — Supports scrolling, moving between questions, and interacting with recognised quiz controls.
- **Answer Explanations** — Provides explanations to help users understand suggested answers.
- **Study Material Integration** — Supports local study notes and optional reference retrieval to improve answer context.
- **Answer Validation** — Detects uncertain or inconsistent AI responses and flags them for review.
- **Privacy & User Control** — Uses locally hosted models and requires explicit permission for reading and submitting answers.

## Technologies Used

| Technology | Purpose |
|---|---|
| JavaScript | Application logic and browser automation |
| HTML & CSS | Chrome extension user interface |
| Chrome Extension API (Manifest V3) | Browser integration, permissions, and messaging |
| DOM API | Webpage question detection and interaction |
| Ollama | Local AI model hosting and inference |
| Large Language Models (LLMs) | Question analysis and answer generation |
| HTTP API & JSON | Communication between the extension and AI models |

## How It Works

1. **Question Detection:** JavaScript reads the webpage's DOM to identify questions, answer options, and input fields.
2. **AI Processing:** The extracted question is sent to a locally running language model through Ollama's HTTP API.
3. **Answer Generation:** The AI model analyses the question and returns a structured response.
4. **Response Validation:** The extension checks the generated answer against the available options and flags uncertain responses.
5. **Browser Interaction:** The extension can select answers, fill text fields, and navigate between questions with the required permissions.
6. **Learning Support:** Users can review suggested answers and request explanations.

## Installation

### Prerequisites

- Google Chrome
- [Ollama](https://ollama.com/) or a compatible local AI server
- A downloaded local language model

### Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/MAyman222/education-ai-agent.git
   ```

2. Install Ollama and download a compatible language model. For example:

   ```bash
   ollama pull qwen3.5:9b
   ```

3. Start Ollama and ensure the local model server is running.

4. Open Google Chrome and navigate to `chrome://extensions`.

5. Enable **Developer mode**.

6. Click **Load unpacked** and select the cloned project folder containing `manifest.json`.

7. Open a supported practice quiz webpage and launch the Quiz Coach extension.

8. Click **Allow read**, select your local model, and begin practising.

## Testing

The project includes automated tests covering question detection, model communication, browser interaction, permissions, and quiz navigation.

Run the test suite using:

```bash
node test-all.cjs
```

## Current Limitations

- Some websites use unsupported question formats or custom interactive elements.
- AI-generated answers are not guaranteed to be correct.
- Performance depends on the selected language model and available hardware.
- The local AI server must be running for answer generation.

## Project Status

**Version:** 0.11.0  
**Status:** In Development

Quiz Coach is an ongoing personal software engineering project focused on integrating local AI models with browser automation. Future development will focus on improving answer reliability, compatibility with different quiz platforms, and the overall user experience.

---

**Note:** Quiz Coach is designed for educational practice and learning. Users should follow their institution's academic integrity policies.
