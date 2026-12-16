# Digital Forensics & Incident Response

A structured knowledge base for digital forensics, incident response, endpoint investigation, cloud security, detection engineering, and hands-on labs.

## Repository map

| Directory | Contents |
|---|---|
| [artifacts/](artifacts/) | Windows, browser, and other forensic artifact references |
| [cloud/](cloud/) | AWS learning, GuardDuty investigations, and CloudWatch queries |
| [detections/](detections/) | EDR and detection-engineering references |
| [labs/](labs/) | Reproducible Windows, SCCM, and network lab notes |
| [learning/](learning/) | Learning paths, lessons, and reusable learning prompts |
| [linux/](linux/) | Linux commands, authentication logs, and investigation notes |
| [references/](references/) | Source documents and external reference material |
| [research/](research/) | Technical research and experiments |
| [tools/](tools/) | Analyst utility notes and helper scripts |
| [workflows/](workflows/) | Git and detection-as-code workflows |
| [.github/skills/](.github/skills/) | Repository-specific assistant skills |

## How to use this repository

1. Start with the platform or topic directory relevant to the investigation.
2. Keep original source material intact; add corrections or annotations in a separate section or file.
3. Store lab-only experiments under `labs/` and document prerequisites, environment, steps, evidence, and cleanup.
4. Prefer descriptive, lowercase, hyphen-separated filenames.
5. Do not commit live credentials, access tokens, customer data, production evidence, or unredacted sensitive artifacts.

## Content conventions

- **Artifacts:** what the artifact is, location, collection method, interpretation, and limitations.
- **Investigations:** objective, scope, timeline, commands, findings, and next steps.
- **Labs:** isolated environment, safe test data, execution steps, expected telemetry, and cleanup.
- **Detection references:** telemetry source, logic, tuning considerations, and validation steps.

> Existing notes and files have been reorganized by topic. Their contents are preserved; review technical accuracy before using any command or procedure in a production environment.
