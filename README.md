# Salam, I’m Nabil Imran 👋

I’m a computer science graduate based in Kuala Lumpur, Malaysia. I build software for problems I run into myself, like having to explain the same thing to a chatbot twice or comparing a dozen job ads with my résumé.

I’m looking for junior roles in **software development, applied AI or automation**. At Enfrasys, I built Power Automate workflows for employee access and configured Copilot Studio components for HR reviews.

[Explore my portfolio](https://kl.nabilimranrazak.workers.dev/) · [Download my résumé](https://kl.nabilimranrazak.workers.dev/Nabil_Imran_Resume.pdf) · [Connect on LinkedIn](https://www.linkedin.com/in/nabil-imran-6aa67a294/)

## What I’ve built

### [BOBA](https://github.com/nabilimranrazak-byte/ai-mentalhealth-bot/tree/feature/boba-2.0) · A chatbot that picks up where we left off

I turned my final-year chatbot into a desktop assistant. With memory enabled, BOBA uses keyword search and MiniLM embeddings to find relevant messages for a local model running through Ollama. The React and TypeScript interface talks to a Python backend through FastAPI.

[Chat with the portfolio edition](https://kl.nabilimranrazak.workers.dev/#chat) or [paste a job description](https://kl.nabilimranrazak.workers.dev/#fit) to see which requirements my work supports and what to ask me about.

### [Pursuit](https://github.com/nabilimranrazak-byte/Pursuit) · A job search dashboard for Malaysia

I wanted to know why a role looked like a good match. Pursuit ranks vacancies and points to the lines in a résumé that support each match. It uses Next.js, TypeScript and FastAPI, with SQLite or PostgreSQL for private data.

[Watch the demo](https://kl.nabilimranrazak.workers.dev/#pursuit) · [Read the matching tests](https://github.com/nabilimranrazak-byte/Pursuit/blob/main/tests/eval.ts)

## How I use OpenAI Codex

I define the behaviour I want, then use Codex to implement changes and run browser tests. For example, BOBA recognised “automated testing” but missed “write automated tests”. With Codex, I updated the matching rule and reran the same job description. BOBA found evidence for **five of seven requirements, up from four**. AWS and Kubernetes still needed confirmation.

[Try the wording check](https://kl.nabilimranrazak.workers.dev/#codex)