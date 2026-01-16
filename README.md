# Hospital Knowledge-Base Chatbot

This project is a chatbot that answers questions from a hospital knowledge base using LangChain, OpenAI embeddings, and Chroma vectorstore.

## Features

- Load multiple documents into a knowledge base.
- Split documents into chunks for embeddings.
- Build a vectorstore and retrieve relevant context.
- Chat interface using Gradio.
- Context-aware responses with OpenAI LLM.

## Setup

- Install dependencies:
pip install -r requirements.txt
- Copy .env.example to .env and add your OpenAI & HuggingFace keys:
cp .env.example .env
- Add text files to knowledge_base/.

## Usage
Build Vectorstore
Run Chat Interface

---


# Questions to ask?

1) How old is Ms. Connor?
2) What are Ms. Connor's vital signs?
3) How old is Ms. Mouse?
4) What is Ms. Mouse concerned about?
5) What are Ms. Mouse's vital signs?
6) How old is Mr. Duck?
7) Why did Mr. Duck go to the doctor?
8) How old is Ms. Barbara? 
9) Why did Ms. Barbara go to the doctor?
10) Is Ms. Barbara allergic to anything?




