Reepy Row Battle Arena - work summary (December 23, 2026)
Done: Act Two encounters and four trainer views; a prototype DM view handles inventory and XP. The base screen shows the starter without an encounter.
Rare Candy levels and can evolve a starter at level 15. Level-ups grant three assignable stat points; administrative edits are DM-only in the prototype.
Battle: A phone-friendly layout keeps moves and the enemy together. Physical-dice prompts collect hit or miss and damage; ability cues and a local attack animation were added.
Tested: profiles, DM inventory and XP, KO reward, Rare Candy, evolution and stat allocation; miss and hit, a manual ability cue, and a 400px phone emulation. Test data was restored.
Limits: Saves are browser-local and do not sync; the DM gate is a bypassable prototype lock. Most ability effects and some rules need manual handling. No formal performance or real-phone test was done.
Next: Play-test on phones with the group, check encounter data and tabletop rulings, then review and commit/sync the local changes to GitHub when ready.
Status: The code changes are local, uncommitted and not deployed. Export browser saves for backup.
