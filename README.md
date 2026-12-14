# Adapt-CEFR

A single-page web application for building **silver corpora of reading texts adapted to CEFR levels** (A1 to C2), in French and English. Texts only, no comprehension questions.

Two language models write two versions (A and B) of the same text from the same prompt. A human annotator rates both blind, chooses the better one and edits it into a final version. An LLM judge rates the same versions, so human judgment, the judge and automatic metrics can be compared.

> Master's thesis project. Human judgment is the reference.

## Use it

- **Online**: open the GitHub Pages address of this repository (see *Deploy* below).
- **Offline**: download `index.html` and open it in a recent browser (Chrome, Firefox, Edge, Safari). No installation, no server.

## How it works

| Step | What happens |
|---|---|
| **Corpus** | Load a `.txt` text (adaptation: simplification, complexification or adaptation) or fill in a brief (generation). Two generators write versions A and B. |
| **Evaluate** | Rate A and B from 1 to 5 on level, meaning (or brief) and grammar/naturalness, without knowing the models; choose the better version. |
| **Adapt** | Edit the chosen version into the final one and validate it for the corpus. |
| **Analysis** | Model duels, level reached, human contribution, agreement (Krippendorff's α), SARI, costs and time; export the corpus (JSONL) and a CSV. Administrator only. |

### Roles

- **Administrator**: sets up the models (Settings → LLMs), generates texts, sends batch files to annotators, imports their results and analyses them.
- **Annotator**: imports a batch file, evaluates (and adapts) the texts, exports the results file. Model names, model pairs and the judge stay hidden; level profiles and prompts are read only.

Temporary restriction: the **Adapt** step is greyed out for annotators (`ADAPT_FOR_ANNOTATORS = false` in `index.html`).

### Models

Generators and judge are reached through **OpenRouter** (one key), direct APIs or a local **Ollama**. The judge rates A and B twice in both orders at temperature 0, then rates each validated final version blind. A warning is shown if the judge belongs to the same model family as a generator.

## Data and privacy

- **Nothing is sent to a server** other than the model providers you configure. All data (texts, evaluations, settings) is stored **in the browser** (IndexedDB, or localStorage), separately for each browser, profile and address.
- **Clearing the browser's data deletes everything**: save a backup regularly (Settings → Data → *Save a backup*).
- **API keys** stay in memory for the session unless you save the configuration. A saved configuration file contains the keys **in clear text**: never commit it, never share it. `.gitignore` excludes these files.
- For annotators, give each person their own OpenRouter key with a spending limit, so it can be revoked.

## Corpus sources

- **Calibration** (internal only): 30 to 60 already graded FLE texts.
- **Shareable corpus**: free sources (Gallica, Wikipedia, Vikidia, Creative Commons press).
- Texts under copyright are not part of this repository (keep them in `corpus-private/`, which is ignored).

## Deploy on GitHub Pages

1. Create the repository on GitHub and push this folder to the `main` branch.
2. In the repository: **Settings → Pages → Source: GitHub Actions**.
3. The workflow in `.github/workflows/pages.yml` publishes `index.html` at each push. The address appears in Settings → Pages.

Each address has its own browser storage: data entered in the local file is not visible on the online version, and the reverse. Use backups to move data.

## Repository content

```
index.html                    the whole application (HTML, CSS, JavaScript)
README.md                     this file
.gitignore                    excludes keys, backups, results and private texts
.github/workflows/pages.yml   publication on GitHub Pages
```

## Licence

To be chosen by the author before publication.
