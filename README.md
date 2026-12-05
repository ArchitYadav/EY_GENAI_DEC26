# EY GenAI Programme — Lab Guide

Everything runs on your lab desktop. No git, no setup — the files are already here.

## Each half-day
1. Open the Quest page from the desktop browser:
   - Morning: `day1/day1_fn.html`  ·  Afternoon: `day1/day1_an.html`
   (or the link the trainer shares in chat)
2. Pick your lab VM (e.g. hgenai07) at sign-in.
3. Do each level: widgets → checkpoint → lab. Labs run in **Terminal (Labs)**:
   ```bash
   python setup_check.py                                   # Level 0
   python day1/labs/lab1_llm_mechanics.py                  # basic → proof code
   python day1/labs/lab1_llm_mechanics.py --stretch        # stretch (edit the ★ section first)
   python day1/labs/lab5_case_study.py                     # case study
   ```
4. Paste each proof code into the Quest page.
5. Click **⬇ Progress** after every level. The trainer collects it from your lab automatically.

## Stuck?
| Problem | Fix |
|---|---|
| Joined late | `python setup_check.py` then `python catchup.py`; ask the trainer for a fast-track code |
| 429 / API error | wait 30 s and run again — labs retry and switch endpoints automatically |
| Proof code doesn't match | you picked the wrong VM at sign-in → ❓ Stuck? → Reset |
| Lost Quest progress | ❓ Stuck? → Restore → pick the file from Downloads |

Check what the trainer will collect: `python sync.py`
