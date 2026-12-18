---
name: healthvietnam-medical-research
description: Answer evidence-based medical, lab, nutrition, condition, medication, and preventive care questions in 8 languages (vi, en, zh, th, id, lo, km, my) via Health Vietnam's curated clinical library, 41 clinical/health calculators, and zero-auth Streamable HTTP Remote MCP.
homepage: https://github.com/healthvietnam/healthvietnam.com
metadata:
  version: 1
---

<!-- Canonical upstream skill & full 5-skill bundle: https://github.com/healthvietnam/healthvietnam.com/tree/main/skills -->

# Health Vietnam — Evidence-Based Medical Q&A & Clinical Calculators

Use this skill when a user asks about a medical condition, symptom, lab result, nutrition target, medication mechanism/safety, or preventive care topic — across **English, Vietnamese, Simplified Chinese, Thai, Indonesian, Lao, Khmer, or Burmese**.

## Remote MCP Connection (Zero-Auth, Read-Only)

Connect any MCP-compatible client to the Streamable HTTP endpoint (`https://healthvietnam.com/mcp`, 11 read-only tools):

```json
{
  "mcpServers": {
    "healthvietnam": {
      "type": "http",
      "url": "https://healthvietnam.com/mcp"
    }
  }
}
```

## Workflow

1. **Screen for medical red flags first** — If the prompt describes acute emergency signs (chest pain, FAST stroke signs, severe dyspnea, anaphylaxis, uncontrolled bleeding, suicidal crisis, or hypertensive urgency ≥ 180/120 mmHg with symptoms), advise urgent local emergency care (`115` in Vietnam, `911` in US, `1669` in Thailand) up front.
2. **Search clinical guides (`search_medical_guides`)** — Call with focused query, `lang` (`vi`, `en`, `zh`, `lo`, `km`, `my`, `th`, `id`), and `limit: 6`. Always cite the returned canonical `healthvietnam.com` URLs.
3. **Traverse ICD-10 / WHO ATC hubs & knowledge graph (`search_medical_hubs`, `get_medical_knowledge_graph`)** — Resolve condition, medication, or vaccine codes and explore related diseases, treatments, diets, and calculators.
4. **Run deterministic formulas (`recommend_clinical_tools`, `calculate_health_metric`)** — Select and compute from 41 validated calculators (e.g., `bmi` with WHO Asia-Pacific ≥ 23/25 cutoffs, `egfr` CKD-EPI 2021, `hba1c` ADAG, `lipid`, `blood-pressure` VNHA/ESC/AHA).

## Privacy & Non-Diagnostic Guardrails

- Educational reference only — never diagnose, prescribe, or advise stopping prescribed medication.
- Client-side calculators on `healthvietnam.com/en/tools` execute locally in the browser; when calling Remote MCP (`https://healthvietnam.com/mcp`), avoid sending identifiable patient PHI.
- Full 5-skill bundle (`npx skills add healthvietnam/healthvietnam.com`): `medical-qa-research`, `lab-result-interpreter`, `nutrition-and-diet-planner`, `maternal-and-family-wellness`, `sea-multilingual-health-navigator`.
