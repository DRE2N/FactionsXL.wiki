# Upcoming
## Beta
### 0.1
* Code changes:
* New features:
* Bugfixes:

# History
## Alpha
### 0.0.5
* New features:
  * LWC registrations in territory claimed by another faction is now forbidden
* Bugfixes:
  * Fixed FMob check NPE
  * fxl.scoreboard is now true by default
  * Fixed scoreboard NPE after reload
  * Fixed entity protection message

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