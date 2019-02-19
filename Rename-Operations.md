## Replace Operations ##
### Replace String (Standard Mode) ###
![ReplaceStringOp](https://github.com/redbluegames/unity-bulk-rename/blob/master/ReadMeImages/mulligan-op-replacestring.png)

Searches the names for a specified string and replaces it with another specified string (or removes it if no replacement string is specified)

**Example: Replace “Hero” with “Maria”**

Original Name: Char_Hero_Idle  
Search String: Hero  
Replacement String: Maria  
Result: Char_Maria_Idle  

### Replace String (Regex Mode) ###
Searches for a specified regular expression pattern and replaces it with another regular expression pattern

Note: Regular Expressions are an advanced feature that provide a ton of power if you know how to use them. You can implement just about every rename operation that Mulligan Renamer provides as a regular expression. For more information on Regular Expressions, check out [RegExr](https://regexr.com/).

**Example: Replace all character names with only their first character**

Original Names: Char_Hero_Idle, Char_Goblin_Idle  
Search Regex: _([a-zA-Z])[a-zA-Z]*_  
Replacement Regex: _$1_  
Result: Char_H_Idle, Char_G_Idle  

### Rename ###
![RenameOp](https://github.com/redbluegames/unity-bulk-rename/blob/master/ReadMeImages/mulligan-op-rename.png)

Deletes the name entirely and replaces it with a new one

**Example: Change all names to "Wall"**

Original Name: GameObject (124)  
New Name: Wall  
Result: Wall  

## Add Operations ##
### Prefix or Suffix ###
![AddPrefixOp](https://github.com/redbluegames/unity-bulk-rename/blob/master/ReadMeImages/mulligan-op-addprefix.png)

Adds a prefix and / or suffix to each name

**Example: Add “Char_” prefix**

Original Name: Hero_Idle  
Prefix: Char_  
Result: Char_Hero_Idle  

### Count (labeled as Enumerate before v1.5.0) ###
![Count](https://github.com/redbluegames/unity-mulligan-renamer/blob/master/ReadMeImages/mulligan-op-enumerate.png)

Adds incrementing numbers to the end or beginning of each name

**Example: Add _00 to the end of a series of Game Objects with the same name (Blocker).**

Original Names: Blocker, Blocker, Blocker  
Enumerate Style: _00, _01, etc  
Result: Blocker_00, Blocker_01, Blocker_02  

### Count by Letter ###
![Count by Letter](https://github.com/redbluegames/unity-mulligan-renamer/blob/master/ReadMeImages/mulligan-op-countbyletter.png)

Adds incrementing letters to the end or beginning of each name.

**Example: Add A, B, C, etc to the end of a series of Game Objects with the same name (Blocker_)**

Original Names: Blocker_, Blocker_, Blocker_  
Format: Uppercase Alphabet
Result: Blocker_A, Blocker_B, Blocker_C  

### String Sequence ###
![Add String Sequence](https://github.com/redbluegames/unity-mulligan-renamer/blob/master/ReadMeImages/mullgan-op-addstringsequence.png)

Adds a repeating sequence of strings to the end of each name. The sequence should be comma separated. If all strings are assigned, it will loop back through the sequence.

**Example: Add Up, Down, Left, Right to the end of four animations named Hero_Idle_.**

Original Names: HeroIdle_, HeroIdle_, HeroIdle_  
String Sequence: "Up,Down,Left,Right"
Result: HeroIdle_Up, HeroIdle_Down, HeroIdle_Left, HeroIdle_Right  

## Delete Operations ##
### Trim Characters ###
![TrimOp](https://github.com/redbluegames/unity-bulk-rename/blob/master/ReadMeImages/mulligan-op-trim.png)

Removes characters from the front and / or back of each name

**Example: Trim off the last 3 characters of Blocker (1)**

Original Name: Blocker (1)  
Delete from Back: 3  
Result: Blocker  

### Remove Characters ###
![RemoveCharactersOp](https://github.com/redbluegames/unity-bulk-rename/blob/master/ReadMeImages/mulligan-op-removechars.png)

Removes specific characters, such as numbers or symbols, from each name

**Example: Remove parentheses from Blocker (1)**

Original Name: Blocker (1)  
Preset: Symbols  
Result: Blocker 1  

## Modification Operations ##
### To Upper or Lowercase ###
![ChangeCaseOp](https://github.com/redbluegames/unity-bulk-rename/blob/master/ReadMeImages/mulligan-op-changecase.png)

Changes the case of all characters in each name. Flag "Only First Character" to only change the first character in the string.

**Example: Lowercase the characters in Char_Hero_Idle**

Original Name: Char_Hero_Idle  
To Upper: Unchecked  
Only First Character: Unchecked
Result: char_hero_idle  

### To Camel Case ###
![CamelCasePOp](https://github.com/redbluegames/unity-bulk-rename/blob/master/ReadMeImages/mulligan-op-camelcase.png)

Capitalizes the first character of every word, as designated by the specified delimiter characters.

**Example: CamelCase folder names that were named in all lowercase with underscores**

Original Name: swamp_character_prefabs
Use Pascal Casing: Unchecked  
Delimiters: " -_" (Default)
Result: swamp_Character_Prefabs  
