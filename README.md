# whatsapp-RAG-bot
This repository contains an automated WhatsApp AI assistant built using n8n, OpenAI GPT-4o-mini, and Pinecone vector database.
The workflow listens to incoming WhatsApp messages, processes them using an AI agent, retrieves contextual data from Pinecone when needed, and sends intelligent replies back to the user in real time.

⭐ Features

📱 WhatsApp automation (receive & send messages)

🤖 AI-powered responses using GPT-4o-mini

🔍 Context-aware answers using Pinecone Vector Store

⚡ Real-time message processing

🧠 LangChain agent with tool calling

🔌 Fully integrated inside n8n workflow

🧩 Workflow Overview
1. WhatsApp Trigger

Captures every incoming WhatsApp message and initiates the workflow.

2. AI Agent (LangChain)

Receives the raw text from WhatsApp.

Uses OpenAI + Pinecone as tools to generate the best possible response.

The user message is passed as:
{{$json.messages[0].text.body}}

3. OpenAI Chat Model (GPT-4o-mini)

Provides the language model that powers natural language understanding and response generation.

4. Embeddings (OpenAI)

Creates vector embeddings from the user’s query so Pinecone can search for relevant data.

5. Pinecone Vector Store

Stores pre-indexed knowledge (e.g., hackathon ideas, FAQs, documents).

Operates in retrieve-as-tool mode, enabling the AI agent to call it when needed.

6. Send WhatsApp Message

Sends {{$json.output}} (the AI agent's final response) back to the user on WhatsApp.

User sends a WhatsApp message
            ↓
WhatsApp Trigger captures the message
            ↓
AI Agent processes the query
            ↓
AI uses:
   → OpenAI GPT-4o-mini for reasoning
   → Pinecone Vector Store for contextual retrieval
            ↓
AI generates the final answer
            ↓
Message is sent back to the user via WhatsApp

📂 Tech Stack

n8n (workflow automation)

OpenAI GPT-4o-mini (LLM for responses)

LangChain Agent (tool-enabled reasoning)

Pinecone (vector database)

OpenAI Embeddings (text → vectors)

WhatsApp Cloud API (message triggers & replies)

📦 Workflow Purpose

This workflow can be used for:

Customer support bots

AI assistants for business

FAQ automation

Information retrieval bots

Smart WhatsApp chatbots using external knowledge

