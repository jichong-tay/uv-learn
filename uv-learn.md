```mermaid
flowchart LR
    %% =========================
    %% LEFT: uv-native workflow
    %% =========================
    subgraph UV["uv-native workflow (recommended)"]
        A1["pyproject.toml<br/>uv.lock"] --> A2["uv sync"]
        A2 --> A3[".venv (project-owned)"]
        A3 --> A4["uv run python app.py"]
        A4 --> A5["Code runs in<br/>isolated, reproducible env"]
    end

    %% =========================
    %% RIGHT: Traditional workflow
    %% =========================
    subgraph CONDA["conda + pip workflow (traditional)"]
        B1["conda activate base"] --> B2["uv pip install -r requirements.txt"]
        B2 --> B3["base environment (shared)"]
        B3 --> B4["python app.py"]
        B4 --> B5["Code runs in<br/>mutable, shared env"]
    end

    %% =========================
    %% Risk annotations
    %% =========================
    B3 -.-> R1["⚠ Env may already contain<br/>other packages"]
    B3 -.-> R2["⚠ Version drift over time"]
    B3 -.-> R3["⚠ Depends on correct shell activation"]

    A3 -.-> S1["✔ Environment owned by project"]
    A3 -.-> S2["✔ Matches uv.lock exactly"]
    A3 -.-> S3["✔ Same behavior in dev / CI / prod"]
```