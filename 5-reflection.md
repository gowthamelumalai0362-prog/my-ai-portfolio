# 5 – Individual Mini-Project and Reflection

## Project: AI-Powered Cricket Analyst

**AI tools used:** ChatGPT and Claude (prompt preparation and development assistance)

## 1. Problem Statement

Manually searching cricket datasets, comparing players and interpreting statistics can be time-consuming. My mini-project aims to provide a Streamlit interface where users can ask cricket-related questions in natural language and obtain relevant statistics and graphical insights from CSV data.

## 2. Prompts and Workflow

I used structured prompts to define the AI's role, permitted output fields and sorting rules. An example of the refined filter prompt is:

```text
Convert a cricket-stats question into a JSON filter.
Output only one JSON object, without explanatory prose.
Use only supported filter keys, including format, team, player,
role, min_runs, min_wickets, sort_by, ascending and limit.
For best bowler, use role bowler and sort by wickets descending.
For best batter, use role batter and sort by runs descending.
For most economical bowler, sort by economy ascending.
Use a default limit of 5 for best/top queries, otherwise 10.
```

The intended workflow is:

```mermaid
flowchart TD
    A[User enters cricket question] --> B[Streamlit interface]
    B --> C[Groq LLM API]
    C --> D[JSON filter]
    D --> E[Validate filter and apply to CSV data]
    F[CSV dataset] --> E
    E --> G[Statistics table and charts]
```

I also prepared prompts to add an architecture diagram below the results table and a question input area with graphical answers, while preserving the existing code and data.

## 3. Implementation and Scripts

The project uses Python, Streamlit, CSV data, JSON filters and the Groq LLM API. The architecture visualization was planned as a separate `architecture_diagram.py` module alongside `app.py`.

Example integration discussed during development:

```python
from architecture_diagram import render_architecture_diagram

# Call only after df has been loaded or created.
st.dataframe(df)
render_architecture_diagram(df)
```

Typical launch command (from the project directory, after installing dependencies):

```bash
python -m streamlit run app.py
```

These snippets describe the proposed integration and launch workflow; the final repository source was not inspected for this reflection.

## 4. Sample Inputs and Expected Outputs

The following are illustrative filter outputs, not recorded live API responses or verified player rankings.

| Sample input | Expected JSON output |
| --- | --- |
| Top 5 ODI batters | `{"format":"ODI","role":"batter","sort_by":"runs","ascending":false,"limit":5}` |
| Best T20 bowler | `{"format":"T20","role":"bowler","sort_by":"wickets","ascending":false,"limit":5}` |
| Most economical ODI bowler | `{"format":"ODI","role":"bowler","sort_by":"economy","ascending":true,"limit":10}` |

The expected application output is a filtered statistics table and, where implemented, a suitable chart. Actual player names and values depend on the dataset.

## 5. Test Results and Failure Observations

| Test or development check | Observation | Status |
| --- | --- | --- |
| Run Streamlit code directly | `missing ScriptRunContext` warning was reported | Observed warning |
| Display results using `df` | `NameError: name 'df' is not defined` was reported | Observed failure |
| Install dependencies | `requirements.txt` was not found from the initial working directory | Observed failure |
| Run Python dependency installation | Windows reported that Python was not found | Observed failure |
| Generate valid JSON for sample questions | Expected filters documented above | Not executed for this reflection |
| Verify rankings against CSV | Requires actual dataset and execution | Pending |
| Verify graphical answers | Requires running the updated application | Pending |

## 6. Improvement Evidence

| Before | Improvement made or proposed | Evidence / limitation |
| --- | --- | --- |
| General natural-language cricket questions | Structured prompt with allowed JSON keys and explicit sorting rules | Refined prompt is documented above; live accuracy not measured |
| Results presented mainly as tables | Requested architecture visualization and graphical answers | Development prompts and architecture diagram; final integration not verified |
| DataFrame referenced before definition | Ensure data is loaded before displaying results or calling the diagram function | Proposed correction to the observed NameError; retest pending |
| Incorrect execution or setup context | Use the correct project directory, Python environment and Streamlit launch command | Troubleshooting guidance; successful rerun not confirmed |

## 7. What AI Did Well

AI helped me structure prompts, break down the application into modules, understand error messages and plan improvements to the user interface. It also helped prepare documentation and explain how natural-language questions could be converted into structured filters.

## 8. Where AI Failed or Had Limitations

AI-generated integration suggestions still required checking against the existing code. During development, a DataFrame was referenced before it was defined, and environment/setup errors prevented execution in some attempts. AI could suggest corrections, but it could not establish that the application worked without actual testing. It could also produce unsupported statistics if responses were not grounded in the CSV dataset.

## 9. What I Learned

I learned the importance of precise prompts, structured JSON output, validating AI responses, managing dependencies and checking variable scope. I also learned that an attractive interface or architecture diagram does not prove that the underlying application works correctly. AI is useful as a development assistant, but its output needs human review and testing.

## 10. What I Will Do Differently

- Inspect the existing source code before integrating AI-generated changes.
- Define and validate a JSON schema for filter responses.
- Test each module separately before combining it with the main application.
- Compare returned statistics directly with the CSV dataset.
- Handle missing values, invalid queries and API failures gracefully.
- Record actual test inputs, outputs, screenshots and before/after results.
- Keep API keys outside the repository and use environment variables.

## 11. Verification Note

This reflection was prepared using the project development discussions, reported error messages and the supplied project architecture. Sample outputs are expected examples, not measured test results. No successful reruns, performance metrics or final source-code verification are claimed. Before submission, I should review the first-person statements, add actual test evidence and confirm which proposed improvements were implemented.
