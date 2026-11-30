# Agentic AI – Task 3: Building AI Chatbots with LangChain and Groq

## 📌 Project Overview

This project focuses on building AI-powered chatbots using **LangChain and Groq LLM**.

The practical demonstrates how to create a chatbot with structured prompts, conversation history, automated testing, and AI agent functionality.

A bakery chatbot named **Sweet Crumbs Home Bakery** is developed to answer customer questions about cake prices, eggless options, ordering requirements, and other bakery-related information.

## 🎯 Objectives

- Integrate Groq LLM with LangChain.
- Understand structured prompt templates.
- Implement conversation history (memory).
- Build a chatbot using system prompts.
- Perform automated chatbot testing using CSV files.
- Understand basic AI agent creation.
- Experiment with temperature settings.
- Build a custom chatbot for a stationery shop.

## 🛠️ Technologies Used

- Python
- LangChain
- Groq API
- GPT-OSS-20B Model
- Google Colab
- CSV

## 📚 Tasks Completed

### 1. LangChain and Groq Setup
- Installed LangChain and LangChain-Groq.
- Configured the Groq API key.
- Initialized the GPT-OSS-20B language model.

### 2. Prompt Engineering
- Created structured system prompts.
- Defined chatbot roles, facts, rules, and response formats.
- Built a bakery customer-support chatbot.

### 3. Conversation Memory
- Implemented conversation history.
- Used `MessagesPlaceholder` to maintain previous messages.
- Created an `ask()` function to handle user questions and responses.

### 4. Automated Testing
- Created a CSV file containing test questions and expected keywords.
- Developed a testing function using Python.
- Checked chatbot responses against expected keywords.
- Displayed PASS and FAIL results.

### 5. AI Agent Creation
- Used LangChain's `create_agent()` function.
- Configured the agent with a language model and system prompt.
- Tested the agent with customer questions.

### 6. Temperature Experiment
- Compared chatbot responses using different temperature values.
- Tested response consistency with temperature 0.3 and 1.0.
- Observed how temperature affects response generation.

### 7. Custom Chatbot Implementation
- Created a stationery-shop chatbot.
- Defined product prices:
  - Notebook – ₹50
  - Pen – ₹10
  - Pencil – ₹5
- Tested product-price calculations using the chatbot.

## 💡 Key Learnings

- How LangChain connects applications with LLMs.
- How to create effective system prompts.
- How conversation history helps maintain context.
- How to test chatbot responses automatically.
- How to create basic AI agents.
- How temperature influences AI responses.
- How to build domain-specific AI chatbots.

## 🚀 Conclusion

This practical provided hands-on experience in developing AI chatbots using LangChain and Groq.

I learned how to structure prompts, maintain conversation history, evaluate chatbot responses, experiment with model settings, and create AI-powered customer-support applications.

It helped strengthen my understanding of the fundamentals required to develop more advanced Agentic AI applications.
