# AI Resume Tailoring Tool

Tailor your resume to a specific job description in one shot. Powered by Claude with structured output, ATS-aware keyword scoring, and a clean DOCX/PDF/Markdown export pipeline.

## Features

- **Job-aware rewriting** — rewrites bullets to match the JD's keywords without lying
- **ATS keyword score** — shows match % before and after
- **Strict guardrails** — Claude is instructed to never invent experience or titles
- **Multi-format I/O** — input as Markdown/DOCX, output as Markdown/DOCX/PDF
- **Diff preview** — see exactly what changed
- **Cover letter generation** — optional, in your voice

## Quick Start

```bash
pip install -r requirements.txt
export ANTHROPIC_API_KEY=sk-ant-...

python -m resume_tailor tailor \
  --resume my_resume.md \
  --jd job.txt \
  --out tailored_resume.md \
  --format md
```

## Workflow

```
resume.md ─┐
           │   ┌── extract_keywords() ── JD keywords
job.txt ───┴───┤
               ├── score_match()       ── before %
               ├── tailor_resume()     ── Claude rewrites bullets
               ├── score_match()       ── after %
               └── export()            ── md / docx / pdf
```

## Hard rules (built into the system prompt)

- Never invent companies, titles, dates, or technologies you didn't use
- Reorder and rephrase bullets, but only describe real work
- Preserve impact metrics
- Match tone (concise, action-verb led)

## Library API

```python
from resume_tailor import tailor

result = tailor(
    resume_text=open("resume.md").read(),
    job_description=open("job.txt").read(),
)
print(f"Match: {result.before_score:.0%} → {result.after_score:.0%}")
print(result.tailored_markdown)
```

## Cover letter (optional)

```bash
python -m resume_tailor cover --resume my_resume.md --jd job.txt
```

## Tech

Python 3.10+, Anthropic SDK, python-docx, ReportLab, Pydantic v2.

## License

MIT
