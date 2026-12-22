# Samuel Molina Zabala

Systems Engineering student in Santa Cruz de la Sierra, Bolivia. I build backend
systems and tools for AI agents, mostly with Python and TypeScript.

I also run a cash-on-delivery online store in Colombia with Shopify and Dropi.
Many of the problems I like to solve come from there: duplicate orders, wrong
amounts, products without stock.

## Projects

**[agent-dispatcher](https://github.com/ssammuzz/agent-dispatcher)** ·
Python, SQLite, Git<br>
You write tasks in an Obsidian note, and it hands them to Claude Code, Codex,
OpenCode or a local model. A task is done when your tests pass, not when the agent
says so.

I used it to ask if a small team of agents can beat a larger model that works alone.
It did not: the team solved 36% of the runs and the larger model 78%.
[The report](https://github.com/ssammuzz/agent-dispatcher/blob/main/docs/evaluation.md)
has the 1,200 runs, the mistakes and the limits. Claude wrote the code and the text.

**[cod-exception-lab](https://github.com/ssammuzz/cod-exception-lab)** ·
Python, FastAPI, PostgreSQL<br>
Finds the cash-on-delivery orders that a person should review before they ship.

I used it to ask if a language model is worth adding to simple rules. In 168 synthetic
orders, rules that read the messages found 52% of the problems, and 97% with the help of
a model. Even so, that mix went over a limit written before the test, so the advice
is to keep the simplest rules. [The report](https://github.com/ssammuzz/cod-exception-lab/blob/main/docs/evaluation.md)
has the costs, the mistakes and a dashboard. Claude wrote the code, the orders and the
text.

**[dental-practice-management](https://github.com/ssammuzz/dental-practice-management)** ·
Django, SQLite<br>
Patients, appointments, clinical history, treatment plans, invoices and partial
payments.

**Online store API** (private) · NestJS, Prisma, PostgreSQL<br>
Products, orders, payments and shipments, with separate access for customers and
staff.

**[AstroLuz](https://github.com/ssammuzz/AstroLuz)** · Liquid, CSS<br>
One-product store: custom sections on top of Shopify's Trade theme.

I also wrote a 2D game in Python with Pygame and SQLite for a university course,
and I am building a game in Roblox with Luau.

## More about me

- I founded and used to lead my university's cybersecurity club.
- I speak Spanish (native) and English (B2).
- I use AI assistants to write code, and each project says who wrote what.
