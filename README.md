# More Style for Mages MSFM for BGEE with or without SoD, BG2EE, EET, and IWDEE
Pecca's More Style for Mages, fixed and updated!

This update was primarily coded by larryerb and the update was made with Pecca's consent.

Forum: https://forums.beamdog.com/discussion/18108/mod-more-style-for-mages-v1-56/p1

With much appreciation to Claude AI for finding and fixing many things!  Alleluia!

# Changelog

## v1.8.2 (2026-12-25, maintenance update)
- EET with Icewind Dale (IWD1_EET): Orrick in Kuldahar now sells the two circlets, the Wizard's Hat, the wand and the staffs there too, as on IWD:EE. The list of vendors shows him as well.
- EET with Icewind Dale: both robe components now also change the nine Icewind Dale robes, as on IWD:EE.
- Install this mod after IWD1_EET. Nothing changes on the other games. Checked in the installed files, not played. Made with Claude (AI).

## v1.8.1 (2026-12-24, maintenance update)
- Big parties (SadoEE, up to 32 members): members 7 and up now arrive on walkable ground near the rest when the party is moved together. 20 arrival points now each have their own list of 26 spots (`es_bp_spots.tpa`), made from the area maps, because some of the old spots were on walls, water or other obstacles.
- Before this version, members 7 and up all arrived on one single point.
- Shared code `es_big_party.tpa` is now version 1.6.0 (was 1.0.1). Nothing changes in a party of up to six. Made with Claude (AI).
- Checked with WeiDU: members 7 to 32 get the listed spots, and running it twice changes nothing. The whole mod was not installed again for this change, and it was not seen in play.

