> [Wiki](Home) ▸ Patch-notes
## Table of Content
- [Pre-release](Patch-notes#pr-release)<br>
  - [1.5.0](Patch-notes#150)<br>
  - [2.0.0](Patch-notes#200)<br>
  - [2.4.0](Patch-notes#240)<br>
  - [2.8.7](Patch-notes#287)<br>
  - [2.9.9](Patch-notes#299)<br>
  - [3.1.3](Patch-notes#313)<br>
  - [3.9.9](Patch-notes#399)<br>
  - [4.0.1](Patch-notes#401)<br>
- [Release](Patch-notes#release)<br>
  - None<br>
***
## Pre-release
### 1.5.0
Date: 2020/12/19 <br>
Number: 20w51a <br>

```
⁺ Twitch announcements thru Luci it self <br>
⁺ Luci responds to messages with content "meep" with "Meep!" <br>
⁺ Optional: Luci can react to messages with emojis when they contain certain words; both emojis and words adjustable; an emoji can be called up with several words. Reacting permissions are required for this. <br>
⁻ Meep Command, removed <br>
⁻ Remains of the Counting Command test, removed <br>
⁻ Announcement bridge with Mee6, removed <br>
```

### 2.0.0
Date: 2021/01/25 <br>
Number: 21w04a <br>

```
⁺ Added Bot reacting to words with reactions (e.g. pride = Pride Flag) <br>
⁺ Added Bot responding to words with text (e.g. sexy = "Where?!") <br>
⁺ Added possibility to add new functions <br>
⁺ Updated code <br>
⁺ command and event handler <br>
⁺ all commands <br>
⁺ Updated dependent software <br>
⁺ Updated security of sensitive data (e.g. bot token, twitch dev. token, etc...) <br>
```

### 2.4.0
Date: 2021/03/04 <br>
Number: 21w09a <br>

```
⁺ Added Shutdown command <br>
⁺ Added Restart command <br>
⁺ Added Changelog command <br>
⁺ Added Changelogs <br>
⁺ Added counter for command german <br>
⁺ Moved more data in to the config file .env for easier editing/changing <br>
⁺ Added Option to make Self assining roles via reactions <br>
⁺ Added command react to spawn the reactions (The bot only knows the roles we set in the .env config) <br>
⁺ Updated lang/en_US.json <br>
⁺ Added NSFW variables to multible commands <br>
⁻ Removed unfinished/old/unused NSFW commands <br>
⁻ Removed old/unused code <br>
```

### 2.8.7
Date: 2021/06/11 <br>
Number: 21w23a <br>

```
≡ Forked from ClanBot "Royal Assistant" <br>
⁺ Added DataBase <br>
⁺ Added Cooldown function <br>
⁺ Added exp system <br>
⁺ Added leveling system <br>
⁺ Added Inventorys <br>
⁺ Added NSFW variable to "hug" <br>
⁺ Added NSFW command aliase "sex" to command "hug" <br>
⁺ Added more command aliase <br>
⁺ Added toggle able functions/commands <br>
⁺ Added small compactibilty changes <br>
⁺ Added new text to the language file <br>
⁺ Added edible config <br>
⁺ Added three new Config files <br>
⁺ Added more config variablen <br>
⁺ Updated Config.json and .env Config <br>
⁺ Updated command codes <br>
⁺ Updated internal structure <br>
⁺ Fixed limitation of "reload" command <br>
⁺ Fixed Twitch API Token expiering <br>
⁺ Fixed "Google Chrome syndrom" - high memory consumption <br>
~ Replaced old cooldown function in commands <br>
~ Replaced new Bot files with old Bot files <br>
⁻ Removed Twitch Chat bridge (has not worked) <br>
⁻ Removed test code and text <br>
⁻ Removed old and unused code and text <br>
```

### 2.9.9
Date: 2021/08/31 <br>
Number: 21w35a <br>

```
⁺ Migrated from Clan DataBase to SQLite DataBase / better-sqlite3 <br>
⁺ Updated the Code from "discord.js v12" to "discord.js v13" <br>
⁺ Added level system <br>
⁺ Added exp system <br>
⁺ Added command: exp <br>
⁺ Added command variable for exp: give, remove, leaderboard <br>
⁺ Added role adding on joining <br>
⁺ Added role timer <br>
⁺ Fixed twitch token updater <br>
⁻ Removed clan database <br>
⁻ Removed old leveling system <br>
⁻ Removed old exp system <br>
```

### 3.1.3
Date: 2021/10/12 <br>
Number: 21w41a <br>

```
⁺ moved most configs to database <br>
⁺ added info command <br>
⁻ removed unneaded code <br>
⁺ fixed new user roles <br>
```

### 3.9.9
Date: 2022/09/03 <br>
Number: 22w35a <br>

```
⁺ Fixed Database chaos. <br>
```

### 4.0.1
Date: 2022/09/14 <br>
Number: 22w37a <br>

```
⁺ Added Birthday Calendar/announcer <br>
⁺ Added New/more Logging events <br>
⁺ Fixed Reaction Roles <br>
⁺ Fixed Stream Up-Time in Announcement <br>
⁺ Fixed Bot Commands <br>
```

## Release
