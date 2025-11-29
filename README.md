# Black Friday Deals Hunter Agent

## Problem Statement

Finding the best deals for a specific item on black Friday can be stressful and time consuming.

## Why agents?

With agents, I can guarantee I'm getting the very best deals by aggregating all deals for my desired item, sort them by price and send the list to my e-mail for easy access.

## The Agent Architecture

The architecture is a classic multi-agent system, where specialist agents work together in executing a complex task in other to produce a more accurate result. With this approach, different AI models can be levaraged to handle tasks that are better suited for them. A sequential workflow design was used to guarantee the other of execution of the sub-agents.

```mermaid

flowchart LR
    input([User Input])
    sub-agent1(DealsAgent)
    sub-agent2(AnalystAgent)
    sub-agent3(NotificationManager)
    output([Output])
    %% style input fill:#fff, color:#000
    %% style output fill:#fff, color:#000
    style sub-agent1 fill:#bbf
    style sub-agent2 fill:#f9f
    style sub-agent3 fill:#ff9
    input-->sub-agent1-->|deals_findings|sub-agent2-->|analyst_result|sub-agent3-->|final_response|output
```

### Main Agent

The main agent `DealsCoordinator` is a SequentialAgent that orchestrates the workflow by calling it's sub-agents as tools and executing them in the specified order in the list.

### Sub-agents

**Deals Agent** - The `DealsAgent` is the entry point of the multi-agent system, powered by `gemini-2.5-pro` model. It is equipped with the built-in `google_search` tool to find raw deal data based user input.

**Analyst Agent** - The `AnalystAgent` receives the deal findings and filters prices, sorts and presents data in JSON format. It is powered by `gemini-2.5-pro` model and uses `load_memory` built-in tool to decide when to search memory.

**Notifier Agent** - The `NotificationManager` is responsible for formatting the final response into HTML table. The agent is powered by `gemini-2.5-flash` model and equipped with `send_email` custom tool to send the table in an email.

### Tools

#### Built-in Tools

- `google_search` - Searches the web with the provided user input and returns search results to the `DealsAgent`.
- `load_memory` - Used by the `AnalystAgent` and `NotificationManager` to decide when to search memory.

#### Custom Tools

- `send_email` - Sends final response in as HTML table to recipient's email.

## Future Enhancements

- Optimze the prompt with fine-grained operators before calling `google_search` tool using `before_model_callback`.
- Filter and validate the URL's from the search result to ensure they are valid and reachable using `after_model_callback`.
- Add observability and evaluation features to the multi-agent system.
- Leverage other publicly accessible agents using A2A protocol.
- Refactor the multi-agent system to production-grade and deploy for public access.
