# pokemon-tabletop
Pokémon Tabletop Battle Arena


## Act Two prototype
Run index.html through Live Server or another HTTP server so the encounter JSON can load.
Choose a trainer and use Encounters to start a battle. The DM view manages the four backpacks.
Trainer saves are stored in this browser and do not sync across devices. Export and import can be used for backups.
The DM password is a client-side prototype gate, not secure access control.
Frequencies, status effects and type interactions require manual adjudication.

## Laptop handoff
The trainer-saves folder contains exports for Dalton, Ryan, Josh and Raymond. On the laptop, run the app from an HTTP server, select the matching trainer, and use Import for each file.
These exports preserve trainer, party and backpack data. Browser-only pending assignments and encounter-cleared flags are separate; check battle state after import. At export time the pending assignment list was empty and the cleared-opponent flags were set for all four trainers.
Git preserves these files but does not provide live cross-device synchronization.