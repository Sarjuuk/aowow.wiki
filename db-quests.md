# quests

**Table purpose:** Quest game-data records and objective/reward data.

## Rebuild

- **Setup script:** [quests.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/quests.ss.php). **Command:** `php aowow --sql=quests`.
- **Setup script:** [questsstartend.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/questsstartend.ss.php). **Command:** `php aowow --sql=quests_startend`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `mediumint(8) unsigned` | No | `0` |
| [`questType`](#questtype) | `tinyint(3) unsigned` | No | `2` |
| [`level`](#level) | `smallint(6)` | No | `1` |
| [`minLevel`](#minlevel) | `tinyint(3) unsigned` | No | `0` |
| [`maxLevel`](#maxlevel) | `tinyint(3) unsigned` | No | `0` |
| [`questSortId`](#questsortid) | `smallint(6)` | No | `0` |
| [`questSortIdBak`](#questsortidbak) | `smallint(6)` | No | `0` |
| [`questInfoId`](#questinfoid) | `smallint(5) unsigned` | No | `0` |
| [`suggestedPlayers`](#suggestedplayers) | `tinyint(3) unsigned` | No | `0` |
| [`timeLimit`](#timelimit) | `int(10) unsigned` | No | `0` |
| [`eventId`](#eventid) | `smallint(5) unsigned` | No | `0` |
| [`prevQuestId`](#prevquestid) | `mediumint(9)` | No | `0` |
| [`nextQuestId`](#nextquestid) | `mediumint(9)` | No | `0` |
| [`breadcrumbForQuestId`](#breadcrumbforquestid) | `mediumint(9)` | No | `0` |
| [`exclusiveGroup`](#exclusivegroup) | `mediumint(9)` | No | `0` |
| [`nextQuestIdChain`](#nextquestidchain) | `mediumint(8) unsigned` | No | `0` |
| [`flags`](#flags) | `int(10) unsigned` | No | `0` |
| [`specialFlags`](#specialflags) | `tinyint(3) unsigned` | No | `0` |
| [`cuFlags`](#cuflags) | `int(10) unsigned` | No | `0` |
| [`reqClassMask`](#reqclassmask) | `smallint(5) unsigned` | No | `0` |
| [`reqRaceMask`](#reqracemask) | `smallint(5) unsigned` | No | `0` |
| [`reqSkillId`](#reqskillid) | `smallint(5) unsigned` | No | `0` |
| [`reqSkillPoints`](#reqskillpoints) | `smallint(5) unsigned` | No | `0` |
| [`reqFactionId1`](#reqfactionid1-2) | `smallint(5) unsigned` | No | `0` |
| [`reqFactionId2`](#reqfactionid1-2) | `smallint(5) unsigned` | No | `0` |
| [`reqFactionValue1`](#reqfactionvalue1-2) | `mediumint(9)` | No | `0` |
| [`reqFactionValue2`](#reqfactionvalue1-2) | `mediumint(9)` | No | `0` |
| [`reqMinRepFaction`](#reqminrepfaction) | `smallint(5) unsigned` | No | `0` |
| [`reqMaxRepFaction`](#reqmaxrepfaction) | `smallint(5) unsigned` | No | `0` |
| [`reqMinRepValue`](#reqminrepvalue) | `mediumint(9)` | No | `0` |
| [`reqMaxRepValue`](#reqmaxrepvalue) | `mediumint(9)` | No | `0` |
| [`reqPlayerKills`](#reqplayerkills) | `tinyint(3) unsigned` | No | `0` |
| [`sourceItemId`](#sourceitemid) | `mediumint(8) unsigned` | No | `0` |
| [`sourceItemCount`](#sourceitemcount) | `tinyint(3) unsigned` | No | `0` |
| [`sourceSpellId`](#sourcespellid) | `mediumint(8) unsigned` | No | `0` |
| [`rewardXPId`](#rewardxpid) | `tinyint(3) unsigned` | No | `0` |
| [`rewardXP`](#rewardxp) | `mediumint(8) unsigned` | No | `0` |
| [`rewardOrReqMoney`](#rewardorreqmoney) | `int(11)` | No | `0` |
| [`rewardMoneyMaxLevel`](#rewardmoneymaxlevel) | `int(10) unsigned` | No | `0` |
| [`rewardSpell`](#rewardspell) | `mediumint(8) unsigned` | No | `0` |
| [`rewardSpellCast`](#rewardspellcast) | `int(11)` | No | `0` |
| [`rewardHonorPoints`](#rewardhonorpoints) | `int(11)` | No | `0` |
| [`rewardMailTemplateId`](#rewardmailtemplateid) | `mediumint(8) unsigned` | No | `0` |
| [`rewardMailDelay`](#rewardmaildelay) | `int(10) unsigned` | No | `0` |
| [`rewardTitleId`](#rewardtitleid) | `tinyint(3) unsigned` | No | `0` |
| [`rewardTalents`](#rewardtalents) | `tinyint(3) unsigned` | No | `0` |
| [`rewardArenaPoints`](#rewardarenapoints) | `smallint(6)` | No | `0` |
| [`rewardItemId1`](#rewarditemid1-4) | `mediumint(8) unsigned` | No | `0` |
| [`rewardItemId2`](#rewarditemid1-4) | `mediumint(8) unsigned` | No | `0` |
| [`rewardItemId3`](#rewarditemid1-4) | `mediumint(8) unsigned` | No | `0` |
| [`rewardItemId4`](#rewarditemid1-4) | `mediumint(8) unsigned` | No | `0` |
| [`rewardItemCount1`](#rewarditemcount1-4) | `smallint(5) unsigned` | No | `0` |
| [`rewardItemCount2`](#rewarditemcount1-4) | `smallint(5) unsigned` | No | `0` |
| [`rewardItemCount3`](#rewarditemcount1-4) | `smallint(5) unsigned` | No | `0` |
| [`rewardItemCount4`](#rewarditemcount1-4) | `smallint(5) unsigned` | No | `0` |
| [`rewardChoiceItemId1`](#rewardchoiceitemid1-6) | `mediumint(8) unsigned` | No | `0` |
| [`rewardChoiceItemId2`](#rewardchoiceitemid1-6) | `mediumint(8) unsigned` | No | `0` |
| [`rewardChoiceItemId3`](#rewardchoiceitemid1-6) | `mediumint(8) unsigned` | No | `0` |
| [`rewardChoiceItemId4`](#rewardchoiceitemid1-6) | `mediumint(8) unsigned` | No | `0` |
| [`rewardChoiceItemId5`](#rewardchoiceitemid1-6) | `mediumint(8) unsigned` | No | `0` |
| [`rewardChoiceItemId6`](#rewardchoiceitemid1-6) | `mediumint(8) unsigned` | No | `0` |
| [`rewardChoiceItemCount1`](#rewardchoiceitemcount1-6) | `smallint(5) unsigned` | No | `0` |
| [`rewardChoiceItemCount2`](#rewardchoiceitemcount1-6) | `smallint(5) unsigned` | No | `0` |
| [`rewardChoiceItemCount3`](#rewardchoiceitemcount1-6) | `smallint(5) unsigned` | No | `0` |
| [`rewardChoiceItemCount4`](#rewardchoiceitemcount1-6) | `smallint(5) unsigned` | No | `0` |
| [`rewardChoiceItemCount5`](#rewardchoiceitemcount1-6) | `smallint(5) unsigned` | No | `0` |
| [`rewardChoiceItemCount6`](#rewardchoiceitemcount1-6) | `smallint(5) unsigned` | No | `0` |
| [`rewardFactionId1`](#rewardfactionid1-5) | `smallint(5) unsigned` | No | `0` |
| [`rewardFactionId2`](#rewardfactionid1-5) | `smallint(5) unsigned` | No | `0` |
| [`rewardFactionId3`](#rewardfactionid1-5) | `smallint(5) unsigned` | No | `0` |
| [`rewardFactionId4`](#rewardfactionid1-5) | `smallint(5) unsigned` | No | `0` |
| [`rewardFactionId5`](#rewardfactionid1-5) | `smallint(5) unsigned` | No | `0` |
| [`rewardFactionValue1`](#rewardfactionvalue1-5) | `mediumint(9)` | No | `0` |
| [`rewardFactionValue2`](#rewardfactionvalue1-5) | `mediumint(9)` | No | `0` |
| [`rewardFactionValue3`](#rewardfactionvalue1-5) | `mediumint(9)` | No | `0` |
| [`rewardFactionValue4`](#rewardfactionvalue1-5) | `mediumint(9)` | No | `0` |
| [`rewardFactionValue5`](#rewardfactionvalue1-5) | `mediumint(9)` | No | `0` |
| [`name_loc0`](#name_locn) | `varchar(100)` | Yes | `NULL` |
| [`name_loc2`](#name_locn) | `varchar(100)` | Yes | `NULL` |
| [`name_loc3`](#name_locn) | `varchar(100)` | Yes | `NULL` |
| [`name_loc4`](#name_locn) | `varchar(100)` | Yes | `NULL` |
| [`name_loc6`](#name_locn) | `varchar(100)` | Yes | `NULL` |
| [`name_loc8`](#name_locn) | `varchar(100)` | Yes | `NULL` |
| [`objectives_loc0`](#objectives_locn) | `text` | Yes | `NULL` |
| [`objectives_loc2`](#objectives_locn) | `text` | Yes | `NULL` |
| [`objectives_loc3`](#objectives_locn) | `text` | Yes | `NULL` |
| [`objectives_loc4`](#objectives_locn) | `text` | Yes | `NULL` |
| [`objectives_loc6`](#objectives_locn) | `text` | Yes | `NULL` |
| [`objectives_loc8`](#objectives_locn) | `text` | Yes | `NULL` |
| [`details_loc0`](#details_locn) | `text` | Yes | `NULL` |
| [`details_loc2`](#details_locn) | `text` | Yes | `NULL` |
| [`details_loc3`](#details_locn) | `text` | Yes | `NULL` |
| [`details_loc4`](#details_locn) | `text` | Yes | `NULL` |
| [`details_loc6`](#details_locn) | `text` | Yes | `NULL` |
| [`details_loc8`](#details_locn) | `text` | Yes | `NULL` |
| [`end_loc0`](#end_locn) | `text` | Yes | `NULL` |
| [`end_loc2`](#end_locn) | `text` | Yes | `NULL` |
| [`end_loc3`](#end_locn) | `text` | Yes | `NULL` |
| [`end_loc4`](#end_locn) | `text` | Yes | `NULL` |
| [`end_loc6`](#end_locn) | `text` | Yes | `NULL` |
| [`end_loc8`](#end_locn) | `text` | Yes | `NULL` |
| [`offerReward_loc0`](#offerreward_locn) | `text` | Yes | `NULL` |
| [`offerReward_loc2`](#offerreward_locn) | `text` | Yes | `NULL` |
| [`offerReward_loc3`](#offerreward_locn) | `text` | Yes | `NULL` |
| [`offerReward_loc4`](#offerreward_locn) | `text` | Yes | `NULL` |
| [`offerReward_loc6`](#offerreward_locn) | `text` | Yes | `NULL` |
| [`offerReward_loc8`](#offerreward_locn) | `text` | Yes | `NULL` |
| [`requestItems_loc0`](#requestitems_locn) | `text` | Yes | `NULL` |
| [`requestItems_loc2`](#requestitems_locn) | `text` | Yes | `NULL` |
| [`requestItems_loc3`](#requestitems_locn) | `text` | Yes | `NULL` |
| [`requestItems_loc4`](#requestitems_locn) | `text` | Yes | `NULL` |
| [`requestItems_loc6`](#requestitems_locn) | `text` | Yes | `NULL` |
| [`requestItems_loc8`](#requestitems_locn) | `text` | Yes | `NULL` |
| [`completed_loc0`](#completed_locn) | `text` | Yes | `NULL` |
| [`completed_loc2`](#completed_locn) | `text` | Yes | `NULL` |
| [`completed_loc3`](#completed_locn) | `text` | Yes | `NULL` |
| [`completed_loc4`](#completed_locn) | `text` | Yes | `NULL` |
| [`completed_loc6`](#completed_locn) | `text` | Yes | `NULL` |
| [`completed_loc8`](#completed_locn) | `text` | Yes | `NULL` |
| [`reqNpcOrGo1`](#reqnpcorgo1-4) | `mediumint(9)` | No | `0` |
| [`reqNpcOrGo2`](#reqnpcorgo1-4) | `mediumint(9)` | No | `0` |
| [`reqNpcOrGo3`](#reqnpcorgo1-4) | `mediumint(9)` | No | `0` |
| [`reqNpcOrGo4`](#reqnpcorgo1-4) | `mediumint(9)` | No | `0` |
| [`reqNpcOrGoCount1`](#reqnpcorgocount1-4) | `smallint(5) unsigned` | No | `0` |
| [`reqNpcOrGoCount2`](#reqnpcorgocount1-4) | `smallint(5) unsigned` | No | `0` |
| [`reqNpcOrGoCount3`](#reqnpcorgocount1-4) | `smallint(5) unsigned` | No | `0` |
| [`reqNpcOrGoCount4`](#reqnpcorgocount1-4) | `smallint(5) unsigned` | No | `0` |
| [`reqSourceItemId1`](#reqsourceitemid1-4) | `mediumint(8) unsigned` | No | `0` |
| [`reqSourceItemId2`](#reqsourceitemid1-4) | `mediumint(8) unsigned` | No | `0` |
| [`reqSourceItemId3`](#reqsourceitemid1-4) | `mediumint(8) unsigned` | No | `0` |
| [`reqSourceItemId4`](#reqsourceitemid1-4) | `mediumint(8) unsigned` | No | `0` |
| [`reqSourceItemCount1`](#reqsourceitemcount1-4) | `smallint(5) unsigned` | No | `0` |
| [`reqSourceItemCount2`](#reqsourceitemcount1-4) | `smallint(5) unsigned` | No | `0` |
| [`reqSourceItemCount3`](#reqsourceitemcount1-4) | `smallint(5) unsigned` | No | `0` |
| [`reqSourceItemCount4`](#reqsourceitemcount1-4) | `smallint(5) unsigned` | No | `0` |
| [`reqItemId1`](#reqitemid1-6) | `mediumint(8) unsigned` | No | `0` |
| [`reqItemId2`](#reqitemid1-6) | `mediumint(8) unsigned` | No | `0` |
| [`reqItemId3`](#reqitemid1-6) | `mediumint(8) unsigned` | No | `0` |
| [`reqItemId4`](#reqitemid1-6) | `mediumint(8) unsigned` | No | `0` |
| [`reqItemId5`](#reqitemid1-6) | `mediumint(8) unsigned` | No | `0` |
| [`reqItemId6`](#reqitemid1-6) | `mediumint(8) unsigned` | No | `0` |
| [`reqItemCount1`](#reqitemcount1-6) | `smallint(5) unsigned` | No | `0` |
| [`reqItemCount2`](#reqitemcount1-6) | `smallint(5) unsigned` | No | `0` |
| [`reqItemCount3`](#reqitemcount1-6) | `smallint(5) unsigned` | No | `0` |
| [`reqItemCount4`](#reqitemcount1-6) | `smallint(5) unsigned` | No | `0` |
| [`reqItemCount5`](#reqitemcount1-6) | `smallint(5) unsigned` | No | `0` |
| [`reqItemCount6`](#reqitemcount1-6) | `smallint(5) unsigned` | No | `0` |
| [`objectiveText1_loc0`](#objectivetextn_locm) | `text` | Yes | `NULL` |
| [`objectiveText1_loc2`](#objectivetextn_locm) | `text` | Yes | `NULL` |
| [`objectiveText1_loc3`](#objectivetextn_locm) | `text` | Yes | `NULL` |
| [`objectiveText1_loc4`](#objectivetextn_locm) | `text` | Yes | `NULL` |
| [`objectiveText1_loc6`](#objectivetextn_locm) | `text` | Yes | `NULL` |
| [`objectiveText1_loc8`](#objectivetextn_locm) | `text` | Yes | `NULL` |
| [`objectiveText2_loc0`](#objectivetextn_locm) | `text` | Yes | `NULL` |
| [`objectiveText2_loc2`](#objectivetextn_locm) | `text` | Yes | `NULL` |
| [`objectiveText2_loc3`](#objectivetextn_locm) | `text` | Yes | `NULL` |
| [`objectiveText2_loc4`](#objectivetextn_locm) | `text` | Yes | `NULL` |
| [`objectiveText2_loc6`](#objectivetextn_locm) | `text` | Yes | `NULL` |
| [`objectiveText2_loc8`](#objectivetextn_locm) | `text` | Yes | `NULL` |
| [`objectiveText3_loc0`](#objectivetextn_locm) | `text` | Yes | `NULL` |
| [`objectiveText3_loc2`](#objectivetextn_locm) | `text` | Yes | `NULL` |
| [`objectiveText3_loc3`](#objectivetextn_locm) | `text` | Yes | `NULL` |
| [`objectiveText3_loc4`](#objectivetextn_locm) | `text` | Yes | `NULL` |
| [`objectiveText3_loc6`](#objectivetextn_locm) | `text` | Yes | `NULL` |
| [`objectiveText3_loc8`](#objectivetextn_locm) | `text` | Yes | `NULL` |
| [`objectiveText4_loc0`](#objectivetextn_locm) | `text` | Yes | `NULL` |
| [`objectiveText4_loc2`](#objectivetextn_locm) | `text` | Yes | `NULL` |
| [`objectiveText4_loc3`](#objectivetextn_locm) | `text` | Yes | `NULL` |
| [`objectiveText4_loc4`](#objectivetextn_locm) | `text` | Yes | `NULL` |
| [`objectiveText4_loc6`](#objectivetextn_locm) | `text` | Yes | `NULL` |
| [`objectiveText4_loc8`](#objectivetextn_locm) | `text` | Yes | `NULL` |

## Description

### id

The row identifier for this record.

<br>

### questType

The quest type value stored for this record.

<br>

### level

The level for this record.

<br>

### minLevel

The minimum level allowed for this record.

<br>

### maxLevel

The maximum level allowed for this record.

<br>

### questSortId

Identifier for the associated quest sort record.

<br>

### questSortIdBak

The quest sort id bak value stored for this record.

<br>

### questInfoId

Identifier for the associated quest info record.

<br>

### suggestedPlayers

The suggested players value stored for this record.

<br>

### timeLimit

The time limit value stored for this record.

<br>

### eventId

Identifier for the associated event record.

<br>

### prevQuestId

Identifier for the associated prev quest record. References [quests.id](db-quests#id).

<br>

### nextQuestId

Identifier for the associated next quest record. References [quests.id](db-quests#id).

<br>

### breadcrumbForQuestId

Identifier for the associated breadcrumb for quest record. References [quests.id](db-quests#id).

<br>

### exclusiveGroup

The exclusive group value stored for this record.

<br>

### nextQuestIdChain

The next quest id chain value stored for this record. References [quests.id](db-quests#id).

<br>

### flags

The bit flags for this record.

<br>

### specialFlags

Bit flags controlling special; interpretation depends on the consuming game-data field.

<br>

### cuFlags

see defines.php for flags

<br>

### reqClassMask

Bit flags controlling req class; interpretation depends on the consuming game-data field.

<br>

### reqRaceMask

Bit flags controlling req race; interpretation depends on the consuming game-data field.

<br>

### reqSkillId

Identifier for the associated req skill record.

<br>

### reqSkillPoints

The req skill points value stored for this record.

<br>

### reqFactionId[1-2]

These fields store the indexed req faction id values for indices 1 through 2. References [factions.id](db-factions#id).

<br>

### reqFactionValue[1-2]

These fields store the indexed req faction value values for indices 1 through 2.

<br>

### reqMinRepFaction

The req min rep faction value stored for this record.

<br>

### reqMaxRepFaction

The req max rep faction value stored for this record.

<br>

### reqMinRepValue

The req min rep value value stored for this record.

<br>

### reqMaxRepValue

The req max rep value value stored for this record.

<br>

### reqPlayerKills

The req player kills value stored for this record.

<br>

### sourceItemId

Identifier for the associated source item record. References [items.id](db-items#id).

<br>

### sourceItemCount

The source item count value stored for this record.

<br>

### sourceSpellId

Identifier for the associated source spell record. References [spell.id](db-spell#id).

<br>

### rewardXPId

The reward xpid value stored for this record.

<br>

### rewardXP

The reward xp value stored for this record.

<br>

### rewardOrReqMoney

The reward or req money value stored for this record.

<br>

### rewardMoneyMaxLevel

The reward money max level value stored for this record.

<br>

### rewardSpell

The reward spell value stored for this record.

<br>

### rewardSpellCast

The reward spell cast value stored for this record.

<br>

### rewardHonorPoints

The reward honor points value stored for this record.

<br>

### rewardMailTemplateId

Identifier for the associated reward mail template record.

<br>

### rewardMailDelay

The reward mail delay value stored for this record.

<br>

### rewardTitleId

Identifier for the associated reward title record. References [titles.id](db-titles#id).

<br>

### rewardTalents

The reward talents value stored for this record.

<br>

### rewardArenaPoints

The reward arena points value stored for this record.

<br>

### rewardItemId[1-4]

These fields store the indexed reward item id values for indices 1 through 4. References [items.id](db-items#id).

<br>

### rewardItemCount[1-4]

These fields store the indexed reward item count values for indices 1 through 4.

<br>

### rewardChoiceItemId[1-6]

These fields store the indexed reward choice item id values for indices 1 through 6. References [items.id](db-items#id).

<br>

### rewardChoiceItemCount[1-6]

These fields store the indexed reward choice item count values for indices 1 through 6.

<br>

### rewardFactionId[1-5]

faction id from Faction.dbc in this case. This meaning applies to indices 1 through 5. References [factions.id](db-factions#id).

<br>

### rewardFactionValue[1-5]

These fields store the indexed reward faction value values for indices 1 through 5.

<br>

### name_locN
<br>

### objectives_locN
<br>

### details_locN
<br>

### end_locN
<br>

### offerReward_locN
<br>

### requestItems_locN
<br>

### completed_locN

Fields store localized values for their corresponding base fields. The numeric suffix identifies the locale:

| Locale ID | Locale code |
|:-:|:-:|
| 0 | `enUS` |
| 2 | `frFR` |
| 3 | `deDE` |
| 4 | `zhCN` |
| 6 | `esES` |
| 8 | `ruRU` |

<br>

### reqNpcOrGo[1-4]

These fields store the indexed req npc or go values for indices 1 through 4.

<br>

### reqNpcOrGoCount[1-4]

These fields store the indexed req npc or go count values for indices 1 through 4.

<br>

### reqSourceItemId[1-4]

These fields store the indexed req source item id values for indices 1 through 4. References [items.id](db-items#id).

<br>

### reqSourceItemCount[1-4]

These fields store the indexed req source item count values for indices 1 through 4.

<br>

### reqItemId[1-6]

These fields store the indexed req item id values for indices 1 through 6. References [items.id](db-items#id).

<br>

### reqItemCount[1-6]

These fields store the indexed req item count values for indices 1 through 6.

<br>

### objectiveTextN_locM

Fields store localized values for their corresponding base fields. The numeric suffix identifies the locale:

| Locale ID | Locale code |
|:-:|:-:|
| 0 | `enUS` |
| 2 | `frFR` |
| 3 | `deDE` |
| 4 | `zhCN` |
| 6 | `esES` |
| 8 | `ruRU` |

## Indexes

- **PRIMARY KEY:** `id`
- **idx_name0 (KEY):** `name_loc0`
- **idx_name2 (KEY):** `name_loc2`
- **idx_name3 (KEY):** `name_loc3`
- **idx_name4 (KEY):** `name_loc4`
- **idx_name6 (KEY):** `name_loc6`
- **idx_name8 (KEY):** `name_loc8`
- **idx_sourcespell (KEY):** `sourceSpellId`
- **idx_rewardspell (KEY):** `rewardSpell`
- **idx_rewardcastspell (KEY):** `rewardSpellCast`
- **idx_classmask (KEY):** `reqRaceMask`
- **idx_racemask (KEY):** `reqClassMask`
- **idx_questsort (KEY):** `questSortId`
- **idx_rewarditem1 (KEY):** `rewardChoiceItemId1`
- **idx_rewarditem2 (KEY):** `rewardChoiceItemId2`
- **idx_rewarditem3 (KEY):** `rewardChoiceItemId3`
- **idx_rewarditem4 (KEY):** `rewardChoiceItemId4`
- **idx_rewarditem5 (KEY):** `rewardChoiceItemId5`
- **idx_rewarditem6 (KEY):** `rewardChoiceItemId6`
- **idx_rewardfaction1 (KEY):** `rewardFactionId1`
- **idx_rewardfaction2 (KEY):** `rewardFactionId2`
- **idx_rewardfaction3 (KEY):** `rewardFactionId3`
- **idx_rewardfaction4 (KEY):** `rewardFactionId4`
- **idx_rewardfaction5 (KEY):** `rewardFactionId5`
- **idx_choiceitem1 (KEY):** `rewardItemId1`
- **idx_choiceitem2 (KEY):** `rewardItemId2`
- **idx_choiceitem3 (KEY):** `rewardItemId3`
- **idx_choiceitem4 (KEY):** `rewardItemId4`
- **idx_requirement1 (KEY):** `reqNpcOrGo1`
- **idx_requirement2 (KEY):** `reqNpcOrGo2`
- **idx_requirement3 (KEY):** `reqNpcOrGo3`
- **idx_requirement4 (KEY):** `reqNpcOrGo4`
- **idx_event (KEY):** `eventId`
- **idx_reqitem1 (KEY):** `reqItemId1`
- **idx_reqitem2 (KEY):** `reqItemId2`
- **idx_reqitem3 (KEY):** `reqItemId3`
- **idx_reqitem4 (KEY):** `reqItemId4`
- **idx_reqitem5 (KEY):** `reqItemId5`
- **idx_reqitem6 (KEY):** `reqItemId6`
- **idx_sourceitem (KEY):** `sourceItemId`
- **idx_reqsourceitem1 (KEY):** `reqSourceItemId1`
- **idx_reqsourceitem2 (KEY):** `reqSourceItemId2`
- **idx_reqsourceitem3 (KEY):** `reqSourceItemId3`
- **idx_reqsourceitem4 (KEY):** `reqSourceItemId4`
- **idx_breadcrumb (KEY):** `breadcrumbForQuestId`
- **idx_nextQuest (KEY):** `nextQuestId`
- **idx_prevQuest (KEY):** `prevQuestId`
- **idx_exclusiveGroup (KEY):** `exclusiveGroup`
- **idx_nextChain (KEY):** `nextQuestIdChain`

---

[Database table index](database)
