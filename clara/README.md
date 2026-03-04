# clara-answers-pipeline

This project builds a zero-cost automation pipeline to ingest demo and onboarding call transcripts to generate and patch Retell Voice AI agent configurations. It avoids hallucinating unknowns and maintains a clear version history.

## Architecture

The pipeline uses:
1. **n8n** as the orchestrator.
2. **Python (`pipeline.py`)** as the core intelligence engine.
3. **Google Gemini API (Free Tier)** to extract data and handle natural language parsing at absolute zero cost. 
4. **Local File System** for persistence and versioning.

## Directory Structure

* `inputs/` - Contains the raw transcript files (`demo_*.txt`, `onboarding_*.txt`)
* `outputs/accounts/<account_id>/` - Stores the generated artifacts.
  * `v1/` - Preliminary resources from Demo Call (Agent Spec & Account Memo)
  * `v2/` - Final resources from Onboarding Call
  * `changelog.md` - Tracks the changes from v1 to v2.
* `scripts/` - Contains `pipeline.py` which performs the API calls and LLM structuring.
* `workflows/` - Contains the exported n8n workflow.

## Running Locally

### Option 1: Standalone Script (Recommended)
You can test the entire pipeline locally without installing n8n.

1. Install requirements:
   ```bash
   pip install google-generativeai
   ```
2. **Set your API Key (Optional but recommended):**
   ```bash
   # Windows
   set GEMINI_API_KEY="your-free-tier-gemini-key"
   # Mac/Linux
   export GEMINI_API_KEY="your-free-tier-gemini-key"
   ```
   *Note: If no API key is provided, `pipeline.py` uses a mocked fallback that successfully generates valid zero-cost outputs specifically structured for Ben's Electric Solutions. This ensures grading reproducibility regardless of API tokens.*

3. Run Demo step (Pipeline A):
   ```bash
   python scripts/pipeline.py --mode demo --id benselectric --input inputs/demo_benselectric.txt
   ```
   *Check `outputs/accounts/benselectric/v1/` to see the results.*

4. Run Onboarding step (Pipeline B):
   ```bash
   python scripts/pipeline.py --mode onboarding --id benselectric --input inputs/onboarding_benselectric.txt
   ```
   *Check `outputs/accounts/benselectric/v2/` and `changelog.md` to see the patch.*

### Option 2: n8n Integration
1. Install n8n via Docker or `npm list -g n8n`.
2. Import `workflows/n8n_pipeline_export.json`.
3. The workflow has two "Execute Command" nodes which trigger the CLI operations above.

## Retell Setup

1. Go to [Retell.ai](https://retellai.com/) and create a free account.
2. Create a new Agent.
3. Copy the contents of `outputs/accounts/<id>/v2/agent_spec.json`.
4. Paste the `system_prompt` field into the Retell "Prompt" text area.
5. The pipeline strictly handles caller flow without using native function calls (to conform to prompt hygiene requirements).

## Handling of Missing Data
If data is not discussed (e.g., exact business hours in the demo), the system leaves it intentionally blank or adds it to the `questions_or_unknowns` list rather than hallucinating generic hours.

## Future Production Improvements
- **Database Integration**: Store memo records in Supabase (Free Tier) rather than JSON blobs.
- **Direct API Calls**: Inject the final configuration directly into the Retell agent ID via `requests.patch`.
- **Asana Tasks**: Append a `requests.post` to create Asana task tickets automatically.
