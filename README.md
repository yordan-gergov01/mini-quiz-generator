# 🎓 Mini Quiz Generator

An AI-powered quiz generator built with **LangChain** and **OpenAI** that automatically creates beginner-level quiz questions and detailed answers on any topic using chain composition.


## Overview

Creating educational content manually takes significant time and effort. This project automates the process using **LangChain's chain composition** pattern — breaking the task into two focused, sequential operations:

1. **Question Generation** — receives a topic and generates a beginner-level quiz question
2. **Answer Generation** — receives that question and generates a detailed answer with explanation

The two chains are connected so that data flows automatically from one to the next, producing complete quiz content in seconds.


## How It Works

The project uses the modern **LCEL (LangChain Expression Language)** pipe syntax to compose chains:

Topic → [Question Chain] → Question → [Answer Chain] → Detailed Answer


Each chain is built from three components:
- A `PromptTemplate` with specific instructions and placeholder variables
- A `ChatOpenAI` language model instance
- A `StrOutputParser` to extract clean text output
```python
question_chain = question_template | llm | parser
answer_chain   = answer_template   | llm | parser
```

The output of `question_chain` feeds directly into `answer_chain`, creating a fully automated quiz generation pipeline.
