# AI-Driven Task Management System

A research assistant that breaks a business question into smaller tasks, routes each task to one of three agents, and combines their findings into a report. Users can follow the individual task summaries to see how the system reached its answer.

**[Read the final project report (PDF)](./AI%20project.pdf)** · Colorado School of Mines · CSCI 370 · Summer 2023

This repository contains the project report and this overview. It does not include the application source code or test suite.

## From a 10-K filing to a risk report

> Using Tesla’s Form 10-K and information from the web, what are the main risks of investing in the company?

The filing describes the risks Tesla disclosed. Web research adds context about the industry. The following tasks illustrate how the agents bring those sources together.

| Agent | Example task | How it works |
| --- | --- | --- |
| Document search | Identify supply chain risks disclosed in the 10-K. | Uses LangChain to retrieve relevant passages from PDFs indexed in Pinecone. |
| Web search | Look for industry developments that could affect Tesla’s suppliers. | Searches the web through the Google Search API and summarizes relevant results. |
| General GPT | Explain how those developments relate to the risks in the filing. | Uses the results of earlier tasks as context for the comparison. |

The sample answer in the project report highlights supply chains, leadership, competition, and regulation. The team also explored competitor research and business planning from product specifications.

## How the system works

We built the Python workflow around BabyCatAGI, a variant of BabyAGI. GPT-4 drafts a plan with a target of **8–12 tasks** and identifies which tasks depend on earlier results. The driver processes them in sequence, passing each agent the context it needs.

```mermaid
flowchart TD
    Q["Business question"] --> P["GPT-4 task plan"]
    P --> R{"Select agent for next task"}
    R --> D["Document search"]
    R --> W["Web search"]
    R --> G["General GPT"]
    D --> S["Review and store task summary"]
    W --> S
    G --> S
    S -->|More tasks| R
    S -->|All tasks complete| F["Final report"]
```

One challenge was keeping later tasks focused on the original question. We used a low planning temperature (0.1 or below) and asked GPT to review intermediate responses against the original objective. This review could catch drift, but it could also repeat a factual error.

## What we tested

The 2023 tests covered planning, execution, and API access. They did not measure the factual accuracy of the final reports.

- **Planning.** Most runs produced 8–12 tasks. Some produced no tasks or exceeded the upper limit.
- **Routing and reporting.** Across repeated runs, the planner selected supported agents and the system displayed task summaries in sequence before producing a final answer.
- **API integration.** Ten OpenAI API test runs completed without exceptions. Separate checks confirmed that the system could retrieve indexed documents from Pinecone and obtain web search results.

For the original architecture diagram, see **Figure 6 on page 13** of the [report](./AI%20project.pdf). Tests and results appear on pages 14–19. Page numbers refer to the printed footers.

## Team

**The Prompt Pioneers** · Jason Lee, Aaron Matthew Jones II, Yonghao Li, and Andrew Vargish

Developed for Analytical Data Systems with client James Taylor and faculty advisor Dr. Zibo Wang.
