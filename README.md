# OWC Healthcare RAG Automation

### Exploring how AI can make healthcare information easier to find and access.

I have spent time working in healthcare administration, and one thing I've come to appreciate is how important access to the right information is.

Whether it's answering questions about appointments, explaining services or helping clients find the information they need, getting accurate information quickly makes a difference to the overall experience.

That got me interested in exploring how AI and automation could help solve some of these everyday challenges.

This project is one of my practical explorations.

## What I wanted to build

I wanted to create a system that could understand a question, search a healthcare knowledge base for relevant information, and return the most related records rather than relying only on exact keyword matches.

To explore this, I built a semantic search workflow using n8n, OpenAI embeddings and Supabase.

## How it works

The workflow follows a simple process:

1. I enter a sample healthcare question into n8n.
2. The question is sent to OpenAI to generate a text embedding.
3. The embedding is passed to Supabase.
4. Supabase searches the stored healthcare information using vector similarity.
5. The most relevant records are returned with similarity scores.

### Workflow execution

![Healthcare RAG workflow execution](healthcare-rag-workflow.png)

The idea is to find information based on meaning, not just matching words.

## Tools I used

- **n8n:** To connect the different steps and manage the workflow.
- **OpenAI:** To generate text embeddings using `text-embedding-3-small`.
- **Supabase:** To store and retrieve the knowledge-base information.
- **PostgreSQL:** For the database.
- **pgvector:** To support vector similarity search.
- **SQL:** To create the function responsible for retrieving relevant records.

## The knowledge base

I created a healthcare knowledge base in Supabase with fields for the category, title, content, keywords and embedding.

The content is converted into vector embeddings so that incoming questions can be compared against the information already stored.

## Testing what I built

I manually ran the workflow and confirmed that the different steps worked.

The OpenAI API generated the question embedding, Supabase received it, and the semantic search function successfully returned five matching records.

That was an important milestone for me because it allowed me to see the retrieval process working from beginning to end.

## What this project currently does  and doesn't do

I want to be clear about the current stage of this project.

It demonstrates the semantic search and knowledge retrieval part of a Retrieval-Augmented Generation (RAG) system.

It does not yet generate conversational answers using an LLM, and it is not a live patient facing application.

There is still more to build, but this gives me a working foundation to develop further.

## What I would like to improve next

Some of the things I would like to explore as I continue developing this project include:

- Connecting the retrieved information to an LLM for answer generation.
- Introducing a WhatsApp interface for easier access to information.
- Improving how retrieved information is evaluated for relevance.
- Adding appropriate safeguards and source references to generated responses.

## Why this project matters to me

My interest in healthcare technology comes from seeing the operational side of healthcare firsthand.

I believe there are opportunities to use AI and automation to improve how healthcare organizations manage information, communicate with clients and deliver services.

I'm particularly interested in the intersection of healthcare, data and AI, and projects like this allow me to turn that interest into practical experience.

---

**Built by Nenkimwa Gokop**

Healthcare Administration | Healthcare AI Automation | Digital Health

[GitHub](https://github.com/NenKimwa) · [LinkedIn](https://www.linkedin.com/in/nenkimwagokop) · [Healthcare AI Assistant Demo](https://youtu.be/Fucdjed0I38)
