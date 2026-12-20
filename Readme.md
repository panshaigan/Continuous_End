# Continuous End

[![Release](https://img.shields.io/github/v/release/11jo/Continuous_End?include_prereleases&color=41788a)](https://github.com/11jo/Continuous_End/releases)
[![Published](https://img.shields.io/github/release-date-pre/11jo/Continuous_End?display_date=published_at&label=published&color=014a69)](https://github.com/11jo/Continuous_End/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/11jo/Continuous_End/total?color=41788a)](https://github.com/11jo/Continuous_End/releases)

[![Language](https://img.shields.io/badge/language-english-014a69)](https://github.com/11jo/Continuous_End/releases)
[![Games](https://img.shields.io/badge/games-EET-41788a)](https://github.com/11jo/Continuous_End/releases)

<!--

![Visitors](https://api.visitorbadge.io/api/visitors?path=https%3A%2F%2Fgithub.com%2F11jo%2FContinuous_End&countColor=41788a&style=flat)

[![Platform](https://img.shields.io/badge/platform-Windows%20%a0%20macOS%20%a0%20Linux%20%a0%20Project%20Infinity-014a69)](https://github.com/11jo/Continuous_End/releases)
-->

**Author** : ****


## Overwiew :
----------------

This mod will apply changes in game, in order to make several NPCs continuous without having to make any modifications to the original mods.


Mod included : Alora bg2, Ajantis bg2, Baeloth BG2, Branwen bg2, Coran bg2, Dynaheir for BG2EE, Faldorn for BG2EE, Isra bg2, Khalid for BG2EE, Kivan bg2, M'Khiin BG2, Region of Terror NPCs, Shar-Teel for BG2EE, SkitiaNPCs, The Return of Xzar and Montaron, Tiax bg2, Xan bg2, Yeslick bg2.

The first time a supported companion is in the party in each BG2 campaign, they catch up to 90% of the protagonist's XP, rounded down. The minimum is 161,000 XP in Shadows of Amn and 2,500,000 XP in Throne of Bhaal. This also covers companions who stay in the party when ToB starts. Existing XP is never reduced. Allow a few seconds for the awards to finish, then level up manually. Dismissing and recruiting the companion again in the same campaign gives no further bonus.

[Potential Mod list](https://github.com/11jo/Continuous_End/blob/main/Continuous_End/NPC_BG1_BG2.txt)

## Instruction :
----------------

The mod need to be installed :

- *After* any NPC mods intended to be continuous.
- *After* any crossmod contents related to these NPCs.
- *Before* EET_End.

The best install order is right before EET_End.

### M'Khiin BG2 Nightly on EET

The Nightly installer only accepts BG2EE and places the encounter scripts under its optional portrait. For EET, extract the mod so that `mkhiinbg2/setup-mkhiinbg2.tp2` is in the game folder. Install Baeloth BG2 first if you want the crossmod banters.

1. Select Continuous_End component **119** to install the English Nightly with the default portrait, encounter scripts, epilogues and, when Baeloth BG2 is installed, their crossmod dialogue. Skip 119 if you already installed M'Khiin BG2 separately.
2. Select **0** for all supported companions or **19** for M'Khiin alone.
3. Run EET_End.



## Components :
----------------

- Main Component : Make all npcs below continuous, if their mods are already installed.

	- Alora bg2 Component : Install only Continuous Alora.

	- Ajantis bg2 Component : Install only Continuous Ajantis. Becomes a Cavalier in BG2

	- Branwen bg2 Component : Install only Continuous Branwen.

	- Coran bg2 Component : Install only Continuous Coran.

	- Isra bg2 Component : Install only Continuous Isra.

	- Khalid for BG2EE (component 12) reuses the living BG1 companion in Irenicus's dungeon. The choice between Khalid and Jaheira remains unchanged.
	- Dynaheir for BG2EE (component 13) brings back the living BG1 companion if Minsc frees her in Irenicus's dungeon. Minsc and Dynaheir remain mutually exclusive in ToB.

	- The Return of Xzar and Montaron (component 14) reuses each living former companion independently during the resurrection ritual. Both must be alive in the BG1 save. Never-recruited companions use Lava's original creatures.

	- Faldorn for BG2EE (component 15) automatically detects Lava's optional Faldorn for Siege of Dragonspear. Install both before Continuous_End for continuity through BG1, SoD, SoA and ToB. A living companion recruited in BG1 or SoD returns in the Druid Grove. If she died, the messenger quest does not start. SoD keeps its own recruitment XP rules.

	- Shar-Teel for BG2EE (component 16) automatically detects Elminster's optional Shar-Teel NPC for SoD. Install the SoD mod first, then Lava's BG2EE mod, then Continuous_End. A living BG1 recruit returns in the SoD prison. If recruited in either campaign and still alive, she returns in Bodhi's lair on either faction path. SoD keeps its recruitment XP tiers without lowering existing XP. Angelo's restrictions, the Shadow Thieves duel and Lava's faction kits for unkitted fighters still apply.
	- SkitiaNPCs (component 17) connects Emily, Helga, Kale, Recorder and Vienxay individually. Install any of their BG1 mods and SkitiaNPCs before Continuous_End, then run EET_End. A living former recruit returns at the normal SoA encounter with their existing class, kit and progression. BG2 kit options apply to newly created companions. Isaac is outside this component.
	- Baeloth BG2 (component 18) brings a living BG1 or SoD recruit back at the Copper Coronet with his spell choices, kit and progression. The Coronet encounter still follows Hendak's plot. A never-recruited Baeloth uses the BG2 mod's creature. The Fate Spirit recalls the saved SoA actor in a continuing game and summons a fresh Baeloth when starting in ToB.

	- M'Khiin BG2 (component 19) brings a living SoD recruit to the Temple District sewers with her saved progression and equipment. A first meeting uses the BG2 creature. The Fate Spirit recalls a living SoA recruit or creates a new M'Khiin for a direct ToB start.

	- Kivan bg2 Component : Install only Continuous Kivan.

	- Region of Terror bg2 Component : Install only Continuous Region of Terror NPCs.

	- Tiax bg2 Component : Install only Continuous Tiax.

	- Xan bg2 Component : Install only Continuous Xan.

	- Yeslick bg2 Component : Install only Continuous Yeslick.

- Continuous Kit for EET : Enable the kit planned for the BG2 creature in BG1 (If any)

	- Swashbuckler kit for Alora.

	- Feralan kit for Kivan in BG1 (**Unfinished Buisness component 23 need to be installed**).

	- Region of Terror bg2 Component : Install only Continuous Region of Terror NPCs.
		- Artemis Entreri : Assassin
		- Jarlaxe : Swashbuckler
		- Bruenor :  Wizardslayer
		- Catti-Brie : Feralan (**Unfinished Buisness component 23 need to be installed**)
		- Wulfgar : Barbarian

	- Alaghor of Clangeddin kit for Yeslick.



## Installation / Uninstallation :
---------------------------------

Extract archive contents into your game directory
Run Setup-Continuous_End.exe
Follow the prompt


## Credits / Remerciements :
---------------------------------

## Version History :
--------------------

v1.0 :
- Alora bg2
- Ajantis bg2
- Branwen bg2
- Coran bg2
- Isra bg2
- Kivan bg2
- Tiax bg2
- Xan bg2
- Yeslick bg2

v1.1 :
- First release

v1.2 :
- Remove Walahnan

v1.3 :
- Region of Terror / Drizzt Saga npcs
- BG2 NPC Kit for BG1 NPC
