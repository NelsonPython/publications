<img src="images/agent_code_docs.jpg" width=1000 height=250>

## AI Prompt Engineering for Code-to-Docs

Explaining how code works has been a challenge for years.  Using AI to write user guides is the latest trend.  Powerful AI tools such as Gemini can easily explain algorithms, but you must expose your code.  Leaking safety critical programs or proprietary code may not be prudent.  

Models that run locally have been designed to generate code.  Developers may chat about functionality and it appears that the Ollama model `qwen2.5-coder:1.5b` can also write software user guides.  One may argue that software user guides are obsolete now that AI is coding and developers are discussing modules with real-time feedback.  While this is true, in a regulated environment where code can impact human safety, a software user guide may still be needed for audit and certification.  Even in non-regulated environments, software user guides may still be valuable for conveying best practices.  

This prompt is part of a code-to-docs pipeline for the **[Agentic Job Search](overview_job_search_agentic.md)** application.  The pipeline is very simple.  When a developer completes a Python script, AI reads the script and writes a user guide.  Both the new script and the user guide are stored in a local GitHub repo and pushed at the same time so pull request reviewers can check them.

Here is the prompt given to `qwen2.5-coder:1.5b`  

```
    prompt = (
        f"# Instructions\n"
        f"Read the Python script provided below and write comprehensive, step-by-step documentation in Markdown format.\n"
        f"- The very first line of your output must be the name of the script: {script_name}\n"
        f"- Include an overview, key functions, and code snippets describing how the script works, plus a one line instruction for running this script.\n\n"
        f"# Python Script: {script_name}\n"
        f"```python\n"
        f"{script_content}\n"
        f"```"
    )
```

Here are examples of the software user guides that were generated:

[formulate_cover_summary.py](formulate_cover_summary.md) - moving towards AI drafting a cover letter and summary

[formulate_job_desc.py](formulate_job_desc.md) - moving towards AI filtering and summarizing a job description

## Code-to-Docs Pipeline for GitHub

This prompt was wrapped in a Python script called `docs_gen.py` so that it runs when a new script is added to the local copy of the GitHub repo.  It ingests the code and outputs a step-by-step developer guide.  When the pull request is issued, it includes both code and user guide for review.

## Model Context Protocol (MCP)

MCP standardizes how AI models and local or remote data sources and tools talk to each other.  Here are more examples of generated developer guides:  

[mcp_job_desc_client.py](mcp_job_desc_client.md) - using MCP to send a job description to mcp_job_desc_server.py for processing

[mcp_job_desc_server.py](mcp_job_desc_server.md) - filters and summarizes a job description


---

***Disclaimer:** This is demonstration code developed by Gemini for the purpose of discussing a code-to-docs pipeline leveraging Agentic AI.*

