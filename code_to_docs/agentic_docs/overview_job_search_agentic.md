<img src="images/agent_code_docs.jpg" width=1000 height=250>

# Agentic Job Search Experiments

**Goal:**  Build an Agentic AI pipeline that matches skills to job openings and generates tailored cover letters and resumes. 

## 1. Job Description Ingestion & Filtering

The pipeline begins by ingesting a target job description—sourced via a job board API or a quick copy-paste. A local Python script then launches an AI prompt to evaluate and filter the position, summarizes lengthy postings, drafts a custom resume headline, and generates a tailored cover letter.

## 2. AI Prompt Templates

#### Approach 1: Dedicated Resume Sections  

Rather than treating a resume as a single monolithic block of text, the system uses dedicated prompt templates for each individual section (such as **Core Competencies**, **Education**, and **Professional Experience**). A Python script automates prompt generation by seamlessly merging these AI Prompt templates with specific job requirements and the corresponding resume data.

#### Approach 2: The Gemini Prompt

Because cloud models like Gemini outperforms local Ollama models, the pipeline compiles a specialized prompt for Gemini’s input box. The resulting output is pasted into the `Gemini Prompt Parser` and parsed cleanly into structured sections ready for Step 3. Gathering, Sorting, & Formatting.

#### Approach 3:  RAG (Retrieval-Augmented Generation) with a vector database

See [Part 2: Validating AI Prompts](https://github.com/NelsonPython/ai_prompts/blob/main/articles/part_2_validating_ai_prompt.md) for details.

## 3. Gathering, Sorting, & Formatting

#### Approach 1:

Outputs from each prompt are matched against sections of the master resume to ensure validated content. The new resume data is stored in **JSON**.  The dates of relevant Professional Experience are automatically sorted and any missing dates are flagged. The new resume is compiled into text, markdown, or Word formats.

#### Approach 3:

The output from the RAG pipeline contained well-formatted json so the gathering script retrofitted it to the existing pipeline.  If Approach 3 proves reliable, the gathering script and downstream processing will be updated.

## 4. Review & Custom Management Tools

While human review remains essential, manually editing Word documents is time-consuming and error-prone. To streamline this, a specialized tool allows for adding or removing resume sections interactively and saving changes directly back into the JSON structure.

## 5. Submission

The final, polished cover letter and resume are submitted manually to ensure complete oversight before applications go out.  

## 6. Success Rate

After submitting 6 applications, I was called from an interview.

## 7. Current Horizon: Conquering Hallucinations

The first step towards full autonomy are AI prompts that consistently deliver clear, validated results. Results achieved using Approach 1 have been disappointing.  Models often hallucinate matching skills rather than accurately finding skills in the resume.  See [Part 1: Validating AI Prompts](https://github.com/NelsonPython/ai_prompts/blob/main/articles/part_1_validating_ai_prompt.md) for details.

Approach 3 aims to improve accuracy by transitioning to more structured prompts. See [Part 2: Validating AI Prompts](https://github.com/NelsonPython/ai_prompts/blob/main/articles/part_2_validating_ai_prompt.md) for details.  *To be continued...*


