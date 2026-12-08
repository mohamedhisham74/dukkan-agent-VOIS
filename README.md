# Session 1 self-study: NLP foundations for agents

This branch contains [Mohamed Hisham's completed notebook](s1_nlp_foundations_mohamed_hisham74.ipynb) for the Dukkan self-study exercise. It explores customer messages in English, Arabic, Egyptian dialect, and Franco-Arabic through text cleaning, language rules, tokenization, embeddings, and attention.

## Run Parts 1–6

Use Python 3.11. From the root of this `self-study` checkout:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python -m pip install -r requirements.txt
git restore --source=origin/main --worktree -- data/messages.jsonl
.\.venv\Scripts\python -m jupyter lab s1_nlp_foundations_mohamed_hisham74.ipynb
```

The data command copies the synthetic `data/messages.jsonl` file from `main` into the working tree; it does not add the file to the `self-study` branch. Select the `.venv` kernel in Jupyter. The tokenizer and embedding sections download models from Hugging Face on their first run, so they need an internet connection.

The optional Gemini token-count cell needs `GOOGLE_API_KEY` in the environment. Keep API keys out of the notebook and its saved outputs.

## Run Part 7

Part 7 imports `run_extraction.py`, `dukkan`, and `agents/dukkan_extractor` from the full Dukkan project and makes model calls. It assumes the notebook is in a `selfstudy/` directory directly under that project's root. To run it, use a separate checkout of `main`, copy this notebook into its `selfstudy/` directory, install both the main project's `requirements.txt` and this branch's `requirements.txt` in the same environment, configure the main project's `.env`, and launch Jupyter from `selfstudy/`. Copy any updated notebook back to this branch before committing it.

The notebook's original setup and hand-in instructions refer to that `selfstudy/` layout. On this branch the notebook is at the repository root, so the commands above are the ones to use for Parts 1–6.
