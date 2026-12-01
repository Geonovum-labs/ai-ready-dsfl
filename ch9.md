# Test results

This chapter reports the test runs of block 1 and proposes how to describe and compare the results in the next blocks.

The test framework measures whether a change in data, metadata or services improves the answers of AI assistants. Block 1 delivered the framework and a first set of runs. It did not yet deliver a systematic comparison across personas and environments. This chapter therefore has two parts: the status of the runs so far, and a proposal for the analysis.

The DSFL test set has 19 questions, all in draft: five on the BAG, three on groundwater, seven on the subsurface models, three on paving in the BGT, and one that combines BGT, CBS areas and GeoTOP. Each question has an expected answer and a scoring rule. Every question was also run without tools, as the baseline. The reports up to 20 November are online.

| Service | Run in the test framework | Questions | Latest report |
|---|---|---|---|
| BAG MCP server | Yes, 13 November | dsfl-01 to dsfl-05, the five BAG questions | 13 Nov, 15:03 |
| Groundwater monitoring MCP server | Yes, 13 November | dsfl-06 to dsfl-08, groundwater | 13 Nov, 11:36 |
| BGT and CBS wijken en buurten MCP servers, with the subsurface models MCP server | Yes, 19 and 20 November | dsfl-16, water accumulation per buurt | 20 Nov, 15:56 |
| Metadata skill with the MIM skills | Yes, 20 November | dsfl-17 to dsfl-19, paving in the BGT | 20 Nov, 17:33 |
| DSO MCP server | No; open pull requests by the group lead for the variant and a permit question | | |
| dsfl-ai skills | No; open pull request by the group lead | | |
| GeoParquet in the STAC catalogue | No; open pull request by the group lead | | |
| Virtual groundwater heads MCP server | No; open pull request by the server developer | | |
| NL-SBB skill | No; open pull request by the skill contributor | | |
| Semantic context MCP server of ModelDesk, on the catalogue | No; set up in the test framework by the test-framework developer on 20 November, no test question yet | | |
| CBS postcode areas MCP server on bag.ldproxy.net | No; not set up in the test framework | | |
| Code-mode gateway | No; run by hand on 19 November | | |

Four service variants have been run; eight have not. The three integrated questions of sprint 3, written out per persona (Figure 5), are not yet in the test set as separate questions. The scores per run are in the online reports and are not repeated here.

## Comparison design

The results are compared along four dimensions. Each run is one combination of these, scored against the ground truth.

| Dimension | Levels | What it tests |
|---|---|---|
| Question | Q1, Q2, Q3: the three integrated questions | Which combinations of datasets are hard to answer |
| Persona | Anna, Mark, Dr. Sam: the same question in three wordings | Whether the wording and expertise of the user change the outcome |
| AI environment | Model alone · chat assistant with connectors · agent with server-side code · coding agent | How much access and control an agent needs |
| Service variant | Baseline (no tools) · MCP · MCP with skills · MCP with skills and semantic context | Which layer of the architecture adds most |

The full design has 3 × 3 = 9 question variants per environment and service variant. The four environments map onto the test framework as follows: the model alone is the baseline; the Inspect AI agent with MCP tools stands for the chat assistant with connectors; the code-mode gateway stands for the agent with server-side code; Claude Code is the coding agent. The chat assistant with web search, Anna's typical environment, is not in the test framework and is run by hand, as in the first service blueprint.

Two cuts through this design are the most useful:

- **The persona diagonal.** Each persona in its typical environment: Anna with a chat assistant, Mark with connectors, Dr. Sam with a coding agent. This answers the practical question: does each user group get a correct answer in the way it actually works?
- **The full matrix.** All personas in all environments. This separates the effect of the wording from the effect of the environment. If Anna's question fails in a chat assistant but succeeds in a coding agent, the problem is access, not the question.

## Scoring against the ground truth

Each question has an expected answer and a scoring rule. For a quantitative analysis, every answer is scored on the same set of measures.

| Measure | Scale | Source |
|---|---|---|
| Correctness | 0, 0.5 or 1 per required element, averaged | Scoring rule against the ground truth |
| Completeness | Share of required elements present | Scoring rule against the ground truth |
| Authoritative source | Yes or no: the answer is based on BAG, BGT, BRO or DSO | Tool calls and cited sources |
| Traceability | Yes or no: source, version and reference date are given | Answer text |
| Cost | Tokens and cost per answer | Test framework report |
| Time | Seconds per answer | Test framework report |
| Tool calls | Number of calls, and failed calls | Test framework log |

LLM output varies between runs. Each combination is therefore run at least five times. The report gives the mean score and the spread, and the share of runs with a fully correct answer. A single run is not a result.

## Reporting format

The results are reported in three tables.

**Table A. Effect of the service variant.** Mean correctness per question and service variant, in one fixed environment. The difference with the baseline is the added value of the services.

| Question | Baseline | MCP | MCP + skills | MCP + skills + semantic context |
|---|---|---|---|---|
| Q1 | | | | |
| Q2 | | | | |
| Q3 | | | | |

**Table B. Persona by environment.** Mean correctness per persona and environment, over the three questions, for the best service variant. The diagonal shows the typical use per persona.

| Persona | Model alone | Chat assistant with connectors | Agent with server-side code | Coding agent |
|---|---|---|---|---|
| Anna | | | | |
| Mark | | | | |
| Dr. Sam | | | | |

**Table C. Errors per layer.** Every answer that is not fully correct is classified by the layer of the architecture where it went wrong. This turns scores into actions.

| Error type | Layer | Count |
|---|---|---|
| Source not found, or a third-party source used | Findable by LLMs | |
| Wrong tool or wrong parameters | Skills, Tools (MCP) | |
| Tool or API error, timeout, missing data | APIs, Data products | |
| Datasets joined on the wrong key or geometry | Semantic models & standards | |
| Concept or value misread | Semantic services | |
| Correct data, wrong conclusion | Agent and model | |
| No source, version or date given | Traceability | |

## Drawing conclusions

Conclusions follow from comparisons, not from single scores. The proposed steps are:

1. **Added value per layer.** Compare each service variant with the baseline (Table A). A layer is worth its cost if it raises correctness consistently over the three questions and the repeated runs.
2. **Fit per persona.** Read the diagonal of Table B. If a persona does not get a correct answer in its typical environment, the services do not yet reach that user group.
3. **Cause of failure.** Use Table C to locate errors in the architecture. The layer with the most errors is the first candidate for improvement in the next sprint.
4. **Cost and time.** Compare correct answers per euro and per minute between environments. A coding agent may score higher but at a cost that does not suit a citizen.
5. **Threshold.** Agree on a criterion for "AI-ready" before the next runs, for example: at least 90% fully correct answers, always from an authoritative source, over five runs. Without a fixed criterion, every result can be read as progress.

Each conclusion is recorded under the layer it concerns, in the "Block findings" section of that chapter, so the architecture remains the single frame for results and recommendations.



