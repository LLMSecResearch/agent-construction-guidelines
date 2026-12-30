# Agent Construction Guidelines

This guide covers 14 best practices for designing, building, and reviewing agents powered by large language models (LLMs). The [study materials](#study-materials) include downstream repository data and references for ten open-source agent frameworks.

## Using the guide

Use the [practice map](docs/practice-map.md) to find guidance on memory, tools, recovery, credentials, monitoring, and other design decisions. The [full guide (SKILL.md)](skills/agent-construction-guidelines/SKILL.md) explains how to apply each practice and which code smells to investigate. For an existing project, start with the [review checklist](docs/review-checklist.md).

For example, [BP3](skills/agent-construction-guidelines/SKILL.md#bp3-bound-execution-and-make-recovery-explicit) covers execution limits and recovery. If a tool call times out, how many times can the agent retry it? Can a long-running workflow resume from a checkpoint? Check the runtime configuration and execution traces as well as the agent code. The runtime may enforce a retry limit that you cannot see at the call site.

## How we selected the practices

We compared framework documentation and tutorials with API references, source code, and public guidance on agent engineering and security. We grouped recommendations by the design decisions they address. We kept practices that apply across products and that developers can assess using evidence such as code, configuration, or traces. The [methodology](docs/source-method.md) explains the selection criteria. The [reference list](docs/references.md) groups the sources by topic.

## Study materials

These files accompany *From Design Choices to Engineering Risks: A Large-Scale Empirical Study of Best Practices and Code Smells in Developer-Facing Open-Source Agent Frameworks*.

| File | Contents |
| --- | --- |
| [Downstream repositories](data/downstream_repository_names.csv) | Each row pairs a `framework` with a GitHub `repository` in `owner/repository` format. |
| [Repository counts](data/repository_counts.csv) | The number of downstream repositories for each framework. |
| [Framework reference links](scoring/rq2_support_score_matrix_conservative_v1.csv) | 46 links to documentation and source code used to assess framework support. The two columns are `Framework` and `Reference URL`. |
| [Study references](sources/references.md) | Notes on the scope of each framework's documentation and API references, plus links to engineering and security guidance. |

### Downstream repositories by framework

The dataset contains **73,014 framework-repository pairs**. For example, a repository that uses both LangChain and LangGraph appears once under each framework. The counts below match the **Repos Found** column in Table 3 of the paper.

| Framework | `framework` value in the data files | Repositories |
| --- | --- | ---: |
| LangChain | `langchain` | 29,387 |
| LangGraph | `langgraph` | 16,517 |
| CrewAI | `crewai` | 8,687 |
| LlamaIndex | `llamaindex` | 8,301 |
| AutoGen | `autogen` | 4,208 |
| Haystack | `haystack` | 3,687 |
| Semantic Kernel | `semantic_kernel` | 1,428 |
| CAMEL | `camel` | 353 |
| AutoGPT | `autogpt` | 228 |
| MetaGPT | `metagpt` | 218 |
| **Total pairs** | | **73,014** |
