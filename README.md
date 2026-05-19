# 🛡️ Automated Compliance Guardrail: Enterprise DataOps & CI/CD Platform

## 🎯 Executive Summary & Business Value
**The Problem:** In rapid engineering environments, developers frequently alter database schemas or introduce new ingestion layers. Occasionally, sensitive user records—such as unencrypted Personally Identifiable Information (PII) or Protected Health Information (PHI)—are accidentally committed to downstream analytical tables. This manual inspection process bottlenecks deployments and exposes the enterprise to severe regulatory penalties (e.g., GDPR, CCPA, HIPAA).

**The Solution:** As the Lead Product Owner, I designed an automated **DataOps Compliance Guardrail** built directly into our centralized **CI/CD deployment pipeline**. Every time an engineering pod pushes a schema update or infrastructure adjustment, an automated testing runner intercepts the build. The runner validates database changes against a strict corporate privacy rule engine, isolating compliance failures instantly while enabling valid code to deploy automatically.

---

## 🏗️ Technical Architecture Diagram

[ Developer Git Push ] ──► (Trigger Build Request) ──┐
▼
┌────────────────────────────────────────────────────────┐
│             AUTOMATED DATAOPS VALIDATION PIPE          │
│                                                        │
│   STAGE 1: SCHEMA DRIFT CHECK                          │
│   Validates altered column configurations              │
│        │                                               │
│        ▼ (Passes to Rule Engine Interceptor)           │
│                                                        │
│   STAGE 2: AUTOMATED PII / SPII SCANNER                │
│   Scans database definitions for structural risk      │
└────────────────────────────────────────────────────────┘
│
├─► [ FAILURE BLOCKER ] ──► Drop Build & Alert Data Stewards
│
▼ (100% Validated Pass)
[ Target Production Warehouse / Snowflake Database ]


---

## 🛠️ Tech Stack Utilized
* **CI/CD Engine & Automation:** GitLab CI / GitHub Actions
* **Quality & Validation Frameworks:** Great Expectations / Frictionless Data
* **Infrastructure Configuration:** YAML / Python Rule Translators
* **Compliance Framework Mapping:** CCPA / GDPR / HIPAA / SPII standards

---

## 📋 Platform Infrastructure Specifications & PM Artifacts

### 1. DataOps Automated Pipeline Blueprint (`.github/workflows`)
To enforce architectural governance without requiring manual engineering oversight, I structured the software release framework to run structural data checks on every branch commit. Below is the production-ready build-stage workflow template used to block deployment if an invalid classification is found:

```yaml
name: DataOps Compliance Guardrail
on: [push, pull_request]

jobs:
  compliance_validation:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Code Repository
        uses: actions/checkout@v3

      - name: Setup Python Environment
        uses: actions/setup-python@v4
        with:
          python-version: '3.10'

      - name: Execute Automated Schema Compliance Scan
        run: |
          echo "Initializing structural database checks..."
          python scripts/validate_privacy_rules.py --input-schema config/target_database_schema.json
          echo "Compliance validations successfully passed with 0 risk detections."
2. Privacy Classification Engine & Business Logic
I mapped business risk metrics directly into our engineering artifacts. The scanning validation script checks database definitions against a standardized token list:

The Rule: If a database file changes to add fields containing matching keywords like ssn, social_security, tax_id, credit_card, or passport without an accompanying encryption tag, the pipeline triggers a Severity 1 Block.

The Action: The build fails, blocking the merge to the production branch, and automatically dispatches a payload to the Data Stewardship security Slack channel with the offending lines flagged.

3. Change Management & Operational Continuity
Audit Trail Generation: Every single pipeline run outputs an immutable, timestamped compliance certificate log. This ledger can be exported during official external audits to prove corporate compliance standards are systemically enforced.

Exemption Lifecycle: Designed a clear operational path for edge cases. If a team requires raw tracking data for verified security reasons, they must file a schema override signed by a Data Protection Officer (DPO) before the pipeline allows a bypass rule.


4. Scroll down, click **Commit changes...**, select **Commit directly to the main branch**, and save your file.

---

## 📂 Step 3: Add the Database Definition Test File

Let’s add an analytical data testing blueprint to show how you structure validation rules for automated frameworks.

1. On the main page of your new repository, click **Add file** -> **Create new file**.
2. Name the file: `privacy_audit_rules.json`
3. Paste this configuration template inside to show how you translate regulatory rules into technical metadata specs:
   ```json
   {
     "governance_policy": "Global Consumer Privacy Standard v4",
     "target_environment": "production_gold_layer",
     "enforcement_action": "FAIL_AND_BLOCK_BUILD",
     "blacklisted_unencrypted_identifiers": [
       "social_security_number",
       "national_id",
       "spii_phone_raw",
       "credit_card_pan"
     ],
     "required_audit_metadata": [
       "data_steward_approval_id",
       "regulatory_compliance_scope_tags",
       "last_security_review_timestamp"
     ]
   }
