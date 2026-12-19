---
name: lava-npc-continuity
description: Assess, implement or verify Lava's returning Baldur's Gate companions in Continuous_End for EET. Use for spawn and cutscene tracing, death-variable collisions, dialogue tables, shared XP and WeiDU tests.
---

# Lava NPC continuity

For analysis-only requests, report findings without editing. For implementation, follow the current repository conventions. Use Khalid as a worked example, checking each new NPC independently.

## Trace the actual encounter

1. Read Continuous_End/Continuous_End.tp2, Lib/Continuous_BCS.tph, Continuous_DLG.tph, Continuous_XP.tph, Continuous_Khalid.tph and Continuous_Baf/Continuous_Khalid.baf under the mod directory. Check git status and preserve unrelated edits.
2. Locate the source under D:/games/inex/mods and compare its TP2, component IDs and version with WeiDU.log in the relevant D:/games/inex/games installation. Distinguish EET from its BG1 source. Identify the saved actor and every joinable CRE by death variable, override, other scripts, dialogue, animation and inventory. Separate corpses, clones and quest actors.
3. Trace ARE actors, area scripts, dialogues, cutscenes, delayed encounters and mutually exclusive locations. Record gates, coordinates, facing, side effects, departure, recruitment and dismissal. Inspect EET_NPC_TRANSITION arguments and generated FATESP, AR4000 and AR4500 resources. EET may bypass the mod's standalone Fate Spirit dialogue.
4. For Khalid, khalid-bg2/KhalidBG2 creates L#KHA in AR0602. Preserve the jail table potion, JaheiraReleased and sleeping appearance. L#KHACSA removes him and L#KHACSB wakes him and installs sounds. Check optional PID scripts too. These details belong only to Khalid.

## Implement

- Wire the default-off flag, component 0, an unused standalone DESIGNATED number, installation predicates and duplicate guards. Follow the shared BCS then DLG then NPC library order. Update Readme.md and NPC_BG1_BG2.txt.
- Reuse the living former recruit via MoveGlobal. Preserve progression, kit and choices. Restore encounter scripts, dialogue, allegiance, appearance, required items and local state. Keep the original creation route for never-recruited actors. Guard every route against duplicates and respect death and plot choices. Preserve setup actions even when skipping creation.
- Patch only intended CRE death variables. Inspect PDIALOG/INTERDIA and BG, BD and 25 dialogue/banter tables before and after EET_End where available. Preserve early campaign rows. Replace only matching row keys when the new mod row exists. Check ITEM_USE and other actor restrictions.
- Never globally substitute a DV. Audit exact quoted references across installed BCS and DLG, including crossmods. In compiled EE BCS target object fields ending in "OB and separately handle string triggers such as Dead, Name and BeenInParty. In dialogue match actual actor argument positions. Preserve resource arguments, filenames, globals and longer identifiers. Investigate every residual match.
- Register the original BG2 DV and SoA override in jo_recruits before renaming table rows. Confirm the ToB override resolves from PDIALOG or explicitly handle its actual source. Disable competing join XP tiers in both scripts without removing quest rewards. Follow Continuous_XP.tph for one top-up per campaign, currently floor of 90% of protagonist XP with minima 161000 and 2500000. Never reduce existing XP.

## Verify

Use isolated game copies or fixtures with matching IDS, TLK, resources, pre-EET_End tables and component records. Avoid editing the live installation. Test standalone and component 0 separately from clean baselines. Include a collision fixture using the same token for an actor, script, dialogue, CRE, sound and global. Decompile results and verify only actor arguments changed. Check both CRE identities, dialogue rows, cutscene targets, spawn guards and both XP scripts. Installer success alone is insufficient.

Report which tests actually ran. Distinguish fixture checks, full EET_End merging and gameplay. For gameplay cover living prior recruits, dismissed, dead and never recruited, plot alternatives, rejoining without a second payout, ToB carryover, recall and fresh starts.
