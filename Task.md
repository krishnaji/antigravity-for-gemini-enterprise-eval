# AI Agent Task: Vertex AI Search Evaluation Pipeline

**Goal**: Harvest ground truth data from ServiceNow, formulate and execute queries against Vertex AI Search, safely append results to a JSONL dataset, and run the automated evaluation notebook.

## Context & Resources
- **Ground Truth System**: `https://dev193653.service-now.com/`
- **Target System**: `https://vertexaisearch.cloud.google.com/home/cid/4b6470aa-5f71-43ff-984e-a746735cbff4`
- **Query Templates**: `./query_templates.md`
- **Output Dataset**: `./vertex_evaluation.jsonl`
- **Evaluation Notebook**: `./eval.ipynb`

## Step-by-Step Instructions

**1. Harvest Ground Truth Data (Browser Subagent)**
- Use a browser subagent to navigate to the **Ground Truth System**.
- Find fresh, distinct examples of the following record types and store them in your context as `reference` data:
  - **Incidents**: Capture status, priority, and assignment.
  - **KB Articles**: Capture content and author.
  - **Catalog Items**: Capture price and description.

**2. Formulate Queries (Local File Read)**
- Read the exact templates defined in `query_templates.md`.
- Formulate specific queries by injecting the ground truth data you just harvested into these templates.

**3. Execute Queries & Capture Responses (Browser Subagent)**
For each formulated query, use a browser subagent to interact with the **Target System**:
- Input and submit the query.
- Capture the verbatim **Actual Response**.
- Click the "Diagnostic information" button (located via the CSS selector `md-icon-button[id="more-options-button"]`).
- Extract the complete **Diagnostic JSON** payload from the UI (ensure you capture the `assistToken`).

**4. Append Data (Safe File Write)**
- Format each execution into a single-line JSON string containing exactly these keys: `{"prompt": "...", "response": "...", "reference": "...", "diagnostic_info": {...}}`.
- **CRITICAL**: Do NOT overwrite the existing dataset. Use your terminal command tool to safely append the new JSONL records to `vertex_evaluation.jsonl` (e.g., using `echo '{"prompt": ...}' >> vertex_evaluation.jsonl`).

**5. Run Evaluation (Terminal)**
- Use your terminal command tool to install required dependencies and execute the notebook autonomously.
- Run the following command sequence to ensure the environment is active and the notebook executes:
  ```bash
  source ~/.virtualenvs/agents/bin/activate || python3 -m venv ~/.virtualenvs/agents && source ~/.virtualenvs/agents/bin/activate
  pip install pandas "google-cloud-aiplatform[evaluation]" jupyter nbconvert
  jupyter nbconvert --to notebook --execute eval.ipynb --output executed_eval.ipynb
**Final Deliverable**
- Parse the output of the notebook execution command and report the summary evaluation metrics to the user.
- End your response by telling the user: "To see the detailed report, please open executed_eval.ipynb from your IDE."