## v1.8.0 (maintenance 2026-12-19)
- NPC familiars that didn't appear (forum reports 2025-2026, BG:EE and BG2:EE): the NPC familiar code sits at the bottom of the NPC's override script and reacted only to the one-pass SpellCast trigger, so it failed when a save had no override script set for the NPC (found by Pecca, 2026-11-10) or when a block higher in the NPC's script was busy at that moment.
- Find Familiar (SPWI123) and its innate copy (SPCL342) now also set the caster's local rgfncast (opcode 309). The NPC familiar blocks answer that local as well as the SpellCast trigger and clear it, so a busy script answers on its next pass.
- New fallback in the campaign's global script (BALDUR, BALDUR25, BDBALDUR), one per NPC familiar: when the local is still set one round after the cast, the NPC's own script did not answer and the global script makes the same familiar (same creature, same actions, still one per game). On EET the BG1 and SoA familiars in BALDUR.BCS are told apart by ENDOFBG1. No NPC script is changed or reassigned, so other mods' script changes stay. Code: msfm/lib/rg_famfallback.tph.
- Morte the Familiar: its component 22, answered "Morte" for an NPC, turns the fallback off for that NPC too (the blocks read rgfnonefor<npc>, as Morte expects). The 1.7.9 Morte-first code now leaves the global scripts alone.
- Stone of teleportation (ToB): OH4200 (Rasaad's quest map) is no longer a destination, the same as Teleport without Error (user decision 2026-12-19, open question 2). Saves that already found it simply no longer list it.
- Tested on EET (with Morte the Familiar 1.3.1 in both install orders), BG2:EE and BG:EE: installs without warnings, the fallback blocks are generated for every NPC familiar (EET 20/7/7 in BALDUR/BALDUR25/BDBALDUR, BG2:EE 8/7, BG:EE 12), Morte's component 22 disables them, uninstall leaves the copies identical. Not played in game; no save without an override script could be made, because the test runs don't start the game.
- Version string v1.8.0.

## v1.7.9 (maintenance 2026-12-19)
- Morte the Familiar installed first (its component 10 or 20, then this mod's component 22): NPC mages got two familiars when they cast Find Familiar, this mod's and Morte. Component 22 now adds two blocks to the top of each NPC script that has this mod's familiar code: the NPC is marked as having this mod's familiar (b-mrtmsfm) and Morte's call flags for that NPC are cleared, and Morte's call blocks in BALDUR.BCS, BALDUR25.BCS and BDBALDUR.BCS skip a party member with that mark (the same check Morte's own component 22 uses).
- Installing Morte's component 22 afterwards still lets the player choose per NPC: choosing Morte turns these blocks off the same way it turns off this mod's familiar blocks. The new code is msfm/lib/rg_morte.tph; it runs only when Morte's component 10 or 20 is installed, and Morte's files are not changed.
- Polish and Russian: the 35 lines added since 1.7.0 (stone, hat, vendor journal, rename and Teleport without Error options) are translated; Russian component names that were still English are translated. The game's own terms are used (Завести приживалу, Przywołanie chowańca, Шляпа колдуна, Kapelusz czarodzieja and others). Written by Claude (AI); a native speaker should check them.
- README: Morte the Familiar in the crossmod list; Known issues updated (the +1 staff on EET was fixed in 1.7.5; the NPC familiar save problem now has its cause and a workaround).
- Tested on EET with Morte the Familiar 1.2.0 installed first: components 18 and 22 install, the five NPC scripts and the three BALDUR scripts get the new lines, Morte's component 22 answered "Morte" for every NPC turns the new blocks off (False() after their checks), and uninstall leaves the game files identical.
- Version string v1.7.9.

## v1.7.8 (maintenance 2026-12-18)
- Stone of teleportation (component 14): the stones now also refuse to work in every area that Teleport without Error marks BLOCK, NOFROM or PLANE (user decision 2026-12-18). Before, they checked only their own fixed list, so they worked inside other mods' closed-off areas and separate planes, for example Fishing for Trouble's Imradim and Calim Desert, where they skipped that mod's one-use portal home.
- The list is the mod's own copy, msfm/lib/rg_twe_noport.txt (281 single areas and 48 prefixes from Teleport without Error v24.4, the prefixes also written out as the 843 mod areas found in the local mod folders), so it works with or without Teleport without Error and in either install order. At install every area of the game that starts with a listed prefix is added too. The check is a block at the top of each stone creature's script (RGTLSOA.BCS, RGTLTOB.BCS) that sets the stone's refusal flag, so the stone says its usual line that it can't work here and vanishes, as in its own list.
- With component 31 (Teleport without Error's destination list) nothing changes: the stones use that mod's own checks.
- msfm_178_twe_list.py (work folder, not in the zip) rebuilds the list from Teleport without Error's lib/twe-extra-areas.txt; run it at each pass.
- Tested on BG2:EE and EET: component 14 installs without warnings, both stone scripts start with the new OR(1124) block (OR(1125) with a test area AAR999 added to override, which shows the install-time prefix check works), the old blocks follow unchanged, and uninstall leaves the game files identical.
- Version string v1.7.8.

## v1.7.7 (maintenance 2026-12-12)
- Parties of more than six (SadoEE's big party, which adds Player7-Player32): the stone of teleportation (component 14, dialogues RGTLSOA and RGTLTOB) moves party members 7 and up and shows them the teleport effect too, when More Style for Mages is installed after SadoEE (installed before it, SadoEE's own extender does the same). It uses the shared library es_big_party (es_big_party/es_big_party.tpa, the same code as in Dimension Gate, the Interplan and More Style for Mages): every action naming Player6 and none of Player1-5 that matches the mod's filter gets a copy for Player7 up to the highest PlayerN in OBJECT.IDS; copies already there (a second install, or SadoEE's own extender) are not made again; without a big party nothing changes.
- Tested on EET with SadoEE in both install orders: installs, copies, no doubled lines, uninstall leaves the game files identical.

## v1.7.6 (maintenance 2026-12-10)
- Fixed: the Wizard's Hat and Sagely Hat world graphic for every body except human men. The generated overlays for sizes M, N and S (WQMMH*, WQNMH*, WQSMH*) copied the human-male frame layout in the G1 file (standing, walking, ready, hit, death, sleep and the other non-attack poses), but those bodies have fewer frames per direction (for example 12 standing frames instead of 25). In game the hat was missing in some directions and poses (the combat-ready pose had no hat in most directions) and floated above the head in others (lying down, getting up).
- The M, N and S overlays are rebuilt for all 14 sequences (A1-A9, CA, G1, SA, SS, SX) with each size's own cycle layout, so every frame of all 9 stored directions (the engine mirrors the other 7) has a hat frame. Placement per frame comes from the game's own helmets of that size (the median of eight); in the G1 poses the human-male hat frame used is the one whose helmet frame matches best. Measured over every frame, the hat now sits on the head as closely as the original human hat does on human men.
- Corrected the size table in the notes: N is the human and half-orc female size, not a dwarf size; dwarves, gnomes and halflings use S, elves and half-elves M. The game's animation INI files (height_code_helmet) are the source. The paperdoll files from 1.7.4 already followed this and are unchanged.
- Checked: all player race and sex combinations (human, half-orc, elf, half-elf, dwarf, gnome, halfling, monks, Subraces' Kenku) have a hat in the world and on the paperdoll. Thief animations never draw headgear in the game world (equip_helmet=0 in the game's INI files), for vanilla helmets as well; not changed.
- Sentrizeal's Alternate Avatar Pack v1.6: its avatars replace body files under the game's own names (CEMW4, CEFW4, CEMB2, CEFB2, CHMB2, CHFB2, CHMB3, CHFB3) and keep the vanilla head positions, so the hat shows on them through the same size files. Nothing has to be installed for them and no file is shared with that mod. Previews of all eight are in msfm/docs/hat_previews.
- New preview sheets in msfm/docs/hat_previews: every race and sex (world, middle frame of every pose and attack, 9 directions, twice the size), the eight Sentrizeal avatars and one paperdoll sheet with all 15 paperdoll bodies. The 1.7.0 sheets (one of which drew human women with the wrong size) were removed.
- Version string v1.7.6.

## v1.7.5 (maintenance 2026-12-10)
- Fixed (EET, queue item 61): the BG1 Wizard's Staff +1 with 14 new colour sets (component 1) and the BG2 Staff of Wizardry +3 (component 2) used the same file names: the staff, its 14 colour versions (rgwsg01-07, rgwsh01-07), the 14 colour-picking spells and their table. On EET the component installed last replaced the other, so Thalantyr's +1 staff became the +3 staff (or the BG2 staff became +1).
- On EET the BG1 staff now has its own names: rgwbstaf, rgwbg01-07, rgwbh01-07, spells rgwbsg1-7 and rgwbsh1-7, table rgwbstaf.2da. Thalantyr and the other BG1 sellers stock rgwbstaf. On BG:EE the names stay as they were, so existing saves keep their staffs.
- The vendor journal and map-marker lists include rgwbstaf.
- The BG1 Wizard's Hat with Time Stop: component 29 (Sagely Hat) already replaces it in the BG1 and SoD stores; no change.
- Tested on EET: components 1 and 2 in both orders give the BG1 staffs enchantment 1 and the BG2 staffs enchantment 3, the colour spells create the right items, uninstall leaves the game identical.
- Version string v1.7.5.

## v1.7.4 (maintenance 2026-12-10)
- Wizard's Hat and Sagely Hat: the inventory paperdoll now shows the hat on every body size. The mod shipped only the human-sized paperdoll file (WPLMHINV), so elves, half-elves, dwarves, gnomes, halflings and Subraces' Kenku saw no hat in the inventory screen. New files WPMMHINV, WPNMHINV and WPSMHINV are made from the human one, moved and scaled by the median difference between the game's own helmet paperdolls (WPLH* against WPMH*, WPNH* and WPSH*). New tool _tools/bam_frame_shift.py made them.
- Subraces' Kenku (queue item 74): its world animation uses the elf male thief body (CEMT) with elf-sized helmet overlays, and its inventory paperdoll (Lava's L#KN1INV) has the same frame sizes and offsets as the elf's (CEMT1INV). So the hat shows on the Kenku through the elf-sized files: the world overlays from 1.7 (WQMMH*) and the new paperdoll file. A preview of the elf and Kenku paperdolls with the hat is in msfm/docs/hat_previews/paperdoll_elf_kenku.png.
- Kenku beak check: the Kenku's long beak shows with or without the hat. On the paperdoll the hat covers only the top of the head (as any helmet does) and none of the beak's 53 pixels; the beak hangs below the brim.
- Version string v1.7.4.

## v1.7.3 (maintenance 2026-12-10)
- Staff of Wizardry upgrades at Cespenar (component 2, BG2:EE and EET): the two staff lines (rgwsg and rgwsh) used the same ItemMaker numbers 40-116. The rgwsg hand-over blocks come first in BOTSMITH.BCS, so upgrading an rgwsh staff handed back the rgwsg upgrade. The rgwsg upgrades now use 4140-4216 and the rgwsh upgrades 4240-4316.
- The new numbers also end the clash with Kivan and Deheriana, which uses ItemMaker 87 for its own Cespenar recipe.
- Install test on EET: component 2 installs, all 154 recipes set and hand over their own number, uninstall leaves the game as before. Not played in game.

## v1.7.2 (maintenance 2026-12-08)
- Familiars for NPC Mages: an NPC mage now gets the familiar when casting the Find Familiar innate SPCL342 (BEASTMASTER_FIND_FAMILIAR, used by Tome and Blood and others) as well as the spell SPWI123; all 56 NPC scripts check both (OR).
- Customizable Familiars: new pack-return blocks for the eight familiars (msfm/bcs/rgfapack.baf, added to BALDUR.BCS, BALDUR25.BCS and BDBALDUR.BCS), so a familiar put in the pack comes back out when WTP Familiars has replaced the game's own blocks; without WTP the game's blocks run first and these do nothing.
- Explicit cast warnings: the Staff of Wizardry gems' on-hit spells RGWSSP3A-RGWSSP3J are no longer on the list (a weapon hit casts them, not the wielder); RGWSSP5H stays, as two gems also let the wielder use it.
- README: crossmod lines for Tome and Blood and WTP Familiars; a familiar can't conjure another familiar (MSFM familiars cast only their own RGFA spells).

## v1.7.1 (maintenance 2026-12-08)
- Customizable Familiars on EET: Find Familiar (SPWI123) and the Beast Master's Find Familiar (SPCL342) are deleted from override only when they are still EET's own versions (they summon K#FAMSUM); a version from another mod, such as WTP Familiars, is kept.
- Familiars for NPC Mages: the note "This spell may only be cast by the protagonist" in the Find Familiar spell, its scroll and the Beast Master innate is replaced by one saying the protagonist and any companion who can cast it can conjure a familiar, one each.

## v1.7.0 (maintenance 2026-12-06)
- Component numbers changed: vendor journal 30 → 9010, vendor markers 31 → 9011, rename familiar 32 → 30, Teleport without Error stones 33 → 31, instant teleport 34 → 32, ITEM SOURCE 35 → 9000 (standard numbers used across these maintenance releases). Components 0-29 are unchanged.
- The vendor journal and markers now install after every other component except ITEM SOURCE, so they see all of this mod's store changes.
- Fewer replaced files: the white abishai (MABW*) and red dragon (MABRG1/2) sprites are copied only when the game lacks them; BGEE with SoD and EET already have identical copies.
- README.md lists the base-game files still replaced (familiar creatures, staff and headgear inventory pictures, the resized skull) and why, plus every mod this one works with.
- Familiar, staff, hat and stone spells are put on the explicit cast warning list (Tweaks Anthology 3410-3412 or the late mod Explicit Cast Warnings for Mod Spells); new file msfm/lib/ecw_lib.tpa.
- Packaged as a WeiDU-ready installer: setup-msfm.exe (WeiDU v251), README.md, CHANGELOG.md and TESTING.txt at the top of the zip.
- Stones of Teleportation: blocked in the Throne of Bhaal, Crucible's Gehenna, the Black Pits I and II, the SoA and EET tutorial areas, The Longer Road's Abyss and Elysium, the Forest of Tethyr before the Pocket Plane, Saradush before the siege and the Pocket Plane during a challenge (one area list shared with Teleport without Error and Dimension Gate).
- The Amn stone no longer works in Suldanessellar or the elven camp, so its last charge can't strand the party outside that region.
- New component 31: Stones of Teleportation use Teleport without Error's destination list (BG1, SoD and mod areas on EET from that mod's version 19).
- New component 32: the stones' own teleport happens at once (no waits or visual effects).
- New component 25: stones of teleportation without charges.
- New component 26: unlimited Find Familiar scrolls at Winthrop's Candlekeep Inn (BGEE, EET).
- New components 27 and 28: who can wear the Wizard's Hat (anyone, or Bards, Mages and Sorcerers); the hat is now drawn on every body size (generated overlays for elves, dwarves, gnomes and halflings).
- New component 29: the BG1 and SoD Wizard's Hat becomes the Sagely Hat (immunity to Entangle, Grease, Hold, Slow and Web instead of Time Stop).
- New component 30: rename your familiar in game through a text box, kept in saves (needs EEex; checks for M___EEex.lua).
- New component 9010: journal entry listing this mod's items for sale, built from the installed stores.
- New component 9011: green map markers on the stores that sell this mod's items.
- New component 9000: "ITEM SOURCE: More Style for Mages" at the end of the descriptions of this mod's items.
- Fixed: Familiars for NPC Mages on EET gave a familiar to Edwin only; all BG1, SoD, SoA and ToB NPC mages now get theirs (Imoen and Neera BG1 copies, SoD copies for six mages).
- Fixed: Edwin's SoD familiar pointed at his BG1 familiar's script and dialog.
- Fixed: component 22 now also gives SoA and ToB familiars to BG1 mages that other mods bring into BG2 (BaeBG2, Continuous_End and similar), found at install time.
- Fixed: the stone descriptions now say that only visited areas can be chosen; the shared opening line no longer shows Amn for the Tethyr stone.
- Fixed: spelling and grammar in the English and Czech text (groundhog, staff descriptions, Safana's familiar, both stones).
- Removed the author's leftover WeiDU backup folder (msfm/backup) from the download.
- Updated setup-msfm.exe to WeiDU v251.00.
