# demo_happyscribe_contents_gen

Demo from 2025: a Python script that turns a list of subtitle-format conversions into a static site of landing pages, blog articles and use cases written by an OpenAI model. The topic and the branding come from HappyScribe, a third-party company. This repository is an independent demo and has no affiliation with it.

Sample output: https://monsiaz.github.io/demo_happyscribe_contents_gen/

## Input and output

- Input: `settings/srt_contents.csv`, one row per conversion (two formats, two keywords with search volumes, a URL), and the prompt templates in `Prompts/`.
- `preview.json`: for each row, the search context, the landing copy, the FAQ, the comparison table and the lists of blog and use-case ideas.
- `demo_site/`: one landing page, its blog articles and its use-case pages as HTML, plus `index.html`.
- `deploy.sh` runs the script, copies `demo_site/` to `docs/` (the folder GitHub Pages serves), commits and pushes.

## Stack and requirements

- Python 3.9 or later, with `openai`, `pandas` and `google-search-results` (the SerpApi client), listed in `settings/requirements.txt`.
- An OpenAI key. A SerpApi key is optional: without it the script skips the search context.
- Pages load Bootstrap 5.3 from a CDN.

## Run

```bash
pip install -r settings/requirements.txt
cp settings/keys.example.txt settings/keys.txt   # then fill OPENAI_API_KEY and SERPAPI_API_KEY
python script.py --debug
```

Other arguments: `--input_csv`, `--output_json`, `--concurrency` (default 6), `--limit`. The script reads the keys from `settings/keys.txt` only. Git ignores that file.

## Result

The committed sample covers one conversion, SRT to VTT: 1 landing page, 10 blog articles, 10 use-case pages. From `preview.json`:

```json
{
  "title": "How to batch convert srt to vtt on Windows",
  "meta": "Learn a step by step guide to batch convert multiple SRT subtitle files to VTT using free tools and scripts on Windows platforms."
}
```

## Limits

- Test mode is on by default and no argument turns it off: a run handles the row with the highest search volume. Edit `DEFAULT_TEST_MODE` and `TEST_ROW_COUNT` in `script.py` to do more.
- Every run calls the OpenAI API, which bills per token. The model name `o4-mini-2025-04-16` and the canonical URL of the pages are hard-coded.
- The pages are model output. The API examples in them use placeholder keys.

## Licence

MIT, see `LICENSE`.
