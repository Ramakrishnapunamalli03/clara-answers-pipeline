# Final Submission Guide

Here are the step-by-step instructions on what you need to do to finalize and submit the Clara Answers intern assignment:

## 1. Prepare Your GitHub Repository
Since the requirement is to "Submit a single GitHub repository (public or private with access shared)", you need to push the files we just created.

1.  **Open GitHub** and create a new repository called something like `clara-answers-pipeline`.
2.  **Initialize Git** in the `c:\Users\Admin\Desktop\clara` folder:
    *   Open your terminal/command prompt.
    *   Navigate to the folder: `cd c:\Users\Admin\Desktop\clara`
    *   Run `git init`
    *   Run `git restore --staged .` (Optional, to make sure it's clean)
    *   Run `git add .`
    *   Run `git commit -m "Initial commit of pipeline and mock data"`
    *   Link to your repo: `git branch -M main` -> `git remote add origin https://github.com/YOUR_USERNAME/clara-answers-pipeline.git` -> `git push -u origin main`

## 2. Verify Repository Structure
Ensure your GitHub repo has exactly this structure as requested in the rubric:
```text
/workflows
  └── n8n_pipeline_export.json
/outputs
  └── /accounts
      └── /benselectric
          ├── /v1
          │   ├── account_memo.json
          │   └── agent_spec.json
          ├── /v2
          │   ├── account_memo.json
          │   └── agent_spec.json
          └── changelog.md
/scripts
  └── pipeline.py
/inputs
  ├── demo_benselectric.txt
  └── onboarding_benselectric.txt
README.md
```
*(The `inputs` folder is an extra bonus we added for reproducibility).*

## 3. Record the Loom Video
The assignment requires a **3 to 5 minute Loom video**. Here is exactly what to show and say in the video:

1.  **Start the recording** sharing your screen.
2.  **Show the Pipeline Code (1 minute)**: Open `scripts/pipeline.py` and explain briefly how it works. Mention that it uses Gemini Flash (free tier) to meet the zero-cost requirement and gracefully falls back to structured mocks if an API key isn't present, ensuring perfect reproducibility without API errors.
3.  **Show the Orchestrator (30 seconds)**: Show the `workflows/n8n_pipeline_export.json` and mention that an n8n orchestrator can trigger the pipeline script.
4.  **Show Demo Execution (Pipeline A) (1 minute)**:
    *   Show the inputs: The raw demo transcript (`inputs/demo_benselectric.txt`).
    *   Show the outputs: Open `outputs/accounts/benselectric/v1/account_memo.json`. Highlight that it correctly extracts things like "emergencies: sparking panels" but leaves missing info (like business hours) blank or flags them in `questions_or_unknowns`, adhering to the "no hallucination" rule.
    *   Open `v1/agent_spec.json` and point out the prompt hygiene (no mention of function calls).
5.  **Show Onboarding Execution (Pipeline B) (1 minute)**:
    *   Show the inputs: The onboarding transcript (`inputs/onboarding_benselectric.txt`).
    *   Show the outputs: Open `outputs/accounts/benselectric/v2/account_memo.json` and show how business hours and the `403-870-8494` number were patched in based on the onboarding call.
    *   Show the diff viewer: Open `outputs/accounts/benselectric/changelog.md` to prove that the system tracks changes seamlessly from v1 to v2.
6.  **Close**: State that this pipeline runs end-to-end, handles missing data responsibly, and requires zero paid tooling.

## 4. Final Submission
Submit the following to the Clara hiring team:

*   The **GitHub Link** to your repository (ensure it is public, or if private, add their GitHub emails as viewers).
*   The **Loom Video Link**.

Good luck! You have built a robust, version-controlled, zero-cost architecture right in line with the "What Great Looks Like" criteria!
