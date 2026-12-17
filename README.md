# SaaS Project Template

A starting point for a new SaaS product built with Claude Code, one approved step at a time. It holds documents and commands only. It has no application code and makes no technology choice.

How to use it is in [START-HERE.md](START-HERE.md). The working process for features is in [docs/04-guides/workflow.md](docs/04-guides/workflow.md).

## The full workflow

```mermaid
flowchart TD
    A["Copy the template into a new project"] --> B["Write your idea in idea.md"]

    subgraph OV ["Product overview: one part per session"]
        direction TB
        C["/write-overview"] --> D{"Anything still missing or unclear?"}
        D -- "yes: next round of questions" --> C
        D -- "no: part done" --> E{"More parts?"}
        E -- "yes: new session" --> C
        E -- "no" --> F["overview.md"]
    end

    B --> C
    F --> G

    subgraph SP ["Project setup: /start-project, one stage per approval"]
        direction TB
        G["S1 Product overview"] --> H["S2 Project guide and terms"]
        H --> I["S3 Technology"]
        I --> J["S4 Data, access and rules"]
        J --> K["S5 Guides"]
        K --> L["S6 Reference data and design"]
        L --> M["S7a Roadmap"]
        M --> N["S7b Final check"]
    end

    N --> O

    subgraph FB ["Build: repeat for every feature in the roadmap"]
        direction TB
        O["/new-feature spec and wireframes"] --> P{"Approved?"}
        P -- "no: revise" --> O
        P -- "yes" --> Q["/new-plan small tasks"]
        Q --> R{"Approved?"}
        R -- "no: revise" --> Q
        R -- "yes" --> S["/next-task build and test one task"]
        S --> T{"Approved?"}
        T -- "no: fix" --> S
        T -- "yes" --> U{"More tasks?"}
        U -- "yes: new session" --> S
        U -- "no" --> V{"More features?"}
        V -- "yes" --> O
    end

    V -- "no" --> W["Launch"]
```

In every command, Claude asks its questions first and writes only after the answers are clear. Nothing is committed until you approve it.

## What is in the template

| Folder or file | Contents |
|---|---|
| `.claude/commands/` | The five commands |
| `docs/` | Document templates, in numbered folders from product to design |
| `CLAUDE_template.md` | The project guide for Claude, copied to CLAUDE.md during setup |
| `START-HERE.md` | Step-by-step start instructions |
