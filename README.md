# Gen-AI-and-LLM-Doubt-Solver

## Project Workflow Explained

This project is a Jupyter Notebook that acts as your personal AI-powered tutor for technical questions. Here’s how the code works, step by step:

### 1. Importing Libraries
The notebook starts by importing all the necessary Python libraries. These include tools for working with APIs, displaying answers in a nice format, and interacting with the AI models (OpenAI and Llama).

### 2. Setting Up API Keys and Models
The code loads your OpenAI API key from a hidden file and checks if it looks valid. It also sets the names of the models you’ll use: GPT-4 (from OpenAI) and Llama 3.2 (open-source, running locally).

### 3. Asking Your Question
You are prompted to type your question (for example, about a piece of code or a technical concept). This makes the tool interactive—you can ask anything you want each time you run the cell.

### 4. Building the Prompts
The code creates a list of messages that will be sent to the AI models. These messages include:
- A "system" message that tells the AI to act as a helpful technical tutor.
- A "user" message with your actual question.

### 5. Sending the Question to GPT-4
The notebook sends your question to OpenAI’s GPT-4 model using the OpenAI API. The answer is streamed back and displayed in real time, formatted as markdown for easy reading.

### 6. Sending the Question to Llama 3.2
The same question and prompt are sent to the Llama 3.2 model running locally (using the `ollama` package). The answer is also displayed in markdown format.

### 7. Comparing Answers
You can see both answers side by side in the notebook. This lets you compare how a large commercial model (GPT-4) and a smaller open-source model (Llama 3.2) respond to the same question.

### 8. Repeat as Needed
You can run the notebook cells again with new questions as often as you like. Each time, you’ll get fresh answers from both models.

---

**In summary:**
1. You type a question.
2. The notebook sends it to both AI models.
3. You see and compare their answers instantly.
