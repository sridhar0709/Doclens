# DocLens

A FastAPI eligibility and document workflow with a Next.js interface. Use synthetic applicant details for local testing.

## Local checks

1. Create an isolated Python environment in the repository root. Install **python -m pip install -r Backend/requirements.txt**.
2. From Backend run **python -m pytest -q**. Tests exercise intake, eligibility, ranking, document gaps and drafting.
3. From frontend run **npm ci**, **npm run typecheck**, then **npm run build**.

## Run

Start the API from the root with **python -m uvicorn Backend.main:app --reload**. Check /api/health. In frontend run **npm run dev**. Use the environment examples to configure Supabase and optional providers. Keep service credentials on the server. Local test success does not verify production configuration or real eligibility.
