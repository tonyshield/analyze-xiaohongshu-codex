# analyze-xiaohongshu-codex

> Scrape a Xiaohongshu account's note cards and cover images, then generate a 7-dimension methodology report and an interactive dashboard.

This is a Codex skill that opens the profile page, collects up to 100 note cards, downloads covers, and produces a structured report plus a dashboard HTML file.

## Features

- Scrape profile note cards (title, likes, cover URL, type)
- Download cover images for visual analysis
- Generate a 7-dimension Markdown report and structured `analysis.json`
- Build an interactive HTML dashboard from the analysis output

## Requirements

- Python 3.8+
- Playwright (Chromium)
- Codex app with skills support

## Install

Link the repo into your Codex skills folder:

```bash
mkdir -p ~/.codex/skills
ln -s <repo_path> ~/.codex/skills/analyze-xiaohongshu
```

Or copy it instead:

```bash
cp -R <repo_path> ~/.codex/skills/analyze-xiaohongshu
```

Install dependencies:

```bash
pip3 install -r <skill_dir>/scripts/requirements.txt
playwright install chromium
```

## Usage

In Codex, ask for an analysis and pass a profile URL or user ID, for example:

```
Analyze Xiaohongshu account https://www.xiaohongshu.com/user/profile/<ID>
```

Or run the scripts directly:

```bash
python3 <skill_dir>/scripts/scraper.py <account_url_or_id>
python3 <skill_dir>/scripts/dashboard.py <account_id>
```

## Outputs

```
<skill_dir>/data/
├── cookies.json
└── <account_id>/
    ├── profile.json
    ├── notes.json
    ├── report.md
    ├── analysis.json
    ├── dashboard.html
    └── covers/
```

## Reference

Inspired by [zhangchitc/analyze-xiaohongshu](https://github.com/zhangchitc/analyze-xiaohongshu).

## License

MIT
