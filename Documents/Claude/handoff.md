# Handoff — 2026-12-15 03:44 ET
Was doing: nothing active. Sean asked for a quiet shutdown (MATLAB installs). Last work 2026-12-11: W004 and W005 fixed with tests, Never-open list settled (D008), four requests receipted.
Branch: claude/2026-12-08-clean-house, pushed (9777266, f150813, 2320a0a, 9ea4764) plus this handoff commit. Not proposed for merge: Sean, 2026-12-11 02:49 (L008): "Please only suggest merges if there are large changes in code." Small fixes keep building up on this branch.
Files touched (uncommitted after this commit): blockingFile.txt in the repo root (untracked; left by an interrupted loopOverCollections run, which deletes it at its next start; not committed, not deleted).
Running now: nothing
Next step: FIRST convert the work queue's priorities to cards (skill session-handoff, cards.md §4; required at the next edit of the list, not done now because Sean asked for a quick shutdown). Then W006 (made-up fixtures so the 9 network-bound test scripts run offline and hidden).
Open questions: none. Q006–Q008 defaults stand (D006); Q010–Q013 answered (D007, D008).
Waiting on the user: Sean's W002 edit (script_Exam2_CollectSubmissions.m line 383 still sets assignmentString = 'Week06_EXAM1'); merging claude/2026-12-04-exam1-loop-fix (W001) and claude/2026-12-04-untrack-roster (D004; Data/roster_2026_01_06.csv is still tracked on main until it merges).
Requests: none waiting. DebugTools W049 Done (install is DebugTools_2026_12_12b, checked 2026-12-15 03:44). Kit W064, W067, W078 Done (2026-12-11).
Gotchas found: L005 Glob `*.m` searches subfolders, so search Functions\ or name a file. L007 branch mode: push claude/ branches without asking. L008 merge requests only for large code changes. Git-ignored folders (Utilities\, Data\) are invisible to Glob/Grep; use `file <path>` or Read by name. Every test script except setRcloneFolder's and gradeExam's reaches OneDrive or Data\: never run them from Claude. loopOverCollections with exitCounter=0 runs no turn (safe input test).
Commit message ready: none pending after the handoff commit.
Helper scripts (Project_CollectStudentSubmissions\scratch): claudeRun_B001.m, claudeRun_B001_testSection.m, claudeRun_sweep.m, claudeRun_safeTests.m, claudeRun_W005.m.
Context not carried over: none known.
