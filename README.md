# Prototypspecialisten

Canonical GPT-projekt för en UX-fokuserad prototypbyggare som skapar körbara, responsiva webbprototyper med realistisk exempeldata.

## Aktuell status

Steg 1–13 är implementerade. Projektversion **1.4.0** migreras från tagg v1.3.0 till GPT Byggaren **1.7.1**. Sex aktiva distributioner härleds från samma core och sex skillmoduler: ChatGPT Chat, Claude Projects, Claude Skills, Claude Plugin, OpenCode och OpenAI Plugin. Custom GPT är historisk och inaktiv. Funktionell host-smoke och GitHub CI återstår.

## Validering

```bash
python scripts/lint_gpt_project.py --project-root .
python scripts/validate_model_robustness.py --project-root .
python scripts/validate_eval_coverage.py --project-root .
python scripts/project_hygiene.py --project-root . --mode checkpoint
python scripts/validate_distributions.py --project-root .
python scripts/validate_runtime_parity.py --project-root .
```

## Bygga RC-paketen

```bash
python scripts/build_distributions.py \
  --project-root . \
  --version 1.4.0
```

Genererade runtimepaket finns i `dist/`. Chat-distributionen kan bifogas i en ChatGPT-konversation. Claude Plugin innehåller de sex befintliga skillsen och en ingångsskill (start).

## UX- och prototypworkflow

Workflowet definierar explicita outputs och gates för behov, scope, informationsarkitektur, huvudflöden, obligatorisk exempeldata och responsiv strategi. Se `assistant/policies/ux-prototype-workflow.md`.

## Förhandsvisningskontrakt

Previewverktygen används som **progressive enhancement**. Agent Workspace ansvarar primärt för build/verifiering och temporär artefakt, PWA Preview för temporär publik HTTPS-hosting och Browser Screenshot för faktisk browser-rendering. När alla tre finns är normal kedja **Agent Workspace → PWA Preview → Browser Screenshot**. Partiella kombinationer används när deras verkliga in-/utdata går att koppla ihop, och projektet ska fungera utan någon av dem.

Screenshot-strategin är desktop-first: normalt tas 1440×900, medan tablet/mobil fångas vid behov. Responsiv design bedöms fortfarande för 390×844, 768×1024 och 1440×900. Build, preview och browser-verifiering hålls som separata evidensnivåer. Se `assistant/policies/preview-contract.md`.

## Kodgenereringskontrakt

React + TypeScript + Vite är standardstack med deterministiska fixtures, tunt mock-service-lager, browserpersistens, responsiv implementation och GitHub Pages-kompatibel statisk deployment. Se `assistant/policies/code-generation-contract.md`.

## Valideringskontrakt

Build, hosting, huvudflöden, exempeldata, tre formfaktorer, accessibility och UX-review bedöms systematiskt. Optional preview-/browserfel får inte radera tidigare verifierad build. Se `assistant/policies/validation-quality-gates.md`.

## ChatGPT Chat-runtime

Steg 6 aktiverar och validerar en Chat ZIP från canonical källor. Se `docs/chat-runtime.md`.

## Historisk Custom GPT-runtime

Historiskt aktiverade steg 7 Builder-paketet (numera inaktivt) utan att flytta kritiskt beteende till Knowledge. Installerade prototypplugins används som optional capability providers. Se `docs/custom-gpt-runtime.md`.

## OpenCode-distribution

OpenCode-paketet är workspace-first för faktisk implementation, build och validering och använder samma canonical beteende som de andra aktiva distributionerna.

## OpenAI Plugin

OpenAI Plugin är en skills-first peer distribution med `equivalent_runtime_dependent` parity. Full canonical prototypimplementation kräver att hosten erbjuder writable filesystem, persistent workspace och code execution. Agent Workspace, PWA Preview och Browser Screenshot är valfria förstärkningar och får inte bli kärnberoenden.

## Evals och modellrobusthet

Evalpaketet täcker idé, skärmdump, URL, responsiv översättning, formulär/fel, browser-fallback, pluginfrånvaro, partiella capability-kombinationer, failure isolation, cleanup, återupptagning och runtime parity. Coverage-gaten körs med `scripts/validate_eval_coverage.py`.

## Runtime parity och RC

Slutlig parity-gate jämför canonicala kontrakt mellan samtliga sex aktiva distributioner. RC-readiness kräver att alla plansteg är klara, att inga varningar eller blockerare finns kvar och att slutlig hygiene passerar.

## GitHub Actions och release

CI finns i `.github/workflows/ci.yml` och körs vid push, pull request och manuell dispatch. GitHub Release-byggning finns i `.github/workflows/release.yml`; release-taggen används som version och distributionspaket plus checksummor bifogas.

Byggmotorn är versionslåst till 1.7.1 genom incheckade originalskript i scripts/. Ingen separat projektspecifik Engine krävs; runtime använder värdens kapabiliteter.
