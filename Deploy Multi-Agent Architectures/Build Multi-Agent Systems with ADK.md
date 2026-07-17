# Build Multi-Agent Systems with ADK 
A running log of the labs I worked a multi-agent system built with Google's Agent Development Kit (ADK). This README documents each task, the bugs I hit along the way, and how I solved them mainly for my own future reference, but hopefully useful to anyone else working through similar labs.
 https://www.skills.google/course_templates/1445/labs/629096
> **Note:** All project IDs below are redacted as `YOUR_PROJECT_ID`. Never commit real GCP project IDs, keys, or credentials to a public repo.

**Goal:** Build a hierarchy of agents a steering agent, a researcher, a screenwriter, a critic, and a file writer  that collaborate in a loop to draft a movie plot outline about a historical figure, then save it to a file.
 
### Struggle 1  `sub_agents` placed in the wrong parameter
```
pydantic_core._pydantic_core.ValidationError: 1 validation error for GenerateContentConfig
sub_agents  Extra inputs are not permitted
```
 
**Why it happens:** `sub_agents` belongs to the `Agent` class itself  it defines the agent hierarchy. It does **not** belong inside `generate_content_config`, which only accepts model-generation settings like `temperature`.
 
**Fix:** Move `sub_agents=[...]` out to be a direct argument of `Agent(...)`, not nested inside `GenerateContentConfig(...)`.
 
### Struggle 2  `NameError: name 'critic' is not defined`
**Why it happens:** The `writers_room` LoopAgent referenced a `critic` sub-agent before it had actually been defined anywhere in the file.
 
**Fix:** Added the missing `critic` agent (with the `exit_loop` and `append_to_state` tools) above `writers_room`, so it evaluates the plot outline each loop pass and either requests another round of revisions or ends the loop when the outline is ready.
 
### Struggle 3  Wikipedia tool crashes with `JSONDecodeError`
```
requests.exceptions.JSONDecodeError: Expecting value: line 1 column 1 (char 0)
```
 
**Why it happens:** The `researcher` agent used LangChain's `WikipediaQueryRun` tool, which relies on the `wikipedia` PyPI package. That package is unmaintained (last updated around 2015) and its **full-page-fetch** request (a different, heavier API call than a basic search) intermittently returns an empty, non-JSON response  often because Wikimedia rate-limits or blocks that kind of automated request from cloud/datacenter IPs, which Cloud Shell runs on. A plain search request worked fine in testing; it was specifically the full-article-fetch step that failed.
 
**Fix:** Replaced the buggy library entirely with a small custom tool function using `requests` directly against Wikipedia's public REST API (search endpoint + summary endpoint), with an explicit `User-Agent` header identifying the request. This sidesteps the broken dependency instead of trying to patch around it.
 
```python
def wikipedia_search(query: str) -> str:
    """Search Wikipedia and return a plain-text summary for the given query."""
    # 1. search for the best-matching article title
    # 2. fetch a summary of that article via Wikipedia's REST API
    # 3. return the extract, or a clear message if nothing was found
```
 
### Struggle 4  No visible response after a tool step
**Why it happens:** An agent can call a tool successfully in the background (like `append_to_state`) without necessarily surfacing a user-facing text response, depending on how its instructions are worded.
 
**Fix:** Made sure agent instructions explicitly asked the model to explain its reasoning and summarize its output in the conversation, not just silently call tools.

## Key Notes 
- Qwiklabs "Gaia id not found" errors are usually cosmetic noise, not blockers  check for an actual result before assuming failure.
- Old, unmaintained third-party packages (like `wikipedia` on PyPI) are a common source of mysterious, hard-to-debug errors. When a call fails at a deep library layer instead of your own code, it's worth checking whether a lighter-weight direct API call solves it faster than debugging the library.
- In ADK specifically: `sub_agents` is an `Agent`-level parameter, not a `GenerateContentConfig` one  an easy mix-up
