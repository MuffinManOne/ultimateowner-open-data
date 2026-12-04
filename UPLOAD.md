# How to publish (about 30 minutes in all)

## 1. Zenodo (free DOI, researchers cite it)
1. Sign in at https://zenodo.org (GitHub or ORCID login is fine).
2. "New upload" → upload the 5 files in `data/`, `README.md`, `LICENSE` and `white-label-casino-research.zip`.
3. Copy the fields from `.zenodo.json`: title, description, creators, licence CC BY 4.0, keywords, and the 3 related identifiers (links to ultimateowner.org).
4. Publish. Send me the DOI: I add it to /data-api and the Dataset structured data.

## 2. GitHub (a public repo)
1. New public repo, e.g. `ultimateowner-open-data`.
2. Upload everything in this folder (keep `CITATION.cff`: GitHub shows a "Cite this repository" button).
3. Repo "About": website https://ultimateowner.org/data-api, topics: gambling, open-data, casino, regulation.
(Optional: connect the repo to Zenodo for a DOI per release, instead of step 1.)

## 3. Kaggle
1. https://www.kaggle.com/datasets → New dataset → upload `data/` + `README.md`.
2. Licence CC BY 4.0; paste the description from `dataset-metadata.json`; put the source link https://ultimateowner.org/data-api in the description.

## 4. Hugging Face (optional)
New dataset repo → upload `data/` and `README.md` (it becomes the dataset card). Licence: cc-by-4.0.

Rules: publish as yourself, no paid promotion, link only to ultimateowner.org pages. Tell me each URL when it is live; I check it and add the DOI to the site.
