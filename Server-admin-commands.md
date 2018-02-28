| Command: /f [command,alias...] | Player / Console | Permission; fxl.[node] | Effect |
|:------------------------------ |:----------------:|:---------------------- | ------ |
| addCasusBelli,addCB,acb [subject] [target] [[casus belli type](casus-belli)] | both | addcasusbelli | Adds a casus belli to a faction |
| createBull [title] | player | createbull | Creates a bull item that can be used to create a faction |
| (main),(anything) | both | main | General information about FactionsXL |
| payday ([amount of days]) | both | payday | Simulates that [amount of days] days have passed |
| regions | both | regions | Lists all regions with their respective ID |
| reload | both | reload | Reloads the configuration of FactionsXL |
| setPower [player] [power] | both | power.set | Sets a player's power to a specific amount |
| **world,w ...** | **player** | **world** | **World management commands** |
| w createProvince,create,c [name] | "" | "" | Creates a new province in the sender's chunk |
| w deleteProvince,delete,d ([province=position*]) | "" | "" | Deletes a province |
| w addChunk,add,a ([radius,r [radius] / line,l [length] / auto,a]) (-override) | "" | "" | Adds chunks to a province. If "-override" is added, holdership of chunks in the radius or line length will be overriden |
| w removeChunk,remove,r | "" | "" | Removes chunk from its province |
| w renameProvince,rename,n ([province=position]) [new name] | "" | "" | Renames a province |
| w setType,t ([province=position]) [type] | "" | "" | Changes the type of a province |
| w setLevel,l ([province=position]) [level] | "" | "" | Changes the level of a province |
| w addCore ([province=position]) [faction] | "" | "" | Adds a core to the province |
| w addClaim ([province=position]) [faction] | "" | "" | Adds a claim to the province |
| w removeCore ([province=position]) [faction] | "" | "" | Removes a core from the province |
| w removeClaim ([province=position]) [faction] | "" | "" | Removes a claim from the province |

*If no province is specified, the province at the command sender's position is used.