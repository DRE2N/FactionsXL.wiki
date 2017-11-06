# Upcoming
## Release
### 1.0
* New features:
  * Ideas
  * Events (API)
  * PlaceholderAPI integration

## Beta
### War update
* New features
  * Coalitions
  * Casus Belli
  * Call to arms
  * War demands and peace treaties
  * translatio imperii
  * Region core / claim system
  * ...

### Government update
* New features:
  * Federations
    * Automatic relations similar to alliances between group members
    * Federation chat
    * Dynmap layer
  * Trade leagues
    * Free trade for trade league members
    * Trade league chat
    * Dynmap layer
  * Government types
    * Republic
      * Elections
    * Monarchy
    * Theocracy
  * Dynasties
    * Prestige values

# History
## Beta
### 0.5:
* Code changes:
  - [x] Compiled against DRECommons 3.1.3
* New features:
  - [ ] War system
  - [x] Better debugging and error handling
  - [x] Diplomacy inheritance for vassals
  - [x] Player homes
* Bugfixes:
  - [x] Fixed faction ID generation
  - [x] Fixed new PvP rules
  - [x] Fixed FactionCache#getByChunk() and #getByLocation()

### 0.4.10:
* New features:
  * Some further info for /f show
  * Territory PvP shields, adjustable PvP protection and capital only PvP protection
* Bugfixes:
  * Fixed /f neutral persistence

### 0.4.9:
* New features:
  * Local chat

### 0.4.8
* Bugfixes:
  * Fixed /f admin permissions

### 0.4.7
* Bugfixes:
  * Faction mods may not change the titles of players of other factions anymore
  * Color codes are now forbidden in titles, descs & tags

### 0.4.6
* New features:
  * A few new protections

### 0.4.5
* Code changes:
  * The last region is now cached -> less resource usage when a player moves
  * Compiled against DRECommons 3.1.2
* Bug fixes:
  * No more shadow regions in other worlds

### 0.4.4
* Code changes:
  * Inefficient placeholders are only replaced when needed
* Bugfixes:
  * LORD now allows building

### 0.4.3 / 0.4.2
* Bugfixes:
  * Now uses PlayerCollection to fix some inconsistencies
  * Load LWC integration properly

### 0.4.1
* New features:
  * Added auto backup task

### 0.4
* Code changes:
  * The board is now splitted in multiple region save files
  * Region loading performance improvements
  * Fixed /f region AE
* New features:
  * Faction / region map update intervals are now configurable
* Bugfixes:
  * Fixed a few commands and their permissions
  * Fixed faction admin check inconsistencies

### 0.3.3
* New features:
  * Optional public chat
  * "unclaimable: true/false" node for provinces
  * Faction creation bulls

### 0.3.2
* New features:
  * Commands now automatically use the player's faction if they don't specify one
  * Splitted /f regions into /f regions and /f world
  * Added short tags

### 0.3.1
* Bugfixes:
  * Fixed scoreboard NPE
  * Fixed hasFaction() check

### 0.3
* Code changes:
  * Compiled against DRECommons 3.0
  * Compiled with Java 8
  * Added own handler for commands (FCommand)
* New features:
  * Villager sympathy and consume system
  * Stability
  * Resource income is now configurable
  * Improved /f region and /f show commands
  * Trade GUI improvements
  * Command aliases
* Bugfixes:
  * Region claims are now loaded
  * Fixed fetching a resource from its icon
  * RIDERS added to MILITARY category
  * Resource icons are now cloned when used
  * Fixed an NPE with page GUIs

### 0.2
* Code changes:
  * Reorganized commands (FCommand)
  * Updated to BRCommons 2.0
* New features:
  * Resource system
  * Configurable resource prices
  * Import / export resources
  * Command aliases
* Bugfixes:
  * Fixed NPE on death

### 0.1
* New features:
  * Charge for:
    * Claiming land
    * Creating new factions
    * Creating vassals
    * Home warp
    * Relations
  * Finish Dynmap integration
    * Correct usage of placeholders
    * Fetch values from config

## Alpha
### 0.0.7
* New features:
  * Power

### 0.0.6
* New features:
  * Better territory protection
  * fxl.bypass permission for admins
* Bugfixes:
  * Fixed /f regions addChunk with region name
  * Fixed relation alias commands
  * Fixed /f home progress bar

### 0.0.5
* Code changes:
  * Added RelationParticipator interface
  * Reworked some placeholders
* New features:
  * LWC registrations in territory claimed by another faction is now forbidden
  * Home holograms
* Bugfixes:
  * Fixed FMob check NPE
  * fxl.scoreboard is now true by default
  * Fixed scoreboard NPE after reload
  * Fixed entity protection message
  * Fixed /f claim in wilderness
  * Fixed /f list click listener after /f reload

### 0.0.4
* Code changes:
  * ItemUtil now uses reflection to handle server internals (=> version independent)
* New features:
  * Backwards compatibility for Spigot 1.9+

### 0.0.3
* Code changes:
  * Overhauled scoreboards and nametags
* Bugfixes:
  * Fixed save NPE
  * Fixed FPlayer#getPrefix() NPE

### 0.0.2
* New features:
  * /f show command now supports player names
  * Improved relations
    * Personal union checks
    * /f ally command
    * /f oath command
    * /f neutral command
    * /f unite command
    * /f vassalize command
    * Basic real unions
  * Translatable resource names
* Bugfixes:
  * Fixed /f show permissions
  * Fixed /f show relation list
  * Fixed /f createVassal exception
  * Mother faction leaders cannot become their own vassal anymore
  * /f setGovernment is now registered correctly
  * Fixed some problems with relations / /f relation

### 0.0.1
* Initial release