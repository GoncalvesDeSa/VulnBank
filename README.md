# vuln-bank — Academic Copy (Secure Software Development / SAST)
 
> ⚠️ **Academic copy.** This is a **standalone clone** of
> [`Commando-X/vuln-bank`](https://github.com/Commando-X/vuln-bank) (not a GitHub
> fork — it has no upstream link), reproduced **solely** for the *Secure Software
> Development* course assignment. All original application code and design belong
> to the upstream authors — our contribution is limited to the SAST analysis and
> the security remediations described below.
>
> 📄 The **original project documentation** is preserved, unchanged, in
> [`README2.md`](./README2.md).
 
---
 
## Group
 
| Member                           | Assigned vulnerabilities |
|----------------------------------|--------------------------|
| `[30401](https://github.com/GoncalvesDeSa)` | SQL Injection (CWE-89), Reflected/Stored XSS (CWE-79), Debug Enabled (CWE-489) |
| `<[32702](https://github.com/rguedes)>` | SSRF, TLS misconfiguration, JWT weaknesses |
 
**Course:** Desenvolvimento de Software Seguro
**Assignment:** — *Análise e Remediação de Código através de SAST*
 
---
 
## What this copy is about
 
The assignment requires running a SAST scan **before** and **after** fixing at
least three classes of vulnerability (per student), and documenting the
difference. The workflow applied to every finding:
 
```mermaid
flowchart LR
    A[SAST scan<br/>baseline] --> B[Identify finding]
    B --> C[Apply fix]
    C --> D[Rebuild image<br/>docker compose]
    D --> E[Re-scan<br/>confirm remediation]
```
 
- **Primary SAST tool:** Checkmarx One (CxOne), *ASA Premium* preset.
- **Cross-validation:** Semgrep (pattern-based) and Bandit (AST-based, Python only).
---
 
## Where to find the analysis
 
| Path | Contents |
|------|----------|
| [`Sast-analysis/`](./Sast-analysis) | Scan outputs (CxOne, Semgrep, Bandit) — both baseline and post-fix |
| [`README2.md`](./README2.md) | Untouched documentation from the upstream project |
 
### Viewing the original (pre-remediation) code
 
The current `main` branch reflects the **post-remediation** state.
To inspect the code **as it was before** any fix, check out the baseline tag:
 
```bash
git checkout <tag-baseline>      # e.g. git checkout baseline-original
```
 
> This tag is what makes the before/after scan comparison reproducible:
> anyone can scan the tagged commit (baseline) and `main` (fixed) and diff them.
 
---
 
## Running locally
 
> ⚠️ Test **only** against your local container at `http://localhost:5000`.
> Do **not** point exploits at any public/hosted instance — it does not carry these fixes.
 
```bash
git clone <fork-url>
cd vuln-bank
docker compose up -d --build     # --build is MANDATORY: source is COPYied into the image, not mounted
```
 
Then open <http://localhost:5000>.
 
Handy commands:
 
```bash
docker compose logs -f web       # follow application logs (Ctrl+C exits without stopping)
docker compose down              # stop the stack
```
 
---
 
## Attribution & academic integrity
 
This is **not** original application code. The upstream project, its authors, and
its license remain as published at
[`Commando-X/vuln-bank`](https://github.com/Commando-X/vuln-bank). This repository
exists purely for educational analysis. The **only** intended modifications are:
 
1. the security fixes documented in [`REMEDIATION_NOTES.md`](./REMEDIATION_NOTES.md), and
2. the scan artifacts under [`Sast-analysis/`](./Sast-analysis).

