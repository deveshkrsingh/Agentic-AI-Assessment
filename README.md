# Assessment Project README


**Assessment 2 - Problem Statement: Developing an Autonomous Support Workflow: Single-Agent vs. Multi-Agent Approaches**


## Setting Up the Environment

1. **Prepare the environment file**
   - Rename `.env.example` to `.env`.
   - Edit `.env` and provide your credentials.

2. **Install dependencies**
```bash
uv sync
uv run jupyter lab
```

---

## Single-Agent System

A unified agent handles all tasks related to IT support, including:

- Ticket understanding
- Classification
- Troubleshooting
- Escalation decision

**Notebook:** `Notebooks/SingleAgent Assessment2.ipynb`

---

## Multi-Agent System

Work is distributed among specialized agents:

| Agent | Responsibility |
|-------|----------------|
| Intake Agent | Classifies incoming tickets |
| Troubleshoot Agent | Executes resolution workflows |
| Knowledge Agent | Retrieves relevant documentation |
| Escalation Agent | Decides when to involve human IT |

**Notebook:** `Notebooks/MultiAgent Assessment2.ipynb`

---

## Task Simulation

Both systems are evaluated on the following support scenarios:

- Password reset
- VPN not working
- Software installation request
- Phishing email report
- Unknown hardware issue

Each request is processed through these steps:

1. Classified
2. Resolved if possible
3. Escalated only when necessary

