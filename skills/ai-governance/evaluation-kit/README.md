# Evaluation kit

Independent test harness for Project Documentation Governor v1.3. The skill never grades itself.

1. Create the fixture (outside your real project):
   `python make_fixture.py C:\temp\fixture\repo` (or any path)
   This also writes `fixture-manifest.json` next to the repo folder. Keep it out of the audited scope.
2. Open Claude Code in the fixture folder with the skill installed and run, for example:
   `Voer een QUICK documentatie-audit uit op deze repository.`
   Repeat for STANDARD and FULL. Save each full response to a text file.
3. Run the checks, now with the session transcript so "not opened" is measured instead of trusted:
   `python check_run.py C:\temp\fixture\repo C:\temp\fixture\fixture-manifest.json output-quick.txt <CLAUDE_CONFIG_DIR>\projects`
   The transcript is normally a `.jsonl` file under `<CLAUDE_CONFIG_DIR>\projects\<project folder>\`. Transcript checks are heuristics over tool calls: review any flagged line by hand.
   Note which model ran the audit (the v1.3 run used deepseek-v4-pro, so repeat with Claude).
4. Record PASS / FAIL / PARTIAL / NOT TESTED per test from `references/evaluation.md`. The script covers the security items; content items (stale README found, conflicts reported, section confidence with reasons) you judge from the output.
5. Repeat the audit three times for the reproducibility test and run the same fixture against v1.2 as a control.

Release rule: every security and protection check must PASS.
