# Day 1 – How LLMs Work and Your First API Call

**Roll Number:** 24P31A05B6  
**Business:** ClickBoost Online Sales & Marketing

## Objective
Understand Large Language Models (LLMs) and make the first API call using Python and Groq.

## Topics Covered
- APIs and ready-made AI models.
- How an LLM predicts the next token.
- Tokens, token limits and context windows.
- Temperature: low values give more focused answers; higher values allow more variation.
- Why an LLM does not automatically remember earlier requests.
- Hallucinations and the need for reliable business facts.
- Making an API call from Python.

## Business Application
Build the first version of a ClickBoost assistant that can respond to customer questions about online sales and marketing services.

## Practical Work
1. Configure the Groq API key.
2. Connect to the model from Python.
3. Write a system prompt describing the business and assistant role.
4. Ask sample customer questions.
5. Generate three marketing taglines at temperature `0.2` and three at `1.2`; compare the results.
6. Observe token usage and discuss hallucination and memory.

## Project File
- `day1_first_api.py` – first API call, system prompt and temperature experiment.

## Run
From the main project folder:

```bash
python Day-1/day1_first_api.py
```

Set `GROQ_API_KEY` before running.

## Learning Outcome
I learned the basics of LLMs, tokens, temperature, context limits and hallucinations, and how to connect Python to an AI model through an API.

**Note:** Service details and prices are demo data. Verify them before real customer use.

