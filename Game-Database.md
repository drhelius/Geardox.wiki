Geardox has a built-in **game database**. It recognizes hundreds of DOS games by their files, and knows how to start each one: which program to run, the setup program when the game has one, and what the game needs from the PC, such as a slower model, more memory, MT-32 music or the network card.

When Geardox recognizes a game, it starts it with no questions asked. You open the folder or the ZIP, and the game runs.

## How a Game Is Recognized

When you open a folder or a ZIP, Geardox looks at the files inside it, also in its subfolders. Each game in the database is known by a few of its files, by their paths, sizes and contents. When all of them are there, Geardox has found the game. The game's other files can differ.

A few things follow from this:

- You can name the folder or the ZIP as you like.
- The game can be inside a subfolder. Geardox uses the folder where it found the game's files.
- Each release of a game, such as a CD version or a store version, is known by its own files. A copy whose files differ from every known release isn't recognized.
- When a folder holds several recognized games, such as a collection, Geardox asks which one to play.

A notification says **Recognised from the game database** when a game is found.

## What Comes First

A [game descriptor](Game-Descriptors), a `.gdox` file at the top of the game's folder or ZIP, always wins over the database. Geardox looks for a descriptor first, and searches the database only when there is none.

**Game → Use Game Database** turns recognition off. Then a game without a descriptor opens at the DOS prompt.

## What the Database Sets

For each game, the database holds a descriptor of its own. It names the game's folder on C:, the program that starts it and its setup program. It can also set:

- The PC model, the memory, and Turbo.
- The video card, for games made for CGA or EGA.
- The sound card, the MIDI synth, and the Gravis UltraSound.
- The network card, for games that play over a network.
- The 3dfx Voodoo, for games that need it or have a 3dfx version.
- The DOS, for the few games that need MS-DOS.

For some releases, the database also adapts the PC to the game:

- Some releases expect a particular sound card, or come with their sound setup already done, as many store releases do. For those, the database sets the sound card or its IRQ to match, so you don't have to run the setup program. For some of them, it first checks the setup files of your copy. The notification then says so.
- Some store releases include their CD as an image file inside the game's folder. The database puts that image in the CD-ROM drive.
- When a release includes a 3dfx version of the game, **Game → Boot To → 3dfx Voodoo** starts it, on a Pentium model. See [3dfx Voodoo](3dfx-Voodoo).

While a recognized game is open, the settings that come from the database show in blue in the menus. You can change any of them, and your change wins. See [Per-Game Settings](Per-Game-Settings).

## When Your Copy Isn't Recognized

If a game you own opens at the DOS prompt, it isn't in the database, or your copy differs from the known releases. You can still make it start by itself. Open it, then use **Game → Game Files → Save Descriptor...**. See [Playing Games](Playing-Games#make-a-game-start-by-itself).

If a recognized game needs a different setup on your copy, change it in the menus, or save a descriptor with **Save Descriptor...** and edit it. A few releases need fixes that only the database applies, such as moving or patching files. For those, keep opening the game's folder or ZIP, and change the settings in the menus.

You are welcome to report games that should be in the database, or entries that don't suit a game, in the [issue tracker](https://github.com/drhelius/Geardox/issues). See [Reporting Bugs](Reporting-Bugs).

## RetroArch

In RetroArch, the **Game Database (restart)** core option turns recognition on and off. When a folder has several recognized games, the core opens the first one by name, unless you pick another with **Game In Folder (restart)**. See [Libretro Core](Libretro-Core).

## The Games

The tables list every game the database knows. An empty cell means the entry leaves that setting to your own settings, which start at the defaults: a 486DX2-66 with 8 MB of RAM, Cirrus Logic SVGA graphics and a Sound Blaster 16, with MIDI music detected by itself. An empty **Setup** cell means the entry names no setup program.

- **Program** is what starts the game.
- **Setup** is the program that **Game → Boot To → Setup** runs.
- **3dfx program** means the game has a 3dfx version. See [3dfx Voodoo](3dfx-Voodoo).
- **MS-DOS** means the game needs your imported MS-DOS. See [Built-in DOS and MS-DOS](Built-in-DOS-and-MS-DOS#importing-ms-dos).

A game can be listed more than once, when different releases start differently.

<!-- GENERATED START -->

[0-9](#0-9) · [A](#a) · [B](#b) · [C](#c) · [D](#d) · [E](#e) · [F](#f) · [G](#g) · [H](#h) · [I](#i) · [J](#j) · [K](#k) · [L](#l) · [M](#m) · [N](#n) · [O](#o) · [P](#p) · [Q](#q) · [R](#r) · [S](#s) · [T](#t) · [U](#u) · [V](#v) · [W](#w) · [X](#x) · [Y](#y) · [Z](#z)

### 0-9

| Game | Program | Model | Memory | Video | Sound and MIDI | Setup | Other |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1869 | `1869.EXE` |  |  |  |  |  |  |
| 1942: The Pacific Air War | `1942.EXE` |  | EMS 1536 KB |  |  |  |  |
| 1942: The Pacific Air War Gold | `1942.EXE` |  | EMS 1600 KB |  |  | `INSTALL.EXE` |  |
| 2400 A.D. | `2400AD.EXE` | 386SX-20 |  | EGA |  |  | Turbo off |
| 3 Point Basketball | `BBALL.EXE` |  |  |  |  |  |  |
| 3 Skulls of the Toltecs | `PICTURE.EXE` |  |  |  |  |  |  |
| 3D Lemmings Winterland | `LEMMI3D\L3D.EXE` |  | EMS 2800 KB, EMS |  |  |  |  |
| 3D World Boxing | `BCVGA.EXE` |  |  |  |  |  |  |
| 4x4 Team | `4X4TEAM.EXE` | 386SX-20 |  |  |  |  |  |
| 688 Attack Sub | `688.BAT` |  |  |  |  |  |  |

### A

| Game | Program | Model | Memory | Video | Sound and MIDI | Setup | Other |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A-10 Tank Killer | `A10.COM` |  |  |  | MT-32 |  |  |
| A320 Airbus | `A320.COM` |  |  |  |  |  |  |
| Abadia del Crimen, La | `ABADIA.EXE` |  |  |  |  |  |  |
| Abuse | `ABUSE.EXE` |  |  |  | General MIDI | `SETUP.EXE` |  |
| Aces of the Deep | `DYNAMIX\AODCD\AODCD.EXE` |  |  |  |  |  |  |
| Aces of the Pacific | `GCD.COM` |  | EMS 1024 KB |  |  |  |  |
| Advanced Civilization | `AC_MAIN.EXE` |  |  |  |  |  |  |
| Advanced Tactical Air Command | `GAME.EXE` |  |  |  |  |  |  |
| Adventure Fun-Pack | `ADV-MENU.COM` |  |  |  |  |  |  |
| The Adventure of Tipi: The Legend of Meda | `TIPI.EXE` |  |  |  |  |  |  |
| The Adventures of Maddog Williams | `MDWVGA.EXE` |  |  |  |  |  |  |
| Afterlife | `AFTERDOS.BAT` | Pentium 75 | 16 MB |  | General MIDI | `SETUPDOS.EXE` |  |
| Air Duel 80 Years of Dogfighting | `DOG.EXE` |  |  |  |  |  |  |
| Airborne Ranger | `AR.EXE` |  |  |  |  |  |  |
| A.J.'s World of Discovery | `GO.EXE` |  |  |  |  |  |  |
| Albion | `ALBION.EXE` |  |  |  | General MIDI | `SETUP.EXE` |  |
| Alien Breed | `ALIEN.EXE` | 386SX-20 |  |  | MT-32 | `CONFIG.EXE` |  |
| Alien Breed 2 | `TA.EXE` |  |  |  |  | `INSTALL.EXE` |  |
| Alien Breed: Tower Assault | `TA.EXE` |  |  |  |  | `INSTALL.EXE` |  |
| Alien Breed: Tower Assault | `TA.EXE` | 386SX-20 | 16 MB |  |  | `SETSOUND.EXE` |  |
| Alien Cabal | `ACABAL.EXE` | Pentium 90 | 16 MB |  |  |  |  |
| Alien Rampage (Shareware) | `RAMPAGE.EXE` |  |  |  |  |  |  |
| Alien Syndrome | `ALIEN.EXE` |  |  |  |  |  |  |
| Alien Trilogy | `ACCLAIM\TRILOGY\TRILOGY.EXE` | Pentium 75 | 16 MB |  |  |  |  |
| Alley Cat | `CAT.EXE` |  |  |  |  |  |  |
| Alone in the Dark | `INDARK\INDARK.EXE` | 386DX-33 |  |  |  | `INDARK\INSTALL.EXE` |  |
| Alone in the Dark 2 | `INDARK2\AITD2.EXE` | 486SX-33 | 32 MB, EMS 1024 KB |  |  | `INDARK2\INSTALL.EXE` |  |
| Alone in the Dark 3 | `INDARK3\AITD3.EXE` | 486SX-33 | 32 MB, EMS 1024 KB |  |  | `INDARK3\INSTALL.EXE` |  |
| Al-Qadim - the Genie's Curse | `GENIER.EXE` |  |  |  | MT-32 |  |  |
| The Amazing Spider-Man | `SPIDEY.EXE` |  |  |  |  |  |  |
| The Amazing Spider-Man and Captain America in Dr. Doom's Revenge! | `MARVEL.COM` |  |  | EGA |  |  |  |
| The Amazon Trail | `AMAZON.EXE` |  |  |  |  |  |  |
| Amberstar | `AMBERSTA.EXE` |  |  |  |  |  |  |
| American Gladiators | `GLAD.EXE` |  |  |  |  |  |  |
| An Elder Scrolls Legend: Battlespire | `SPIRE.BAT` | Pentium 133 | 64 MB |  |  | `INSTALL.EXE` |  |
| Ancient Art of War | `WARET.EXE` |  |  |  |  |  |  |
| Ancient Art of War in the Skies | `SKIES.EXE` |  |  |  |  |  |  |
| Antarctic Adventure | `ANTADV.EXE` |  |  |  |  |  |  |
| Anvil of Dawn | `ANVIL.EXE` |  |  |  | General MIDI | `SETUP.EXE` |  |
| Apache Longbow | `APACHE.EXE` | Pentium 133 | 32 MB |  |  |  |  |
| Apache Strike | `APACHE.EXE` |  |  |  |  |  |  |
| Archer Maclean's Pool | `POOL256.EXE` |  | EMS |  |  |  |  |
| Archimedean Dynasty | `AD2.EXE` |  | 64 MB |  |  | `SETSOUND.BAT` |  |
| Archipelagos | `ARCHI.EXE` |  |  |  |  |  |  |
| Archon | `ARCHON.COM` |  |  | CGA |  |  |  |
| Archon Ultra | `ARCHON.EXE` |  |  |  |  |  |  |
| Arctic Adventure 1 | `AA1.EXE` | 386DX-33 |  |  |  |  |  |
| Arctic Adventure 2 | `AA2.EXE` | 386DX-33 |  |  |  |  |  |
| Arctic Adventure 3 | `AA3.EXE` | 386DX-33 |  |  |  |  |  |
| Arctic Adventure 4 | `AA4.EXE` | 386DX-33 |  |  |  |  |  |
| Arkanoid | `ARKANOID.COM` |  |  | EGA |  |  |  |
| Arkanoid II - Revenge of Doh | `ARK2.COM` |  |  | EGA |  |  |  |
| Armor Alley | `AA.EXE` |  |  |  |  |  |  |
| Ascendancy | `ASCEND.EXE` |  |  |  |  |  |  |
| Asterix & Obelix | `OBELIX.EXE` |  |  |  |  |  |  |
| Atomix | `GAME.EXE` |  |  |  |  |  |  |
| A-Train | `AT.EXE` |  |  |  |  |  |  |

### B

| Game | Program | Model | Memory | Video | Sound and MIDI | Setup | Other |
| --- | --- | --- | --- | --- | --- | --- | --- |
| B-17 Flying Fortress | `D:\MPS.CD\B17\B17.EXE` |  |  |  |  |  |  |
| Back to the Future Part III | `CHAIN.COM` |  |  |  |  |  |  |
| Bandit Kings of Ancient China | `MAIN.EXE` |  |  | CGA |  |  |  |
| Barbarian | `BARB.EXE` |  |  |  |  |  |  |
| Barbie Super Model | `BARBIE.EXE` |  |  |  |  |  |  |
| The Bard's Tale - Tales of the Unknown | `BARD.EXE` |  |  | EGA |  |  |  |
| The Bard's Tale 2 - The Destiny Knight | `DK.EXE` |  |  |  |  |  |  |
| The Bard's Tale III - Thief of Fate | `THIEF.EXE` |  |  | EGA |  |  |  |
| Baryon | `GO.COM` |  |  |  |  |  |  |
| Batman - The Movie | `BATMAN.EXE` |  |  |  |  |  |  |
| Batman Returns | `BATMAN.EXE` |  |  |  |  |  |  |
| Battle Arena Toshinden | `TSD\TSD.EXE` |  |  |  |  |  |  |
| Battle Chess Enhanced | `CDCHESS.EXE` |  | EMS |  |  |  |  |
| Battle Isle | `BI.EXE` |  |  |  |  |  |  |
| Battle Isle 2 | `BATTLE2.EXE` |  | EMS |  |  |  |  |
| Battlehawks 1942 | `BH.EXE` |  |  |  |  |  |  |
| BattleTech - The Crescent Hawk's Inception | `INCEPTIO\BTECH.EXE` |  |  |  |  |  |  |
| BattleTech - The Crescent Hawk's Revenge | `REVENGE\REVENGE.EXE` |  |  |  |  |  |  |
| Betrayal at Krondor | `KRONDOR.EXE` |  | EMS 1024 KB |  |  |  |  |
| Beyond Castle Wolfenstein | `BCW.COM` | 386SX-20 |  | CGA |  |  | Turbo off |
| Beyond The Titanic | `BEYOND.COM` |  |  |  |  |  |  |
| Beyond Zork: The Coconut of Quendor | `BEYONDZO.EXE` | 386SX-20 |  |  |  |  |  |
| Beyond Zork: The Coconut of Quendor | `BZORK.EXE` |  |  |  |  |  |  |
| Big Business | `BBIZ.EXE` |  |  |  |  |  |  |
| Big Mac | `BIGMACPC.EXE` |  |  |  |  |  |  |
| Big Red Racing | `RACING.EXE` |  |  |  |  |  |  |
| Bill Elliott's NASCAR Challenge | `NASCAR.COM` |  |  |  |  |  |  |
| Bio Menace 1 - Dr. Mangle's Lab | `BMENACE1.EXE` |  |  |  |  |  |  |
| Bio Menace 2 - The Hidden Lab | `BMENACE2.EXE` |  |  |  |  |  |  |
| Bio Menace 3 - Master Cain | `BMENACE3.EXE` |  |  |  |  |  |  |
| BioForge | `BIOFORGE.EXE` |  |  |  |  | `INSTALL.EXE` |  |
| The Black Cauldron | `SIERRA.EXE` | 386SX-20 |  | EGA |  |  |  |
| Blackthorne | `BTHORNE.EXE` |  | EMS 2048 KB |  | General MIDI | `SETUP.EXE` |  |
| Blake Stone: Aliens of Gold | `BS_AOG.EXE` |  |  |  |  |  |  |
| Blake Stone: Planet Strike | `BS_FIRE.EXE` |  |  |  |  | `SETBLAST.EXE` |  |
| Blockout | `BL.EXE` |  |  | EGA |  |  |  |
| Blood | `BLOOD.EXE` | Pentium 133 | 64 MB | 3dfx program | General MIDI | `SETUP.EXE` | Network card |
| Blood: Cryptic Passage | `PLAY.BAT` | Pentium 133 | 16 MB |  | General MIDI | `SETUP.EXE` | Network card |
| Bloodnet | `BLOODNET.COM` |  | EMS |  |  |  |  |
| Blue Max - Aces of the Great War | `BLUEMAX.EXE` |  |  |  |  |  |  |
| Bobby Fischer Teaches Chess | `BFTC.EXE` |  |  |  |  |  |  |
| Body Blows | `BODYBLOW.EXE` |  |  |  |  |  |  |
| Bomber | `BOMBER.EXE` |  |  |  |  |  |  |
| Boppin' | `BOPPIN.EXE` |  |  |  | General MIDI | `SETUP.EXE` |  |
| Boulder Dash | `BD1PC.COM` |  |  | CGA |  |  |  |
| Boulder Dash Construction Kit | `BDCK_AM.EXE` | 386SX-20 |  | CGA |  |  | Turbo off |
| Boulder Dash II | `BD2PC.COM` | 386SX-20 |  | CGA |  |  | Turbo off |
| Brokeout | `BROKEOUT.COM` |  |  |  |  |  |  |
| Bruce Lee | `BRUCELEE.EXE` | 386SX-20 |  | CGA, Composite |  |  | Turbo off |
| Brutal - Paws of Fury | `BRUTAL.EXE` |  |  |  |  |  |  |
| Bubble Bobble | `BUBBLE.EXE` | 386DX-33 |  |  |  |  |  |
| Bubble Jeopardy | `BUBBA.EXE` |  |  |  |  |  |  |
| Buck Rogers: Countdown to Doomsday | `START.EXE` | 386SX-20 |  |  |  |  |  |
| Buck Rogers: Matrix Cubed | `START.EXE` | 386DX-33 |  |  | MT-32 |  |  |
| Budokan The Martial Spirit | `BUDO.COM` |  |  |  |  |  |  |
| BurgerTime | `BURGER.EXE` |  |  | CGA |  |  |  |
| Burntime | `BURN.EXE` |  |  |  |  |  |  |
| Bust-A-Move | `BAM.EXE` |  |  |  |  |  |  |

### C

| Game | Program | Model | Memory | Video | Sound and MIDI | Setup | Other |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Cadaver | `CAD.EXE` |  |  |  |  |  |  |
| Caesar | `CAESAR.BAT` |  |  |  |  | `SETUP.EXE` |  |
| California Games II | `CGII.EXE` |  |  |  |  |  |  |
| Call of Cthulhu: Prisoner of Ice | `CD\ICE640.EXE` | Pentium 75 |  |  | General MIDI | `CD\ICE640.EXE -config` |  |
| Cannon Fodder | `CF_ENG.EXE` | 386DX-33 |  |  | MT-32 |  |  |
| Cannon Fodder 2 | `CANNON.EXE` |  |  |  |  | `INSTALL.EXE` |  |
| Capitalism | `CAPMAIN.EXE` |  |  |  |  |  |  |
| Capture the Flag (Shareware) | `CAPFLAG.EXE` |  |  |  |  |  |  |
| Car & Driver | `C&D.EXE` |  |  |  |  |  |  |
| Card Sharks | `CARDS.EXE` |  |  | CGA |  |  |  |
| Carmageddon | `VOODO2C.EXE` | Pentium 133 | 64 MB | 3dfx program |  | `SNDSETUP.EXE` | Network card |
| Carmageddon Splat Pack | `VOODO2C.EXE` | Pentium 133 | 64 MB | 3dfx program |  | `SNDSETUP.EXE` | Network card |
| Carnage | `CARNAGE.EXE` |  |  |  |  |  |  |
| Carrier Command | `CARRIER.EXE` |  |  |  |  |  |  |
| Carriers at War | `CAW1.EXE` |  |  |  |  |  |  |
| Castle of Dr. Brain | `SCIDHUV.EXE` | 486SX-33 |  |  | General MIDI | `INSTALL.EXE` |  |
| Castle Of Kroz | `CASTLE.EXE` |  |  |  |  |  |  |
| Castle Wolfenstein | `CW.EXE` | 386SX-20 |  | CGA |  |  | Turbo off |
| Castles 2 - Siege & Conquest | `CASTLES2.EXE` |  |  |  |  |  |  |
| Castlevania | `CEGA.EXE` | 486SX-33 |  | EGA |  |  |  |
| Catacomb 3-D | `CAT3D.EXE` |  |  | EGA |  |  |  |
| The Catacomb Abyss | `START.EXE` |  |  |  |  |  |  |
| Caveman Ugh-Lympics | `CAVEMAN.COM` |  |  | EGA |  |  |  |
| Caverns Of Kroz | `CAVERNS.COM` |  |  |  |  |  |  |
| Caverns Of Kroz 2 | `CAVERNS.EXE` |  |  |  |  |  |  |
| Caves of Thor | `CAVES.EXE` | 386DX-33 |  |  |  |  |  |
| C-Dogs | `CDOGS.EXE` |  |  |  |  |  |  |
| Centurion - Defender of Rome | `CENTURIO.EXE` |  |  |  |  |  |  |
| Champions of Krynn | `START.EXE` |  |  | EGA | MT-32 |  |  |
| Championship Baseball | `BASEBALL.BAT` |  |  | CGA |  |  |  |
| Championship Manager | `EUROPE.EXE` |  |  |  |  |  |  |
| Championship Manager 2 | `CM2.EXE` |  |  |  |  | `SETSOUND.EXE` |  |
| Championship Manager 93-94 | `CMEXE.EXE` |  |  |  |  |  |  |
| Championship Manager 96-97 | `_CM2.EXE` |  |  |  |  |  |  |
| Championship Manager 97-98 | `LAUNCH.EXE` |  |  |  |  |  |  |
| The Chaos Engine | `CHAOS.EXE` |  |  |  |  |  |  |
| Charlie the Duck (Shareware) | `CHARLIE.EXE` |  |  |  |  |  |  |
| Chasm - The Rift | `CHASM\CHASM.EXE` | Pentium 90 | 16 MB |  |  |  |  |
| Chex Quest | `CHEX.EXE` |  |  |  | General MIDI | `SETUP.EXE` |  |
| Chex Quest 2: Flemoids Take Chextropolis | `CHEX2.BAT` |  |  |  | General MIDI | `SETUP.EXE` |  |
| Chip 'n Dale Rescue Rangers: The Adventures in Nimnul's Castle | `RR.EXE` | 486SX-33 |  | EGA |  |  |  |
| Chuck Yeager's Advanced Flight Trainer | `AFT.EXE` |  |  | CGA |  |  |  |
| Civilization | `CIV.EXE` |  |  |  | MT-32 |  |  |
| Clash of Steel - World War 2 - Europe 1939-45 | `COS.BAT` |  | EMS |  |  |  |  |
| Classic Concentration | `CLASSIC.EXE` |  |  | CGA |  |  |  |
| Coaster | `COASTER.EXE` |  |  |  |  |  |  |
| The Colonel's Bequest | `SCIV.EXE` | 386DX-33 |  | EGA | MT-32 | `INSTALL.EXE` |  |
| Color Lines | `LINES.EXE` |  |  |  |  |  |  |
| Comanche CD | `COMANCHE.EXE` |  |  |  |  |  |  |
| Command HQ | `HQ2.COM` |  |  | EGA |  |  |  |
| Commander Keen 1: Marooned on Mars | `KEEN1.EXE` | 486SX-33 |  | EGA |  |  |  |
| Commander Keen 2: The Earth Explodes | `KEEN2.EXE` | 486SX-33 |  | EGA |  |  |  |
| Commander Keen 3: Keen Must Die! | `KEEN3.EXE` | 486SX-33 |  | EGA |  |  |  |
| Commander Keen 4: Secret of the Oracle | `KEEN4E.EXE` | 486SX-33 |  |  |  |  |  |
| Commander Keen 5: The Armageddon Machine | `KEEN5E.EXE` | 486SX-33 |  |  |  |  |  |
| Commander Keen in Aliens Ate My Babysitter! | `KEEN6.EXE` | 486SX-33 |  |  |  |  |  |
| Commander Keen in Invasion of the Vorticons | `KEEN1.EXE` | 486SX-33 |  | EGA |  |  |  |
| Commander Keen in Keen Dreams | `KDREAMS.EXE` | 486SX-33 |  | EGA |  |  |  |
| Conan - The Cimmerian | `CONAN.EXE` |  |  |  |  |  |  |
| Conflict | `CONFLICT.EXE` |  |  |  |  |  |  |
| Conflict in Vietnam | `VIETNAM.COM` |  |  |  |  |  |  |
| Conquest of the New World | `CNWMAIN.EXE` |  | 16 MB |  |  |  |  |
| Conquest of the New World Deluxe Edition | `CNWMAIN.EXE` |  | 16 MB |  |  |  |  |
| Conquests of the Longbow - The Legend of Robin Hood | `SCIDHUV.EXE` |  |  |  |  |  |  |
| Constructor | `GAME.EXE` | Pentium 75 | 32 MB |  |  | `SETSOUND.BAT` |  |
| Contra | `GRYZOR.EXE` | 386SX-20 |  | CGA |  |  | Turbo off |
| Cool Spot | `SPOT.EXE` |  |  |  |  |  |  |
| Corncob 3D Deluxe | `CORNCOB.BAT` |  |  |  |  |  |  |
| Corncob 3-D: The Other Worlds Campaign | `CORNCOB.BAT` |  |  |  |  |  |  |
| Corporation | `CORP.EXE` |  |  |  |  |  |  |
| Cosmo's Cosmic Adventure 1 | `COSMO1.EXE` |  |  |  |  |  |  |
| Cosmo's Cosmic Adventure 2 | `COSMO2.EXE` |  |  |  |  |  |  |
| Cosmo's Cosmic Adventure 3 | `COSMO3.EXE` |  |  |  |  |  |  |
| Crazy Cars | `START.COM` |  |  |  |  |  |  |
| Crisis in the Kremlin | `CRISIS.EXE` |  |  |  |  |  |  |
| Crosscountry Canada | `CCAN.EXE` |  |  | CGA |  |  |  |
| Crusade in Europe | `CRUSADE.COM` |  |  |  |  |  |  |
| Crusader: No Regret | `REGRET.EXE` |  | 32 MB |  |  | `INSTALL.EXE` |  |
| Crusader: No Remorse | `CRUSADER.EXE` |  | 32 MB |  |  | `INSTALL.EXE` |  |
| Crystal Caves 1 | `CC1.EXE` |  |  |  |  |  |  |
| Crystal Caves 2 | `CC2.EXE` |  |  |  |  |  |  |
| Crystal Caves 3 | `CC3.EXE` |  |  |  |  |  |  |
| Crystals of Arborea | `START.EXE` |  |  |  |  |  |  |
| Curse of Enchantia | `CURSE.EXE` |  |  |  | MT-32 | `SETUP.EXE` |  |
| Curse of the Azure Bonds | `START.EXE` |  |  | EGA |  |  |  |
| Cyberdogs | `DOGS.EXE` |  |  |  |  |  |  |
| The Cycles - International Grand Prix Racing | `GPEGA.EXE` |  |  |  |  |  |  |
| Cylindrix | `CYLINDRX.COM` |  |  |  |  |  |  |

### D

| Game | Program | Model | Memory | Video | Sound and MIDI | Setup | Other |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Dalek Attack | `DRWHO.EXE` |  |  |  |  |  |  |
| Dangerous Dave | `DAVE.EXE` |  |  | EGA |  |  |  |
| Dangerous Dave in the Deserted Pirate's Hideout! | `DAVE.EXE` | 486SX-33 |  |  |  |  |  |
| Dangerous Dave in the Haunted Mansion | `DAVE.EXE` |  |  | EGA |  |  |  |
| Dangerous Dave's Risky Rescue | `DAVE.EXE` |  |  | EGA |  |  |  |
| Dark Ages 1 | `DA1.EXE` | 386DX-33 |  |  |  |  |  |
| Dark Ages 2 | `DA2.EXE` | 386DX-33 |  |  |  |  |  |
| Dark Ages 3 | `DA3.EXE` | 386DX-33 |  |  |  |  |  |
| Dark Castle | `DC.EXE` |  |  | EGA |  |  |  |
| The Dark Queen of Krynn | `DQK.EXE` |  |  |  | MT-32 | `INSTALL.EXE` |  |
| Dark Sun: Shattered Lands | `DSUN.EXE` | 386DX-33 | EMS 1024 KB |  | MT-32 | `SOUND_DS.EXE` |  |
| Dark Sun: Wake of the Ravager | `DSUN.EXE` | 486SX-33 | EMS 1024 KB |  | General MIDI | `SOUND.BAT` |  |
| Darklands | `DARKLAND.EXE` | 386DX-33 | EMS 176 KB |  | MT-32 | `INSTALL.EXE` |  |
| Das Boot German U-Boat Simulation | `DASBOOT.EXE` |  |  |  |  |  |  |
| David Leadbetter's Greens | `GOLFPROG.EXE` |  |  |  |  |  |  |
| Day of the Tentacle | `DOTT.EXE` |  |  |  |  |  |  |
| Day of the Tentacle | `TENTACLE.EXE` |  | EMS 2048 KB |  |  |  |  |
| Death Knights of Krynn | `START.EXE` |  |  |  |  |  |  |
| Death Rally | `RALLY.EXE` |  |  |  |  | `SETUP.EXE` | Network card |
| Deathtrack | `DTRACK.EXE` |  |  |  | MT-32 |  |  |
| Decision in the Desert | `DESERT.COM` |  |  |  |  |  |  |
| Defend the Alamo | `DTA.EXE` |  |  |  |  |  |  |
| Defender of the Crown | `DEFENDER.COM` |  |  | EGA |  |  |  |
| Deja Vu: A Nightmare Comes True | `DEJAVU.EXE` |  |  | CGA |  |  |  |
| Deja Vu II: Lost in Las Vegas | `DEJAVUII.EXE` | 386SX-20 |  |  |  |  |  |
| Delta V | `D:\D.EXE` |  | EMS 2560 KB |  |  |  |  |
| Demon's Winter | `DEMON.EXE` |  |  | EGA |  |  |  |
| Descent | `DESCENT.BAT` |  |  |  | General MIDI | `SETUP.EXE` | Network card |
| Descent | `DESCENTR.EXE` |  |  |  | General MIDI | `SETUP.EXE` | Network card |
| Descent 2 | `DESCENT2.EXE` | Pentium 75 | 32 MB | 3dfx program | General MIDI | `SETUP.EXE` | Network card |
| Descent: Anniversary Edition | `DESCENTR.EXE` |  |  |  |  | `SETUP.EXE` | Network card |
| Descent: Levels of the World | `DESCENTR.EXE` |  |  |  |  | `SETUP.EXE` | Network card |
| Destruction Derby 2 | `DD2\DD2.EXE` | Pentium 90 | 16 MB |  |  |  |  |
| D-Generation | `DGEN.EXE` | 486SX-33 |  |  |  |  |  |
| Dig Dug | `DIGDUG.COM` |  |  | CGA |  |  |  |
| Digger | `DIGGER.COM` | 386SX-20 |  | CGA |  |  | Turbo off |
| Dinopark Tycoon | `DINOPARK.EXE` |  |  |  |  |  |  |
| Discworld | `DISC.BAT` |  |  |  | General MIDI | `CONFIG.BAT` |  |
| Disney's Aladdin | `ALADDIN.EXE` |  | EMS |  |  |  |  |
| Disney's Duck Tales - The Quest for Gold | `DUCKTALE.EXE` |  |  | EGA |  |  |  |
| Donald Duck's Playground | `SIERRA.EXE` |  |  | EGA |  |  |  |
| Donkey Kong PC | `DKONG.EXE` |  |  |  |  | `SETUP.EXE` |  |
| Doom | `DOOM.EXE` |  |  |  | General MIDI | `SETUP.EXE` | Network card |
| DOOM II: Hell on Earth | `DOOM2.EXE` |  |  |  | General MIDI | `SETUP.EXE` | Network card |
| DOOM II: Hell on Earth | `DOOM2\DOOM2.EXE` |  |  |  | General MIDI | `SETUP.EXE` | Network card |
| DOOM II: Master Levels | `MASTER\DOOMIT.BAT` |  |  |  | General MIDI | `DOOM2\SETUP.EXE` | Network card |
| Double Dragon | `DDMAIN.EXE` | 386SX-20 |  | EGA |  |  | Turbo off |
| Double Dragon II - The Revenge | `DRAGON.EXE` |  |  |  |  |  |  |
| Dragon Lore: The Legend Begins | `TALES.EXE` | 386DX-33 |  |  | General MIDI |  |  |
| Dragon Wars | `DRAGON.COM` |  |  | EGA |  |  |  |
| Dragon's Lair | `DRAGON.EXE` |  | EMS 4000 KB |  |  |  |  |
| Dragons of Flame | `START.COM` | 386SX-20 |  | EGA |  |  | Turbo off |
| Dragonsphere | `DRAGON\DRAGON.BAT` | 386DX-33 | EMS 2048 KB |  | MT-32 | `DRAGON\INSTALL.EXE` |  |
| DragonStrike | `DS\DSTRIKE.EXE` | 386DX-33 |  |  |  |  |  |
| Duke Nukem 1 | `DN1.EXE` |  |  |  |  |  |  |
| Duke Nukem 2 | `DN2.EXE` |  |  |  |  |  |  |
| Duke Nukem 3 | `DN3.EXE` |  |  |  |  |  |  |
| Duke Nukem 3D | `DUKE3D.EXE` | Pentium 133 |  |  | General MIDI | `SETUP.EXE` | Network card |
| Duke Nukem 3D: Atomic Edition | `DUKE3D.EXE` | Pentium 133 |  |  | General MIDI | `SETUP.EXE` | Network card |
| Duke Nukem II | `NUKEM2.EXE` |  |  |  |  |  |  |
| Dune | `DUNEPRG.EXE` |  | EMS |  | MT-32 | `INSTALL.EXE` |  |
| Dune 2 - The Building of a Dynasty | `DUNE2.EXE` |  |  |  |  |  |  |
| Dungeon Hack | `HACK.BAT` | 386DX-33 | EMS 1024 KB |  | MT-32 | `SOUND.EXE` |  |
| Dungeon Keeper Gold | `KEEPER.EXE` | Pentium 90 | 32 MB |  |  | `SOUND\SETSOUND.EXE` |  |
| Dungeon Keeper Gold: Deeper Dungeons | `DEEPER.EXE` | Pentium 90 | 32 MB |  |  | `SOUND\SETSOUND.EXE` |  |
| Dungeon Master | `DM.EXE` |  |  |  |  |  |  |
| Dungeons Of Kroz | `DUNGEONS.COM` |  |  |  |  |  |  |
| Dungeons Of Kroz 2 | `DUNGEONS.EXE` |  |  |  |  |  |  |

### E

| Game | Program | Model | Memory | Video | Sound and MIDI | Setup | Other |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Earl Weaver Baseball | `WEAVER.EXE` |  |  |  |  |  |  |
| Earthworm Jim | `EWJ1.EXE` |  |  |  |  |  |  |
| ECHELON | `ECHELON.EXE` |  |  | EGA |  |  |  |
| Ecstatica | `ECST8MEG.EXE` |  |  |  |  |  |  |
| Eddy & Co | `EISMANN.EXE` |  |  |  |  |  |  |
| EF2000 | `EF2000V2\EF2000.EXE` | Pentium 75 | 16 MB |  |  |  |  |
| The Elder Scrolls Adventures: Redguard | `REDGUARD\RGFX.EXE` | Pentium 133 | 64 MB | 3dfx Voodoo |  | `REDGUARD\SOUND\SETSOUND.EXE` | No joystick |
| The Elder Scrolls: Arena | `D:\ACD.EXE` | 486SX-33 | 32 MB, EMS 2048 KB |  | General MIDI |  |  |
| The Elder Scrolls II: Daggerfall | `FALL.EXE` | Pentium 75 | 64 MB |  | General MIDI | `SETUP.EXE` |  |
| Elite | `ELITE.EXE` |  |  |  |  |  |  |
| Elvira - Mistress of the Dark | `RUNVGA.EXE` |  |  |  |  |  |  |
| Elvira 2 - The Jaws of Cerberus | `RUNIT.EXE` |  |  |  |  |  |  |
| Empire - Wargame of the Century | `EMPIRE.EXE` |  |  |  |  |  |  |
| Empire Deluxe | `EMPIRE.EXE` |  |  |  | MT-32 |  |  |
| Entity | `ENTITE.EXE` |  |  |  |  |  |  |
| Epic Pinball | `D:\PINBALL\PINBALL.EXE` |  |  |  |  |  |  |
| Epic Pinball: The Complete Collection | `PINBALL.EXE` |  |  |  |  | `SETUP.EXE` |  |
| Eric the Unready | `ERIC.EXE` |  |  |  |  |  |  |
| European Championship 1992 | `FOOTBALL.EXE` |  |  |  |  |  |  |
| Eye of the Beholder | `START.EXE` |  |  |  |  |  |  |
| Eye of the Beholder II: The Legend of Darkmoon | `START.EXE` |  | EMS 1024 KB |  |  | `SETUP.EXE` |  |
| Eye of the Beholder III: Assault on Myth Drannor | `AESOP.EXE` |  | 64 MB |  | MT-32 | `SOUND.EXE` |  |

### F

| Game | Program | Model | Memory | Video | Sound and MIDI | Setup | Other |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F-117A Nighthawk Stealth Fighter 2.0 | `F117.COM` | 386DX-33 |  |  | MT-32 | `SETUP.EXE` |  |
| F-14 Tomcat | `TC.EXE` |  |  |  |  |  |  |
| F-15 Strike Eagle |  | 386SX-20 |  | EGA |  |  | Turbo off |
| F-15 Strike Eagle III | `F15CD\F15.EXE` |  | EMS 768 KB |  |  |  |  |
| F-19 Stealth Fighter | `F19.COM` |  |  |  |  |  |  |
| F-22 Lightning II | `F22\F22.EXE` |  |  |  |  |  |  |
| F40 Pursuit Simulator | `CC2EGA.EXE` |  |  | EGA |  |  |  |
| Fallout | `FALLOUT.EXE` | Pentium 75 | 32 MB |  |  | `SOUND.EXE` |  |
| Fallout | `FALLOUT.EXE` | Pentium 90 | 32 MB |  |  | `SOUND.EXE` |  |
| Family Feud | `MENU.EXE` |  |  |  |  |  |  |
| Fantasy Empires | `FANTASY.EXE` | 386DX-33 |  |  |  | `SOUND.EXE` |  |
| Fantasy General | `EXE\BARENA.EXE` |  |  |  |  | `EXE\SETSOUND.EXE` |  |
| Fellowship of the Ring, The - Part 1 | `FOR1.EXE` |  |  | CGA |  |  |  |
| Ferrari Formula One | `F1.COM` |  |  |  |  |  |  |
| Fields of Glory | `FOG32.EXE` |  |  |  |  |  |  |
| FIFA International Soccer | `FIFA\FIFA.EXE` | Pentium 75 |  |  |  |  |  |
| FIFA Soccer 96 | `FIFA96\FIFA96.EXE` |  |  |  |  |  |  |
| Final Assault | `ASSAULT.COM` | 386SX-20 |  | CGA |  |  | Turbo off |
| The Final Crusade Of Kroz | `CRUSADE.EXE` |  |  |  |  |  |  |
| Final DOOM: The Plutonia Experiment | `PLUTONIA\FINAL.EXE` |  |  |  | General MIDI | `SETUP.EXE` | Network card |
| Final Doom: The Plutonia Experiment | `DOOM2.EXE` |  |  |  | General MIDI | `SETUP.EXE` | Network card |
| Final DOOM: TNT Evilution | `TNT\FINAL.EXE` |  |  |  | General MIDI | `SETUP.EXE` | Network card |
| Final Doom: TNT Evilution | `DOOM2.EXE` |  |  |  | General MIDI | `SETUP.EXE` | Network card |
| Fire & Ice | `FIRE.EXE` |  |  |  |  |  |  |
| Flames of Freedom | `FLAMES.EXE` |  |  |  |  |  |  |
| Flashback | `PLAY.BAT` |  |  |  |  | `SETUP.EXE` |  |
| Flashback - The Quest for Identity | `D:\FB.EXE` |  |  |  |  |  |  |
| Fleet Defender | `F14.COM` |  | EMS |  |  |  |  |
| Flight of the Intruder | `EFLIGHT.EXE` |  |  | EGA |  |  |  |
| Flight Unlimited | `GENPILE\FLIGHT.EXE` |  |  |  |  | `D:\CDROM\UVCONFIG.EXE` |  |
| Floor 13 | `FLOOR13.EXE` |  |  |  |  |  |  |
| Flying Tigers (Shareware) | `TGR.EXE` |  |  |  |  |  |  |
| The Fool's Errand | `F.EXE` | 386SX-20 |  |  |  | `INSTALL.EXE` | Turbo off |
| The Fool's Errand (Finale) | `FINALE.EXE` | 386SX-20 |  |  |  | `INSTALL.EXE` | Turbo off |
| The Fool's Errand (Prologue) | `PROLOGUE.EXE` | 386SX-20 |  |  |  | `INSTALL.EXE` | Turbo off |
| Forgotten Realms: Unlimited Adventures | `CKIT.EXE` |  |  |  | MT-32 | `INSTALL.EXE` |  |
| Formula One | `F1.EXE` |  |  |  |  |  | No joystick |
| The Four Crystals of Trazere | `LBOOT.EXE` |  |  |  |  |  |  |
| Fragile Allegiance | `FRAGILE.EXE` |  |  |  |  |  |  |
| Freddy Pharkas, Frontier Pharmacist | `SIERRA.EXE` |  |  |  |  |  |  |
| Frederik Pohl's Gateway | `GATE.EXE` |  |  |  |  |  |  |
| Frontier: Elite II | `FRONTIER.EXE` |  | EMS 768 KB |  |  |  |  |
| Full Throttle | `THROTTLE\THROTTLE.EXE` |  |  |  |  |  |  |
| Fury of the Furries | `FURY.EXE` |  |  |  |  |  |  |

### G

| Game | Program | Model | Memory | Video | Sound and MIDI | Setup | Other |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Gabriel Knight: Sins of the Fathers | `SIERRA.EXE` | 486DX4-100 |  |  |  |  |  |
| Galacta - The Battle for Saturn | `GAME.EXE` |  |  |  |  |  |  |
| Galactix | `GX1.EXE` |  |  |  |  |  |  |
| The Games - Summer Challenge | `SUMMER.EXE` |  |  |  |  |  |  |
| The Games - Winter Challenge | `WINTER.EXE` |  |  |  |  |  |  |
| Gary Grigsby's Pacific War | `PAC.EXE` |  |  |  |  |  |  |
| Gary Grigsby's War in Russia | `WIR2.EXE` |  |  |  |  |  |  |
| Gateway to the Savage Frontier | `GO.BAT` |  |  |  |  |  |  |
| GATO | `GATO1.EXE` | 386SX-20 |  | CGA |  |  | Turbo off |
| Gauntlet | `GAUNTLET.EXE` |  |  | EGA |  |  |  |
| Genghis Khan II - Clan of the Grey Wolf | `KOEI.COM` |  |  |  |  |  |  |
| Gettysburg | `GETBRG.EXE` |  |  |  |  |  |  |
| Gettysburg - The Turning Point | `START.EXE` |  |  | CGA |  |  |  |
| Ghostbusters II | `GBII.COM` |  |  |  |  |  |  |
| Ghosts 'N Goblins | `GHOST.EXE` |  |  | EGA |  |  |  |
| Giana Sisters | `GIANA.EXE` |  |  |  |  |  |  |
| Global Conquest | `CONQUEST.EXE` |  |  |  |  |  |  |
| Global Domination | `GLOBAL.EXE` |  |  |  | MT-32 |  |  |
| God of Thunder | `GOT.EXE` |  |  |  |  |  |  |
| Golden Axe | `GOLD.EXE` |  |  |  |  |  |  |
| Gorillas | `QBASIC.EXE` |  |  |  |  |  |  |
| Grand Prix 2 | `GP2\GP2.EXE` |  |  |  |  |  |  |
| Grand Prix Circuit | `GP.EXE` |  |  | EGA |  |  |  |
| Grand Prix Unlimited | `GPU.EXE` |  |  |  |  |  |  |
| Grand Theft Auto | `gtados\GTA8.EXE` | Pentium 133 | 16 MB | 3dfx program |  | `gtados\K.EXE` |  |
| Great Naval Battles Vol I - North Atlantic 1939-1943 | `GNBNA.BAT` |  |  |  |  |  |  |
| Great Naval Battles Vol II - Guadalcanal 1942-43 | `GNBG.EXE` |  |  |  |  |  |  |
| Gunboat | `GB.EXE` |  |  |  |  |  |  |
| Gunship | `GUNSHIP\GS\RUNGS.COM` | 486SX-33 |  | EGA |  |  |  |
| Gunship 2000 | `MPS\GS2000CD\GS2000.COM` | 386DX-33 |  |  | MT-32 | `MPS\GS2000CD\SETUP.EXE` |  |

### H

| Game | Program | Model | Memory | Video | Sound and MIDI | Setup | Other |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Halloween Harry | `HARRY.EXE` |  |  |  |  |  |  |
| Hard Drivin' | `HARD.EXE` |  |  |  |  |  |  |
| HardBall III | `HARDBALL.EXE` |  |  |  |  |  |  |
| Harpoon II - Admiral's Edition | `HARPOON2.EXE` |  |  |  |  |  |  |
| Harrier Jump Jet | `HARR.COM` |  |  |  |  |  |  |
| Heart of China | `HOC.EXE` |  |  |  |  |  |  |
| Heimdall | `HEIMDALL.EXE` |  |  |  | MT-32 |  |  |
| Helious | `HELIUS.EXE` |  |  |  |  |  |  |
| Helious 2 | `HELIUS2.EXE` |  |  |  |  |  |  |
| Hell - A Cyberpunk Thriller | `HELL\HELL.COM` |  | EMS |  |  |  |  |
| Hellcat Ace |  |  |  | CGA |  |  |  |
| Heretic | `HERETIC.EXE` |  |  |  | General MIDI | `SETUP.EXE` | Network card |
| Heretic: Shadow of the Serpent Riders | `HERETIC.EXE` |  |  |  | General MIDI | `SETUP.EXE` | Network card |
| Hero Quest | `HERO.EXE` |  |  |  |  |  |  |
| Heroes of Might and Magic | `HEROES.EXE` |  |  |  | General MIDI | `SETUP.EXE` |  |
| Heroes of Might and Magic 2: Gold | `HEROES2.EXE` |  |  |  | General MIDI | `INSTALL.EXE` |  |
| Heroes of the Lance | `START.EXE` | 386SX-20 |  |  |  |  | Turbo off |
| Hexen: Beyond Heretic | `HEXEN.EXE` |  |  |  | General MIDI | `SETUP.EXE` | Network card |
| Hexen: Deathkings of the Dark Citadel | `HEXENDK.EXE` |  |  |  | General MIDI | `SETUP.EXE` | Network card |
| Hexen II | `H2DOS.EXE` | Pentium 133 | 64 MB |  |  |  |  |
| Hexen II Mission Pack: Portal of Praevus | `H2DOS.EXE` | Pentium 133 | 64 MB |  |  |  |  |
| Hexxagon (Shareware) | `HEXX.EXE` |  |  |  |  |  |  |
| Hidden Agenda | `AGENDA.COM` |  |  |  |  |  |  |
| Hillsfar | `MAIN.EXE` |  |  | EGA |  |  |  |
| Hired Guns | `EXECUTE\HGMAIN.EXE` |  | EMS |  | MT-32 |  |  |
| Historyline 1914-1918 | `HL\HL14-18.EXE` |  |  |  |  |  |  |
| The Hitchhiker's Guide to the Galaxy | `HITCHHIK.COM` |  |  |  |  | `SETUP.EXE` |  |
| The Hobbit | `HOBBIT.COM` |  |  |  |  |  |  |
| Hocus Pocus | `HOCUS.EXE` | 386SX-20 |  |  | General MIDI | `SETUP.EXE` |  |
| Holiday Lemmings | `VGALEMMI.EXE` |  |  |  |  |  |  |
| Home Alone | `HA.EXE` |  |  |  | MT-32 |  |  |
| Hook | `HOOK.EXE` |  |  |  |  |  |  |
| Hovertank 3-D | `START.EXE` |  |  |  |  |  |  |
| Hoyle Classic Card Games | `SIERRA.EXE` |  |  |  |  |  |  |
| Hoyle Official Book of Games: Volume 3 | `SIERRA.BAT` |  |  |  | MT-32 | `INSTALL.EXE` |  |
| Hugo 3 |  |  |  |  |  |  |  |
| Hugo's House of Horrors | `HHH.EXE` |  |  | EGA |  |  |  |
| The Hunt for Red October | `HFROVGA.EXE` |  |  |  |  |  |  |
| Hyperspeed | `HYPERSPD.EXE` |  |  |  |  |  |  |

### I

| Game | Program | Model | Memory | Video | Sound and MIDI | Setup | Other |
| --- | --- | --- | --- | --- | --- | --- | --- |
| I Have No Mouth, and I Must Scream | `S.EXE` |  |  |  | General MIDI | `DRIVERS\SETSOUND.EXE` |  |
| Igor - Objective Uikokahonia | `IGOR.EXE` |  |  |  |  |  |  |
| Ikari Warriors | `IKARI.COM` |  |  | EGA |  |  |  |
| The Immortal | `IMMORTAL.COM` |  |  |  |  |  |  |
| Imperium Galactica | `IMPERIUM.EXE` | Pentium 75 |  |  |  | `INSTALL.EXE` |  |
| Impossible Mission II | `IM.COM` |  |  |  |  |  |  |
| The Incredible Machine | `TIM.EXE` |  |  |  |  |  | Serial mouse |
| The Incredible Machine 2 | `TIM2.EXE` |  | EMS 256 KB |  | MT-32 |  |  |
| Indiana Jones and the Fate of Atlantis | `ATLANTIS.EXE` |  |  |  | MT-32 |  |  |
| Indiana Jones and the Last Crusade | `INDY256.EXE` |  |  |  |  |  |  |
| Indiana Jones and the Last Crusade | `INDY3\INDY3.EXE` |  |  |  |  |  |  |
| Indiana Jones and the Temple of Doom | `INDY.EXE` |  |  | EGA |  |  |  |
| Indianapolis 500 The Simulation | `INDY.EXE` |  |  |  |  |  |  |
| IndyCar Racing | `INDYCAR.EXE` |  |  |  |  |  |  |
| IndyCar Racing II | `INDYCAR.EXE` |  |  |  |  |  |  |
| International Sensible Soccer | `SOCCER\SOC_K.EXE` | 386DX-33 |  |  |  |  |  |
| Into the Eagle's Nest | `MAIN.EXE` |  |  | EGA |  |  |  |
| Invaders 1978 | `INV78.EXE` |  |  |  |  |  |  |
| Ironman Ivan Stewart's Super Off Road | `GAME.EXE` |  |  |  |  | `SETUP.EXE` |  |
| Ishar - Legend of the Fortress | `START.EXE` | 386DX-33 |  |  |  |  |  |
| Ishar 2 - Messengers of Doom | `START.EXE` | 386DX-33 |  |  |  |  |  |
| Ishar 3 - The Seven Gates of Infinity | `START.EXE` | 386DX-33 |  |  |  |  |  |
| Ishar 3: The Seven Gates of Infinity | `START.EXE` |  |  |  |  |  |  |
| The Island of Dr. Brain | `SIERRA.EXE` | 486SX-33 |  |  |  | `INSTALL.EXE` |  |
| It Came from the Desert | `HUGE.EXE` | 386DX-33 |  |  |  |  |  |

### J

| Game | Program | Model | Memory | Video | Sound and MIDI | Setup | Other |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Jack in the Dark | `JACK\INDARK2.EXE` | 386DX-33 |  |  |  | `JACK\INSTALL.EXE` |  |
| Jack Nicklaus' Greatest 18 Holes of Major Championship Golf | `GOLFE.EXE` |  |  | EGA |  |  |  |
| Jagged Alliance | `JA.EXE` |  |  |  |  | `SETSOUND.EXE` |  |
| James Pond 2 - Codename - RoboCod | `ROBOCOD.EXE` |  |  |  |  |  |  |
| Jazz Jackrabbit | `JAZZ.EXE` |  |  |  |  |  |  |
| Jazz Jackrabbit CD-ROM Version | `JAZZ.EXE` |  |  |  |  | `SETUP.EXE` |  |
| Jazz Jackrabbit: Holiday Hare | `JAZZ.EXE` |  |  |  |  | `SETUP.EXE` |  |
| Jazz Jackrabbit Holiday Hare '95 | `JAZZ.EXE` |  |  |  |  | `SETUP.EXE` |  |
| Jet Set Willy PC | `JSW.EXE` |  |  |  |  | `JSW.EXE` |  |
| JetFighter II Operation Lighting Storm | `JF2.EXE` |  |  |  |  |  |  |
| JetFighter The Adventure | `JF.EXE` |  |  |  |  |  |  |
| Jetpack | `JETPACK.EXE` |  |  |  |  |  |  |
| Jill of the Jungle | `JILL1.EXE` | 486SX-33 |  |  |  |  |  |
| Jill of the Jungle | `JJFILE1.EXE` | 486SX-33 |  |  |  |  |  |
| Jill of the Jungle: Jill Goes Underground | `JILL2.EXE` | 486SX-33 |  |  |  |  |  |
| Jill of the Jungle: Jill Goes Underground | `JJFILE2.EXE` | 486SX-33 |  |  |  |  |  |
| Jill of the Jungle: Jill Saves the Prince | `JILL3.EXE` | 486SX-33 |  |  |  |  |  |
| Jill of the Jungle: Jill Saves the Prince | `JJFILE3.EXE` | 486SX-33 |  |  |  |  |  |
| Jimmy Connors Pro Tennis Tour | `PTT2.EXE` |  |  |  |  |  |  |
| John Madden Football | `MFB.EXE` |  |  |  |  |  |  |
| Jones in the Fast Lane | `D:\SCIDHUV.EXE` |  |  |  |  |  |  |
| Jordan vs Bird - One on One | `1ON1.EXE` |  |  |  |  |  |  |
| Joust | `JOUST.COM` | 386SX-20 | No memory manager | CGA |  |  | Turbo off |
| J.R.R. Tolkien's The Lord of the Rings Vol 1 | `LORD-CD\GAME\TITLE.EXE` |  | EMS |  |  |  |  |
| JRR Tolkien's War in Middle Earth | `LORD.EXE` |  |  | EGA |  |  |  |
| Jump 'n Bump | `JUMPBUMP.EXE` |  |  |  |  |  |  |
| Jumpman | `JUMPMAN.EXE` |  |  | CGA |  |  |  |
| Jumpman Lives | `JL.EXE` |  |  |  |  |  |  |
| Jumpman Lives | `JMAN2.EXE` | 386DX-33 |  |  |  |  |  |
| Jungle Strike | `JUNGLE.EXE` |  | EMS |  |  |  |  |
| Jurassic Park | `JP\JP.EXE` |  | EMS |  |  |  |  |

### K

| Game | Program | Model | Memory | Video | Sound and MIDI | Setup | Other |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Kampfgruppe | `START.EXE` |  |  | CGA |  |  |  |
| Karateka | `KARATEKA.EXE` |  |  | CGA |  |  |  |
| Ken's Labyrinth | `KENSBFIX.EXE` |  |  |  |  |  |  |
| Kick Off 2 | `PROG.EXE` |  |  | EGA |  |  |  |
| Kiloblaster Trilogy | `KILO.BAT` |  |  |  |  |  |  |
| Kingdom Of Kroz | `KINGDOM.COM` |  |  |  |  |  |  |
| Kingdom Of Kroz 2 | `KINGDOM.EXE` |  |  |  |  |  |  |
| King's Bounty | `KB.EXE` |  |  |  |  |  |  |
| King's Quest | `KQ1.COM` |  |  | EGA |  |  |  |
| King's Quest 2 - Romancing the Throne | `SIERRA.COM` |  |  | EGA |  |  |  |
| King's Quest III: To Heir Is Human | `KQ3.COM` | 386DX-33 |  | EGA |  |  |  |
| King's Quest III: To Heir Is Human | `SIERRA.COM` |  |  | EGA |  |  |  |
| King's Quest IV: The Perils of Rosella | `SCIV.EXE` |  |  |  | MT-32 |  |  |
| King's Quest V: Absence Makes the Heart Go Yonder | `SIERRA.EXE` |  | EMS 1024 KB |  | MT-32 |  |  |
| King's Quest VI: Heir Today, Gone Tomorrow | `SIERRA.EXE` |  |  |  |  |  |  |
| King's Quest VII - The Princeless Bride | `SIERRA.EXE` |  |  |  |  |  |  |
| KKND - Krush, Kill 'N' Destroy | `KKND\KKND.EXE` |  | 16 MB |  |  |  |  |
| Klax | `KLAX.EXE` |  |  |  |  |  |  |
| Knights of the Sky | `KNIGHTS.COM` |  |  |  |  |  |  |

### L

| Game | Program | Model | Memory | Video | Sound and MIDI | Setup | Other |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Lakers versus Celtics and the NBA Playoffs | `BBALL.EXE` |  |  | EGA |  |  |  |
| Lamborghini - American Challenge | `LAC.EXE` |  |  |  |  |  |  |
| Lands of Lore: Guardians of Destiny | `LOLG.EXE` | Pentium 133 | 32 MB |  |  | `SETUP.EXE` |  |
| Lands of Lore: The Throne of Chaos | `LOLCD.EXE` |  | EMS 1024 KB |  | MT-32 | `SETUP.EXE` |  |
| Laser Squad | `LASER.EXE` |  |  |  | MT-32 |  |  |
| Last Ninja 2 - Back with a Vengeance | `NINJA.COM` |  |  | EGA |  |  |  |
| Laura Bow 1 - The Colonel's Bequest | `SIERRA.COM` |  |  | EGA |  |  |  |
| Laura Bow in The Dagger of Amon Ra | `SIERRA.EXE` | 486SX-33 |  |  |  | `INSTALL.EXE` |  |
| Leather Goddesses of Phobos 2 | `MADE.EXE` |  |  |  |  |  |  |
| Legacy - Realm of Terror | `LEGSHIP.EXE` |  | EMS 2048 KB, EMS |  | MT-32 |  |  |
| Legacy of the Ancients | `MENU.EXE` |  |  |  |  |  |  |
| Leisure Suit Larry 1: In the Land of the Lounge Lizards | `SCIDHUV.EXE` | 386DX-33 |  |  | General MIDI | `INSTALL.EXE` |  |
| Leisure Suit Larry 3: Passionate Patti in Pursuit of the Pulsating Pectorals | `SCIV.EXE` | 386DX-33 |  | EGA | MT-32 | `INSTALL.EXE` |  |
| Leisure Suit Larry 5: Passionate Patti Does a Little Undercover Work | `SCIDHUV.EXE` | 386DX-33 |  |  | General MIDI | `INSTALL.EXE` |  |
| Leisure Suit Larry 6: Shape Up or Slip Out! | `SIERRA.EXE` |  |  |  | General MIDI | `INSTALL.EXE` |  |
| Leisure Suit Larry Goes Looking for Love (In Several Wrong Places) | `SCIV.EXE` | 386DX-33 |  | EGA | MT-32 | `INSTALL.EXE` |  |
| Leisure Suit Larry in the Land of the Lounge Lizards | `SIERRA.COM` | 386SX-20 |  | EGA |  |  |  |
| Leisure Suit Larry's Casino | `SCIDHUV.EXE` | 486SX-33 |  |  |  |  |  |
| Lemmings | `VGALEMMI.EXE` |  |  |  |  |  |  |
| Lemmings 2 – The Tribes | `L2.EXE` |  | EMS 1024 KB |  |  |  |  |
| LHX Attack Chopper | `LHX.EXE` |  |  |  |  |  |  |
| Liberty or Death | `KOEI.COM` |  |  |  |  |  |  |
| Liero | `LIERO.EXE` |  |  |  |  |  |  |
| Life & Death | `L&D.EXE` |  |  |  |  |  |  |
| Life & Death 2 - The Brain | `LD2.EXE` |  |  |  |  |  |  |
| Lightspeed | `LIGHTSPD.EXE` |  |  |  |  |  |  |
| Links 386 CD | `LINKSPRO\LCD.EXE` |  |  |  |  |  |  |
| Links 386 Pro | `GOLF.BAT` |  |  |  |  | `INSTALL.EXE` |  |
| Links: The Challenge of Golf | `LINKS.BAT` |  |  |  |  |  |  |
| The Lion King | `LIONKING.EXE` |  |  |  |  |  |  |
| Little Big Adventure | `LBA.EXE` |  |  |  |  | `SETUP.EXE` |  |
| Lode Runner | `LODERUN.COM` | 386SX-20 |  | CGA |  |  | Turbo off |
| Lombard RAC Rally | `RALLY.EXE` |  |  | EGA |  |  |  |
| Loom | `D:\LOOM.EXE` |  |  |  |  |  |  |
| Lords of Conquest | `LOC.EXE` |  |  | CGA |  |  |  |
| Lords of the Realm | `LORDS.EXE` |  |  |  |  |  |  |
| Lords of the Realm II | `L2D.EXE` |  |  |  |  |  |  |
| The Lost Adventures Of Kroz | `LOST.EXE` |  |  |  |  |  |  |
| The Lost Vikings | `VIKINGS.EXE` |  |  |  |  |  |  |
| Lotus - The Ultimate Challenge | `LOTUS.EXE` |  |  |  |  |  |  |
| Lucky Luke | `LUCKY.EXE` |  |  |  |  |  |  |

### M

| Game | Program | Model | Memory | Video | Sound and MIDI | Setup | Other |
| --- | --- | --- | --- | --- | --- | --- | --- |
| M1 Tank Platoon | `TANK.COM` |  |  |  |  |  |  |
| Machiavelli the Prince | `PRINCE.EXE` |  |  |  |  |  |  |
| Mad TV | `D:\MTV\MTV.EXE` |  |  |  |  |  |  |
| Magic Carpet Plus | `CARPET.EXE` |  |  |  |  |  |  |
| Magic Pockets | `GAME.EXE` |  |  |  |  |  |  |
| Magiduck | `DUCK.EXE` |  |  |  |  |  |  |
| Major Stryker | `STRYKER.EXE` |  |  |  |  |  |  |
| The Manager | `BMP.EXE` |  |  |  |  |  |  |
| Maniac Mansion | `MANIAC.EXE` |  |  |  |  |  |  |
| Manic Miner PC | `MANIC.EXE` |  |  |  |  |  |  |
| Marble Madness | `MARBLE.COM` | 386SX-20 |  | CGA |  |  | Turbo off |
| Mario Brothers VGA | `MARIO.EXE` | 386SX-20 |  |  |  |  |  |
| Mario's Game Gallery | `MARIO.EXE` |  |  |  | MT-32 | `SETUP.EXE` |  |
| Master of Magic | `MAGIC.EXE` |  | EMS 2765 KB |  |  |  |  |
| Master of Orion | `ORION.EXE` |  | EMS 1040 KB |  |  | `INSTALL.EXE -S` |  |
| Master of Orion II | `ORION2.EXE` |  | 16 MB |  |  | `SETSOUND.EXE` | Network card |
| Math Rescue 1 | `MR1.EXE` |  |  |  |  |  |  |
| Math Rescue 2 | `MR2.EXE` |  |  |  |  |  |  |
| Math Rescue 3 | `MR3.EXE` |  |  |  |  |  |  |
| Mean 18 | `GOLF.EXE` |  |  | EGA |  |  |  |
| MechWarrior | `MW.EXE` |  |  |  |  |  |  |
| MechWarrior 2 Mercenaries | `MERCS\MERCS.EXE` |  |  |  |  |  |  |
| Mega Man 3 | `MM.EXE` | 386SX-20 |  | EGA |  |  | Turbo off |
| Mega Man X | `MMX.BAT` |  |  |  |  | `DRV\SETSOUND.EXE` |  |
| Megafortress | `MEGA.EXE` |  |  |  |  |  |  |
| MegaTraveller 1 - The Zhodani Conspiracy | `TRAV.COM` |  |  |  |  |  |  |
| MegaTraveller 2 - Quest for the Ancients | `MT2.COM` |  |  |  |  |  |  |
| Menzoberranzan | `M.EXE` |  |  |  | General MIDI | `SOUND_PM.EXE` |  |
| Metal Gear | `PLAY.EXE` | 386SX-20 |  | EGA |  |  | Turbo off |
| Micro Machines | `MICRO.COM` |  |  |  |  |  |  |
| Microprose Pro Soccer | `SOCCER.COM` |  |  | EGA |  |  |  |
| Microsoft Flight Simulator | `FLTSIM5\FS5.COM` |  |  |  |  |  |  |
| Microsoft Space Simulator | `SPACESIM.EXE` |  | EMS |  |  | `SETUP.EXE` |  |
| Midwinter | `MIDWINTR.EXE` |  |  |  |  |  |  |
| MiG-29 - Deadly Adversary of Falcon 3.0 | `MIG29.EXE` |  | EMS |  |  |  |  |
| MiG-29 Fulcrum | `MIG-29.EXE` |  |  |  |  |  |  |
| MiG-29M Super Fulcrum | `MIG29M.EXE` |  |  |  |  |  |  |
| Might and Magic - Swords of Xeen | `SWORDS.EXE` |  | 32 MB, EMS 1024 KB |  | MT-32 |  |  |
| Might and Magic 2 - Gates to Another World | `MM2.EXE` | 386DX-33 |  |  |  |  |  |
| Might and Magic: Book One | `MM.EXE` | 386SX-20 |  | EGA |  | `GRAPHSET.EXE` | Turbo off |
| Might and Magic III: Isles of Terra | `MM3.COM` | 386DX-33 |  |  | MT-32 | `INSTALL.EXE` |  |
| Might and Magic IV: Clouds of Xeen | `XEEN.EXE` |  |  |  | MT-32 |  |  |
| Might and Magic: World of Xeen | `XEEN.EXE` | 486SX-33 |  |  | MT-32 | `INSTALL.EXE` |  |
| Might and Magic: World of Xeen (CD) | `WORLD\XEEN.EXE` | 486SX-33 | EMS 1024 KB |  | MT-32 | `WORLD\INSTALL.EXE` |  |
| Miner 2049er | `MINER.EXE` |  |  | CGA |  |  |  |
| Mission Critical | `MISSION.EXE` |  |  |  | General MIDI | `SETSOUND.EXE` |  |
| Mixed-Up Mother Goose | `SCIDHUV.EXE` |  |  |  |  |  |  |
| Monkey Island 2: LeChuck Revenge | `MONKEY2.EXE` |  |  |  | MT-32 |  |  |
| Monkey Island 2: LeChuck's Revenge | `MONKEY2.EXE` | 486SX-33 |  |  | MT-32 |  |  |
| Monster Bash 1 | `BASH1.EXE` |  | EMS 128 KB |  |  |  |  |
| Monster Bash 2 | `BASH2.EXE` |  | EMS 128 KB |  |  |  |  |
| Monster Bash 3 | `BASH3.EXE` |  | EMS 128 KB |  |  |  |  |
| Monty Python's Flying Circus | `PEGA.EXE` |  |  |  |  |  |  |
| Monuments Of Mars 1 | `MARS1.EXE` |  |  |  |  |  | Turbo off |
| Monuments Of Mars 2 | `MARS2.EXE` |  |  |  |  |  | Turbo off |
| Monuments Of Mars 3 | `MARS3.EXE` |  |  |  |  |  | Turbo off |
| Monuments Of Mars 4 | `MARS4.EXE` |  |  |  |  |  | Turbo off |
| Moon Patrol | `PATROL.COM` | 386SX-20 |  |  |  |  | Turbo off |
| Moonmist | `MOONMIST.COM` |  |  |  |  | `SETUP.EXE` |  |
| Moonstone: A Hard Days Knight | `MS.EXE` | 386DX-33 |  |  | MT-32 |  |  |
| Mortal Kombat | `MK1\MK1.EXE` |  |  |  |  |  |  |
| Mortal Kombat 3 | `MK3\MK3.EXE` |  |  |  |  |  |  |
| Motocross | `MOTO.EXE` |  |  |  |  |  |  |
| Mozaik | `MOZAIK.EXE` |  |  |  |  |  |  |
| Ms. Pac-Man | `MSPACMAN.COM` |  |  |  |  |  |  |
| Museum Madness | `MUSEUM.COM` |  |  |  |  |  |  |
| Mystic Towers | `TOWERS.EXE` |  |  |  |  |  |  |

### N

| Game | Program | Model | Memory | Video | Sound and MIDI | Setup | Other |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 'Nam 1965-1975 | `NAM.EXE` |  |  | EGA |  |  |  |
| NASCAR Racing | `NASCAR.EXE` |  |  |  |  |  |  |
| NASCAR Racing 2 | `NASCAR50.EXE` |  | 16 MB |  |  |  |  |
| The Need for Speed | `NFS\TNFS.EXE` |  | 16 MB |  |  |  |  |
| The Need for Speed - Special Edition | `NFSSE\NFS.EXE` | Pentium 75 | 16 MB |  |  |  |  |
| NetHack | `NETHACK.EXE` |  |  |  |  |  |  |
| Network Q RAC Rally | `RALLY.EXE` |  | EMS |  |  |  |  |
| Neuromancer | `NEURO.EXE` | 386DX-33 |  |  |  |  |  |
| New Math Blaster Plus! | `MATH.EXE` |  |  | EGA |  |  |  |
| NHL '94 | `HOCKEY.EXE` |  | EMS 4096 KB |  |  |  |  |
| Ninja Gaiden | `NINJA.EXE` |  |  | EGA |  |  |  |
| Nitemare-3D | `N3D.EXE` |  |  |  |  |  |  |
| No Greater Glory - The American Civil War | `BCOF.EXE` |  |  | EGA |  |  |  |
| Nobunaga's Ambition II | `MAIN.EXE` |  |  | EGA |  |  |  |
| North & South | `NORTH.COM` | 386SX-20 |  | EGA |  |  | Turbo off |
| Nuclear War | `NUKEWAR.EXE` |  |  |  |  |  |  |
| Number Munchers | `NM.EXE` |  |  |  |  |  |  |

### O

| Game | Program | Model | Memory | Video | Sound and MIDI | Setup | Other |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Oh No! More Lemmings | `VGALEMMI.EXE` |  |  |  |  |  |  |
| Oil's Well | `OILSWELL.EXE` |  |  |  |  |  |  |
| One Must Fall 2097 (Shareware) | `OMF.EXE` |  |  |  |  |  |  |
| Operation Frog | `OPFROG.EXE` |  |  |  |  |  |  |
| Operation Wolf | `OPWOLF.COM` |  |  |  |  |  |  |
| Orbiter | `ORBITER.EXE` |  |  | CGA |  |  |  |
| The Oregon Trail | `OREGON.EXE` |  |  |  |  |  |  |
| The Oregon Trail Deluxe | `OREGON.EXE` |  |  |  |  |  |  |
| Out of This World | `WORLD.EXE` |  |  |  |  |  |  |

### P

| Game | Program | Model | Memory | Video | Sound and MIDI | Setup | Other |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Pacific Strike | `PACIFIC.EXE` |  | EMS 4500 KB |  |  |  |  |
| Pac-in-Time | `PAC.EXE` |  | EMS 256 KB |  |  |  |  |
| Paganitzu 1 | `PAGA1.EXE` |  |  |  |  |  |  |
| Paganitzu 2 | `PAGA2.EXE` |  |  |  |  |  |  |
| Paganitzu 3 | `PAGA3.EXE` |  |  |  |  |  |  |
| Paku Paku | `PAKU.EXE` |  |  |  |  |  |  |
| Pang | `BALL.EXE` |  |  |  |  |  |  |
| Panzer Battles | `PZ.EXE` |  |  |  |  |  |  |
| Paperboy 2 | `GAME.EXE` |  |  |  |  |  |  |
| PC Basket 4.5 | `BASKET45.EXE` |  |  |  |  |  |  |
| The Perfect General | `GENERAL.EXE` |  |  |  |  |  |  |
| PGA Tour Golf | `GOLF.EXE` |  |  | EGA |  |  |  |
| Phantasie | `PHANTASI.EXE` |  |  |  |  |  |  |
| Pharaoh's Tomb 1 | `PTOMB1.EXE` |  |  |  |  |  | Turbo off |
| Pharaoh's Tomb 2 | `PTOMB2.EXE` |  |  |  |  |  | Turbo off |
| Pharaoh's Tomb 3 | `PTOMB3.EXE` |  |  |  |  |  | Turbo off |
| Pharaoh's Tomb 4 | `PTOMB4.EXE` |  |  |  |  |  | Turbo off |
| Pinball 2000 | `PD.EXE` |  |  |  |  |  |  |
| Pinball Dreams | `PD.EXE` |  |  |  |  |  |  |
| Pinball Fantasies | `PF.EXE` |  |  |  |  |  |  |
| Pipe Dream | `PIPE.EXE` |  |  | EGA |  |  |  |
| Pirates! | `PIR.EXE` |  |  | EGA |  |  |  |
| Pirates! Gold | `D:\PIRATESG.CD\PIRATESG.EXE` |  | 32 MB |  | MT-32 |  |  |
| Pizza Tycoon | `PT.EXE` |  |  |  |  |  |  |
| Pole Position | `DRIVE.COM` |  |  | CGA |  |  |  |
| Police Quest 1: In Pursuit of the Death Angel | `SCIDHUV.EXE` | 386DX-33 |  |  |  | `INSTALL.EXE` |  |
| Police Quest 2: The Vengeance | `SCIV.EXE` | 386DX-33 |  | EGA | MT-32 |  |  |
| Police Quest 2: The Vengeance | `SCIV.EXE` | 386DX-33 |  | EGA | MT-32 | `INSTALL.EXE` |  |
| Police Quest 3: The Kindred | `SCIDHUV.EXE` | 386DX-33 |  |  | MT-32 | `INSTALL.EXE` |  |
| Police Quest 4: Open Season | `SIERRA.EXE` |  |  |  |  | `INSTALL.EXE` |  |
| Police Quest: In Pursuit of the Death Angel | `PQ.COM` | 386DX-33 |  | EGA |  |  |  |
| Police Quest: SWAT | `SIERRAH.EXE` |  | 16 MB |  |  | `INSTALL.EXE` |  |
| Pool of Radiance | `START.EXE` |  |  | EGA |  |  |  |
| Pools of Darkness | `START.BAT` |  |  |  |  |  |  |
| Popeye 2 | `POPEYE.COM` |  |  |  |  |  |  |
| Populous | `POPULOUS.EXE` | 386DX-33 |  |  | MT-32 |  |  |
| Populous II: Trials of the Olympian Gods | `GO.BAT` | 486SX-33 | EMS 1024 KB |  |  |  |  |
| Ports of Call (Shareware) | `POCUS.EXE` |  |  |  |  |  |  |
| PowerMonger | `GAME.EXE` |  |  |  | MT-32 |  |  |
| Powerslave | `PS.EXE` |  |  |  |  |  |  |
| Prehistorik | `HISTORIK.EXE` |  |  |  |  |  |  |
| Prehistorik 2 | `PRE2.EXE` |  |  |  |  |  |  |
| Press Your Luck | `PSI_PYLP.EXE` | 386SX-20 |  | CGA |  |  | Turbo off |
| The Price is Right | `PRICE.EXE` |  |  |  |  |  |  |
| Prince of Persia | `PRINCE.EXE` |  |  |  | MT-32 |  |  |
| Prince of Persia | `PRINCE.EXE` | 486SX-33 |  |  | MT-32 | `SETUP.EXE` |  |
| Prince of Persia 2: The Shadow and the Flame | `PRINCE.EXE` |  |  |  |  | `SETUP.EXE` |  |
| Princess Maker 2 | `PM2.EXE` |  |  |  |  | `DOSINST.EXE` |  |
| Privateer 2: The Darkening | `DARK.EXE` | Pentium 90 |  |  | General MIDI | `SETSOUND.EXE` |  |
| The Punisher | `PUNISHER.COM` |  |  |  |  |  |  |
| Puyo Puyo 2 | `PP2.COM` |  | EMS |  |  |  |  |
| Puzzle Fun-Pack | `PUZ-MENU.COM` |  |  |  |  |  |  |

### Q

| Game | Program | Model | Memory | Video | Sound and MIDI | Setup | Other |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Qbert | `PCQBERT.EXE` | 386SX-20 |  | CGA |  |  | Turbo off |
| QIX | `QIX.EXE` |  |  |  |  |  |  |
| Quake | `QUAKE.EXE` | Pentium 133 |  |  |  |  | Network card |
| Quake: Dissolution of Eternity | `QUAKE.EXE` | Pentium 133 |  |  |  |  | Network card |
| Quake: Scourge of Armagon | `QUAKE.EXE` | Pentium 133 |  |  |  |  | Network card |
| Quake (Shareware) | `QUAKE.EXE` | Pentium 133 | 16 MB |  |  |  | Network card, No joystick |
| Quarantine | `Q\SKIPIT.EXE` |  |  |  |  |  |  |
| Quest for Glory 2: Trial by Fire | `SCIV.EXE` | 386DX-33 |  | EGA | MT-32 | `INST.EXE` |  |
| Quest for Glory 3: Wages of War | `SIERRA.EXE` | 386DX-33 |  |  |  | `INSTALL.EXE` |  |
| Quest for Glory: Hero's Quest (EGA) | `SCIV.EXE` | 386DX-33 |  | EGA | MT-32 | `INSTALL.EXE` |  |
| Quest for Glory IV: Shadows of Darkness | `SIERRA.EXE` | 386DX-33 |  |  |  | `INSTALL.EXE` |  |
| Quest for Glory: So You Want To Be A Hero (VGA) | `SCIDHUV.EXE` | 386DX-33 | EMS 1024 KB |  |  | `INSTALL.EXE` |  |
| Questron II | `START.EXE` | 386SX-20 |  | EGA |  |  | Turbo off |

### R

| Game | Program | Model | Memory | Video | Sound and MIDI | Setup | Other |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Race Drivin' | `RACEVGA.EXE` |  |  |  |  |  |  |
| Radix - Beyond the Void | `RADIX.EXE` |  |  |  |  |  |  |
| Rampage | `RAMPAGE.EXE` |  |  | EGA |  |  |  |
| Rampart | `RAMPART.EXE` |  |  |  |  |  |  |
| Raptor - Call Of The Shadows | `RAP.EXE` |  |  |  | General MIDI | `SETUP.EXE` |  |
| Ravenloft: Stone Prophet | `PROPHET\SP.EXE` |  |  |  | General MIDI | `PROPHET\SOUND_PM.EXE` |  |
| Ravenloft: Strahd's Possession | `RLOFT\R.EXE` |  |  |  | General MIDI | `RLOFT\SINSTALL.EXE` |  |
| Rayman | `RAYMAN\RAYMAN.EXE` |  |  |  |  |  |  |
| Reach for the Stars - The Conquest of the Galaxy | `RFTS.EXE` |  |  | EGA |  |  |  |
| Realm of Thor | `REALM.EXE` | 386DX-33 |  |  |  |  |  |
| Realms of Arkania 3: Shadows over Riva | `RIVA.EXE` |  | 16 MB |  |  | `DATA\SETUP.EXE` |  |
| Realms of Arkania: Blade of Destiny | `BLADEM.EXE` | 486SX-33 | EMS 1024 KB |  | MT-32 | `SOUNDSET.EXE` |  |
| Realms of Arkania: Star Trail | `STAR.EXE` | 486SX-33 | EMS 1024 KB |  |  | `SOUND.BAT` |  |
| Realms Of Chaos | `ROC.EXE` |  |  |  | General MIDI | `SETUP.EXE` |  |
| Red Baron | `RB.EXE` |  |  |  |  | `INST.EXE` |  |
| Red Storm Rising | `REDSTORM.COM` |  |  |  |  |  |  |
| Redneck Rampage | `REDNECK\RR.EXE` |  | 16 MB |  |  |  |  |
| Redneck Rampage Rides Again | `RIDES\RA.EXE` |  | 16 MB |  |  |  |  |
| Renegade - Battle for Jacob's Star | `RENEGADE\R.EXE` |  |  |  |  |  |  |
| Rescue Rover | `ROVER.EXE` |  |  | EGA |  |  |  |
| Rescue Rover 2 | `ROVER2.EXE` |  |  | EGA |  |  |  |
| Return of the Phantom | `OPERA.COM` |  | EMS |  |  |  |  |
| Return To Kroz | `RETURN.EXE` |  |  |  |  |  |  |
| Return to Zork | `MADECD.EXE` |  |  |  |  |  |  |
| Revenge of Thor | `REVENGE.EXE` | 386DX-33 |  |  |  |  |  |
| Rick Dangerous | `RICK.COM` |  | No memory manager | EGA |  |  |  |
| Rise of the Dragon | `DRAGON.EXE` |  |  |  |  |  |  |
| Rise of the Triad - The Hunt Begins | `ROTT.EXE` |  |  |  |  |  |  |
| Rise of the Triad: Dark War | `ROTT.EXE` |  |  |  | General MIDI | `SETUP.EXE` | Network card |
| Road Runner | `ROAD.EXE` |  |  | EGA |  |  |  |
| RoboCop | `ROBOCOP.EXE` |  |  | EGA |  |  |  |
| RoboCop 3 | `START.EXE` |  |  |  |  |  |  |
| Rockstar | `ROCKSTAR.EXE` |  |  |  |  |  |  |
| Rogue | `ROGUE.EXE` |  |  | CGA |  |  |  |
| Romance of the Three Kingdoms | `MAIN.EXE` |  |  | CGA |  |  |  |
| Romance of the Three Kingdoms II | `RTK2.COM` |  |  | EGA |  |  |  |
| Romance of the Three Kingdoms III - Dragon of Destiny | `KOEI.COM` |  |  |  |  |  |  |

### S

| Game | Program | Model | Memory | Video | Sound and MIDI | Setup | Other |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Sam and Max Hit the Road | `SAMNMAX.EXE` |  |  |  |  | `SETMUSE.EXE` |  |
| Save Larisa | `SVLARISA.EXE` |  |  |  |  |  |  |
| Scorched Earth (Shareware) | `SCORCH.EXE` |  |  |  |  |  |  |
| Scorched Planet | `SPLANET\SPLANET.EXE` |  | 16 MB |  |  |  |  |
| Seal Team | `ST.EXE` |  | EMS 2048 KB, EMS |  |  |  |  |
| Secret Agent 1 | `SAM1.EXE` |  |  |  |  |  |  |
| Secret Agent 2 | `SAM2.EXE` |  |  |  |  |  |  |
| Secret Agent 3 | `SAM3.EXE` |  |  |  |  |  |  |
| The Secret Island of Dr. Quandary | `QISLAND.EXE` |  |  |  |  |  |  |
| The Secret of Monkey Island | `MONKEY.EXE` |  |  |  | MT-32 |  |  |
| The Secret of Monkey Island (EGA) | `MONKEY.EXE` | 386DX-33 |  |  |  |  |  |
| Secret of the Silver Blades | `START.EXE` |  |  | EGA |  |  |  |
| Secret Weapons of the Luftwaffe | `SWOTL.EXE` |  |  |  |  |  |  |
| Sega Outrun PC DOS Version | `OUTRUN.EXE` |  |  | EGA |  |  |  |
| Sensible World of Soccer | `SWOS\SWS.EXE` |  |  |  |  |  |  |
| Serf City - Life is Feudal | `SETT.EXE` |  |  |  |  |  |  |
| The Settlers II Gold Edition | `S2.EXE` |  | 16 MB |  | General MIDI | `SETUP.EXE` |  |
| Seven Cities of Gold | `7CITIES.EXE` |  |  |  |  |  |  |
| Shadow Sorcerer | `SS.BAT` | 386SX-20 |  |  | MT-32 |  |  |
| Shadow Warrior | `SW.EXE` | Pentium 133 | 32 MB |  | General MIDI | `SETUP.EXE` | Network card |
| Shadow Warrior: Twin Dragon | `DRAGON\SW.EXE` | Pentium 133 | 32 MB |  | General MIDI | `DRAGON\SETUP.EXE` | Network card |
| Shadow Warrior: Twin Dragon | `SW.EXE` | Pentium 133 | 32 MB |  | General MIDI | `SETUP.EXE` | Network card |
| Shadow Warrior: Wanton Destruction | `SW.EXE` | Pentium 133 | 32 MB |  | General MIDI | `SETUP.EXE` | Network card |
| Shadowgate | `SGATE.EXE` |  |  | CGA |  |  |  |
| Shadoworlds | `D:\SW.EXE` |  | EMS 1024 KB |  | MT-32 |  |  |
| Shanghai II - Dragon's Eye | `DE.EXE` |  |  |  |  |  |  |
| Shard of Spring | `START.EXE` |  |  | EGA |  |  |  |
| Sherlock | `SHERLOCK.EXE` |  |  |  |  |  |  |
| Sherlock Holmes - The Case of the Serrated Scalpel | `HOLMES\GAME.EXE` |  |  |  |  |  |  |
| Shinobi | `SH.EXE` |  |  |  |  |  |  |
| Shufflepuck Cafe | `SHUFFLE.COM` |  |  | EGA |  |  |  |
| Shuttle The Space Flight Simulator | `SHUTTLE.EXE` |  |  |  | MT-32 |  |  |
| Sid & Al's Incredible Toons | `TOONS.EXE` |  | EMS 720 KB |  | MT-32 |  |  |
| Sid Meier's Colonization | `COLONIZE\OPENING.EXE` | 386DX-33 | 32 MB, EMS 1024 KB |  |  |  |  |
| Sid Meier's Covert Action | `COVERT.EXE` | 386DX-33 |  |  | MT-32 |  |  |
| Sid Meier's Railroad Tycoon | `RAILS.BAT` |  |  | EGA | MT-32 | `INSTALL.EXE` |  |
| Sid Meier's Railroad Tycoon Deluxe | `RRT.EXE` |  |  |  |  | `INSTALL.EXE` |  |
| Silent Hunter | `SILENT\SH.EXE` |  | 16 MB |  |  |  |  |
| Silent Service | `SSERVICE.EXE` | 386SX-20 |  | VGA |  |  | Turbo off |
| Silent Service II | `SILENT.BAT` |  |  |  | MT-32 |  |  |
| Silpheed | `SIERRA.EXE` |  |  | EGA |  |  |  |
| Silverball | `SILVER.EXE` |  |  |  |  |  |  |
| SimAnt | `SIMANT.EXE` |  |  |  |  | `INSTALL.EXE` |  |
| SimCity | `SIMCITY.EXE` |  |  |  |  |  |  |
| SimCity | `SIMCITY.EXE` |  |  |  |  | `SETTINGS.EXE` |  |
| SimCity 2000 | `SC2K.EXE` |  |  |  |  | `INSTALL.EXE` |  |
| SimCity 2000 CD-ROM Collection | `SC2000.EXE` |  |  |  |  | `INSTALL.EXE` |  |
| SimCity 2000 Special Edition | `SC2K.EXE` | 486SX-33 |  |  |  | `INSTALL.EXE` |  |
| SimCity 2000 Urban Renewal Kit | `SCURK.COM` | 486SX-33 |  |  |  | `INSTALL.EXE` |  |
| SimCity Classic | `SIMCITY.EXE` |  |  |  |  | `SETTINGS.EXE` |  |
| SimCity Classic | `SIMCITY.EXE` |  |  |  | General MIDI | `SETTINGS.EXE` |  |
| SimCity Enhanced CD-ROM | `SCCD.EXE` |  |  |  |  | `SCSETUP.EXE` |  |
| SimEarth: The Living Planet | `SIMEARTH.EXE` |  |  |  |  |  |  |
| SimFarm | `SIMFARM.EXE` |  |  |  |  | `INSTALL.EXE` |  |
| SimHealth | `HEALTH.EXE` |  |  |  | MT-32 | `INSTALL.EXE` |  |
| SimLife | `SIMLIFE.BAT` |  |  |  |  | `INSTALL.EXE` |  |
| Simon the Sorcerer | `DOS\RUNVGA.EXE` |  |  |  |  |  |  |
| The Simpsons Arcade Game | `PRG\SIMPSONS.EXE` |  |  |  |  |  |  |
| SimRefinery | `SIMREF.EXE` |  |  |  |  |  |  |
| Ski or Die | `SKI.EXE` |  |  |  |  |  |  |
| The Smurfs | `SMURFS.EXE` |  |  |  |  |  |  |
| Snood | `SNOOD.EXE` |  |  |  |  |  |  |
| The Software Toolworks' Star Wars Chess | `SWC.EXE` |  |  |  | MT-32 |  |  |
| Sokoban | `SKB.EXE` |  |  | CGA |  |  |  |
| Solitile | `SOLITILE.EXE` |  |  |  |  |  |  |
| Solitile | `SOLITILE.EXE` |  |  | EGA |  |  |  |
| Solo Flight | `SOLO.COM` |  |  | CGA |  |  |  |
| Sonic PC | `SONICPC.EXE` |  |  |  |  | `SETUP.EXE` |  |
| Sonic Robo Blast 2 | `SRB2DOS.EXE` | Pentium 200 | 32 MB |  |  |  |  |
| Sopwith | `SOPWITH.EXE` | 386SX-20 |  | CGA |  |  | Turbo off |
| Sorcerian | `SIERRA.EXE` |  |  | EGA |  |  |  |
| Space Hulk | `HULKCD\MAIN.EXE` |  |  |  |  |  |  |
| Space Quest 4: Roger Wilco and the Time Rippers | `SIERRA.EXE` |  |  |  |  |  |  |
| Space Quest I: The Sarien Encounter (AGI) | `SQ.COM` |  |  | EGA |  |  |  |
| Space Quest I: The Sarien Encounter (VGA) | `SCIDHUV.EXE` | 386DX-33 |  |  | MT-32 | `INSTALL.EXE` |  |
| Space Quest I: The Sarien Encounter (VGA) | `VGA\SCIDHUV.EXE` |  |  |  | MT-32 | `VGA\INSTALL.EXE` |  |
| Space Quest II: Vohaul's Revenge | `SIERRA.COM` |  |  | EGA |  |  |  |
| Space Quest III: The Pirates of Pestulon | `SCIV.EXE` |  |  |  | MT-32 |  |  |
| Space Quest V: The Next Mutation | `SIERRA.EXE` |  |  |  |  |  |  |
| Space Quest VI: Roger Wilco in The Spinal Frontier | `SQ6.BAT` |  |  |  |  | `INSTALL.EXE` |  |
| Space Rogue | `SR.EXE` |  |  |  |  |  |  |
| Spear of Destiny | `SPEAR.EXE` | 486SX-33 |  |  |  |  |  |
| Special Forces | `SFORCES.EXE` |  |  |  |  |  |  |
| Speed Racer in The Challenge of Racer X | `SRV10.EXE` |  |  |  |  |  |  |
| Speedball | `EGA.EXE` |  |  | EGA |  |  |  |
| Speedball 2 - Brutal Deluxe | `SB2.EXE` |  |  |  |  |  |  |
| Spellcross | `SPELCROS.EXE` |  | 16 MB |  |  |  |  |
| Spelljammer: Pirates of Realmspace | `SPELLJAM\SJ.EXE` | 386SX-20 | EMS 1024 KB |  | MT-32 | `SPELLJAM\SOUND.EXE` |  |
| Spitfire Ace |  |  |  | CGA |  |  |  |
| Spy Hunter | `SPYHUNT.COM` | 386SX-20 |  | CGA |  |  | Turbo off |
| SSN-21 Seawolf | `688II.EXE` |  | EMS |  |  |  |  |
| Star Control | `STARCON.EXE` |  |  |  | MT-32 | `KEYS.EXE` |  |
| Star Control 2 | `STARCON2.COM` | 386SX-20 |  |  | MT-32 | `KEYS.EXE` |  |
| Star Control 2 Super-Melee | `MELEE.COM` | 386SX-20 |  |  | MT-32 | `KEYS.EXE` |  |
| Star Control III | `SC3.EXE` | Pentium 75 | 32 MB |  | General MIDI | `SETSOUND.EXE` |  |
| Star General | `SGDOS.EXE` |  | 16 MB |  |  | `SOUND.EXE` |  |
| Star Trek: 25th Anniversary Enhanced CD-ROM | `STARTREK.EXE` |  | EMS 1024 KB |  |  | `SETUP.EXE` |  |
| Star Trek The Next Generation - A Final Unity | `STTNG\STTNG.EXE` |  |  |  |  |  |  |
| Star Trek TNG Trivia | `NGT1.EXE` |  |  |  |  |  |  |
| Star Trek Trivia 1 | `Trek1.exe` |  |  |  |  |  |  |
| Star Trek Trivia 10 | `Trek10.exe` |  |  |  |  |  |  |
| Star Trek Trivia 2 | `Trek2.exe` |  |  |  |  |  |  |
| Star Trek Trivia 3 | `Trek3.exe` |  |  |  |  |  |  |
| Star Trek Trivia 4 | `Trek4.exe` |  |  |  |  |  |  |
| Star Trek Trivia 5 | `Trek5.exe` |  |  |  |  |  |  |
| Star Trek Trivia 6 | `Trek6.exe` |  |  |  |  |  |  |
| Star Trek Trivia 7 | `Trek7.exe` |  |  |  |  |  |  |
| Star Trek Trivia 8 | `Trek8.exe` |  |  |  |  |  |  |
| Star Trek Trivia 9 | `Trek9.exe` |  |  |  |  |  |  |
| Star Wars | `STARWARS.EXE` |  |  | CGA |  |  |  |
| Star Wars: Dark Forces | `DARK.EXE` |  |  |  |  | `SETUP.EXE` |  |
| Star Wars: TIE Fighter | `TIE.EXE` |  | EMS 2048 KB |  | General MIDI | `INSTALL.EXE` |  |
| Star Wars: TIE Fighter Collector's CD | `TIE.EXE` |  |  |  | General MIDI | `INSTALL.EXE` | Standard joystick |
| Star Wars: X-Wing | `BWING.EXE` |  | EMS 1024 KB |  |  | `INSTALL.EXE` |  |
| Star Wars: X-Wing Collector's CD | `BWING.EXE` |  | EMS 2500 KB |  |  | `INSTALL.EXE` |  |
| Starflight | `PLAY\STARFLT.COM` | 386SX-20 |  | CGA, Composite |  |  |  |
| Starflight | `PLAY\STARFLT.COM` | 386SX-20 |  | EGA |  |  | Turbo off |
| Starflight 2 | `SF2.BAT` |  |  |  |  |  |  |
| Starglider | `SGLIDER.EXE` |  |  | CGA |  |  |  |
| Starglider 2 | `SG2.EXE` |  |  |  |  |  |  |
| Starlord | `STARLORD\SUPER.EXE` |  |  |  |  |  |  |
| Stormlord | `STRMLORD.COM` | 386SX-20 |  |  |  |  | Turbo off |
| Stormovik - SU-25 Soviet Attack Fighter | `SU25.EXE` |  |  |  |  |  |  |
| Stratego | `STRATEGO.EXE` |  |  |  |  |  |  |
| Street Rod | `SR.EXE` |  |  |  |  |  |  |
| Street Rod 2 The Next Generation | `SR.EXE` |  |  |  |  |  |  |
| Strife | `STRIFE1.EXE` |  |  |  |  | `SETUP.EXE` | Network card |
| Strike Commander | `SC\SCCD.EXE` |  | EMS |  |  |  | No joystick |
| Striker | `STRIKER.EXE` |  |  |  |  |  |  |
| Stronghold: Kingdom Simulator | `STRONG.EXE` | 386DX-33 |  |  | MT-32 |  |  |
| S.T.U.N. Runner | `STUN.EXE` |  |  |  |  |  |  |
| Stunt Driver | `STUNT.EXE` |  |  |  |  |  |  |
| Stunt Island | `STUNT.EXE` |  |  |  | MT-32 | `INSTALL.EXE -S` |  |
| Stunt Track Racer | `STUNTEGA.COM` |  |  | EGA |  |  |  |
| Stunts | `STUNTS.COM` |  |  |  |  |  |  |
| Su-27 Flanker | `SU27DOS.EXE` |  |  |  |  |  |  |
| Suburban Commando | `COMMANDO.EXE` |  |  |  |  |  |  |
| Subwar 2050 | `SUBWAR\SW.EXE` |  | EMS |  | MT-32 |  |  |
| The Summoning | `SUMMON.COM` | 386DX-33 |  |  | MT-32 | `SETUP.COM` |  |
| Supaplex | `SUPAPLEX.EXE` |  |  |  |  |  |  |
| Super C | `PLAY.BAT` | 386DX-33 |  | EGA |  |  |  |
| Super Hang-On | `SHANGON.EXE` | 386SX-20 |  |  |  |  | Turbo off |
| Super Mario World DX | `SMWDX.EXE` | Pentium 166 |  |  |  | `SETUP.EXE` |  |
| Super Munchers - The Challenge Continues... | `SM.EXE` |  |  |  |  |  |  |
| Super Solvers Challenge of the Ancient Empires | `AEPROG.EXE` |  |  | EGA |  |  |  |
| Super Solvers Gizmos and Gadgets | `SSG.EXE` |  |  |  |  |  |  |
| Super Solvers Midnight Rescue | `SSR.EXE` |  |  | EGA |  |  |  |
| Super Solvers Operation Neptune | `ON.EXE` |  |  | EGA |  |  |  |
| Super Solvers OutNumbered | `SSO.EXE` |  |  |  |  |  |  |
| Super Solvers Treasure Cove | `COVE.EXE` |  |  |  |  |  |  |
| Super Solvers Treasure MathStorm | `TMPROG.EXE` |  |  |  |  |  |  |
| Super Solvers Treasure Mountain | `SST.EXE` |  |  |  |  |  |  |
| Super Tetris | `SUPERTET.EXE` |  |  |  |  |  |  |
| Superfrog | `SF.EXE` |  |  |  |  |  |  |
| SuperKarts | `KART.EXE` |  |  |  |  |  |  |
| SuperNova | `NOVA.COM` |  |  |  |  |  |  |
| Sword of Aragon | `SWORD.EXE` |  |  | EGA | MT-32 |  |  |
| Syndicate | `MAIN.EXE` |  |  |  |  |  |  |
| Syndicate: American Revolt | `MAIN.EXE` | 386DX-33 |  |  |  |  |  |
| Syndicate Plus | `SYND.EXE` | 386DX-33 |  |  |  |  |  |
| Syndicate Wars | `SWARS\MAIN.EXE` |  |  |  | General MIDI | `SWARS\SETSOUND.EXE` |  |
| System Shock | `SSHOCK.EXE` |  | 32 MB |  | General MIDI | `INSTALL.EXE` |  |
| System Shock (CD) | `SSHOCK\CDSHOCK.EXE` |  | 32 MB |  | General MIDI | `SSHOCK\INSTALL.EXE` |  |

### T

| Game | Program | Model | Memory | Video | Sound and MIDI | Setup | Other |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Taco Bell: Tasty Temple Challenge | `TEMPLE.BAT` | Pentium 133 | 16 MB |  |  |  |  |
| Tank Wars | `TANK.EXE` |  |  |  |  |  |  |
| Tapper | `TAPPER.COM` |  |  |  |  |  |  |
| Task Force 1942 | `TF.EXE` |  | EMS |  |  |  |  |
| Teenage Mutant Ninja Turtles | `TMNTEGA.EXE` |  |  | EGA |  |  |  |
| Teenage Mutant Ninja Turtles - Manhattan Missions | `TMNT2EGA.EXE` |  |  | EGA |  |  |  |
| TeenAgent | `TEENAGNT.EXE` |  |  |  |  |  |  |
| Temple Of Kroz | `TEMPLE.EXE` |  |  |  |  |  |  |
| Terminal Velocity | `TV.EXE` |  |  |  |  | `SETUP.EXE` | Network card |
| The Terminator | `TERM.EXE` |  |  |  |  |  |  |
| The Terminator - Future Shock | `SHOCK.EXE` |  |  |  |  |  |  |
| Terminator 2 - Judgment Day | `TERM.EXE` |  |  |  |  |  |  |
| Test Drive | `TD.EXE` |  |  |  |  |  |  |
| Test Drive II - The Collection | `TD2EGA.EXE` |  |  |  |  |  |  |
| Test Drive III The Passion | `TD3.EXE` |  |  |  | MT-32 |  |  |
| Tetris Classic | `TETRISC.EXE` |  |  |  |  |  |  |
| Theme Hospital | `HOSPITAL.EXE` |  |  |  | General MIDI | `SOUND\SETSOUND.EXE` | Network card |
| Theme Park | `GAME\MAIN.EXE` | 386DX-33 | 16 MB |  | General MIDI | `CONFIG\MAIN.EXE` |  |
| Thexder | `THEXDER.COM` |  | No memory manager |  |  |  |  |
| Time Commando | `TIMECO.EXE` | Pentium 75 | 32 MB |  | General MIDI | `SETSOUND.BAT` |  |
| Titus the Fox - To Marrakech and Back | `FOX.COM` |  |  |  |  |  |  |
| Tomb Raider | `TOMBRAID\TOMB.EXE` | Pentium 75 | 16 MB | 3dfx program |  | `TOMBRAID\SETUP.EXE` |  |
| Tongue of the Fatman | `FATMAN.EXE` |  |  |  |  |  |  |
| Toobin' | `TOOBIN.EXE` |  |  |  |  |  |  |
| Toonstruck | `MAIN.EXE` |  |  |  |  | `SETUP.EXE` |  |
| Top Gun | `TOPGUN.EXE` |  |  | CGA |  |  |  |
| Top Gun Danger Zone | `TGIIPVGA.EXE` |  |  |  |  |  |  |
| Top Gun: Fire at Will | `TOPGUN\TOPGUN.EXE` |  |  |  |  | `TOPGUN\SETUP.EXE` |  |
| Tornado Operation Desert Storm | `D:\TORNADO.CD\AMP\AMP.EXE` |  | 16 MB, Upper memory |  | MT-32 |  |  |
| Total Carnage | `CARNAGE.EXE` |  | EMS |  |  |  |  |
| Tower Toppler | `NEBEGA.EXE` |  |  | EGA |  |  |  |
| Toyota Celica GT Rally | `RALLY.EXE` |  |  |  |  |  |  |
| Tracon II | `TRACON.EXE` |  |  |  |  |  |  |
| Transarctica | `START.EXE` |  |  |  |  |  |  |
| Transport Tycoon Deluxe | `TTDPATCH.EXE` |  |  |  |  | `INSTALL.EXE` |  |
| Transport Tycoon Deluxe | `TTDX.EXE` |  |  |  |  | `INSTALL.EXE` |  |
| Treasures of the Savage Frontier | `START.BAT` |  | EMS 1024 KB |  |  |  |  |
| Tristan | `TRISTAN.EXE` |  |  |  |  |  |  |
| Trivia Whiz 1 | `TW1.EXE` |  |  |  |  |  |  |
| Trivia Whiz 2 | `TW2.EXE` |  |  |  |  |  |  |
| Trivia Whiz 3 | `TW3.EXE` |  |  |  |  |  |  |
| Trivia Whiz 4 | `TW4.EXE` |  |  |  |  |  |  |
| Trivia Whiz 5 | `TW5.EXE` |  |  |  |  |  |  |
| Trolls | `TROLLS.EXE` |  |  |  |  |  |  |
| Tunnel B1 | `D:\B1.EXE` |  | 16 MB |  |  |  |  |
| Turbo Out Run | `OUTRUN.COM` |  |  |  |  |  |  |
| Twilight - 2000 | `2000.COM` |  |  |  |  |  |  |
| Tyrian 2000 | `TYRIAN.EXE` |  | 32 MB |  | General MIDI | `SETUP.EXE` |  |

### U

| Game | Program | Model | Memory | Video | Sound and MIDI | Setup | Other |
| --- | --- | --- | --- | --- | --- | --- | --- |
| UEFA Champions League 1996-97 | `UEFA\UEFACODE.EXE` | Pentium 75 | 16 MB |  |  |  |  |
| Ugh! | `UGH.EXE` |  |  |  |  |  |  |
| Ultima 0: Akalabeth | `AK.EXE` | 386SX-20 |  |  |  | `SETUP.EXE` | Turbo off |
| Ultima I: The First Age of Darkness | `ULTIMA.EXE` | 386SX-20 |  | EGA |  |  | Turbo off |
| Ultima II: The Revenge of the Enchantress | `ULTIMAII.EXE` | 386SX-20 |  | CGA |  |  | Turbo off |
| Ultima III: Exodus | `ULTIMA.COM` | 386SX-20 |  | CGA |  |  | Turbo off |
| Ultima IV: Quest of the Avatar | `ULTIMA.COM` | 386SX-20 |  | EGA |  |  | Turbo off |
| Ultima Underworld II | `D:\UW2\UW2.EXE` |  | EMS 1024 KB |  | MT-32 | `D:\INSTALL2.EXE` |  |
| Ultima Underworld II: Labyrinth of Worlds | `UW2.EXE` |  | EMS 1024 KB |  | MT-32 | `UWSOUND.EXE` |  |
| Ultima Underworld: The Stygian Abyss | `D:\UW\UW.EXE` |  | EMS 1024 KB |  | MT-32 |  | No joystick |
| Ultima Underworld: The Stygian Abyss | `UW.EXE` | 486SX-33 | EMS 1024 KB |  | MT-32 | `UWSOUND.EXE` | No joystick |
| Ultima V: Warriors of Destiny | `ULTIMA.EXE` | 386SX-20 |  | EGA |  |  |  |
| Ultima VI: The False Prophet | `ULTIMA6.EXE` | 386SX-20 |  |  | MT-32 | `INSTALL.EXE` |  |
| Ultima VII - Serpent Isle | `SERPENT.COM` | 486SX-33 |  |  | MT-32 | `INSTALL.EXE` | MS-DOS |
| Ultima VII: The Black Gate + The Forge of Virtue | `ULTIMA7.COM` | 486SX-33 |  |  | MT-32 | `INSTALL.EXE` | MS-DOS |
| Ultima VIII: Pagan | `U8.EXE` |  |  |  | General MIDI | `INSTALL.EXE` |  |
| Ultima Worlds of Adventure 2: Martian Dreams | `MARTIAN.EXE` |  | EMS 1024 KB |  | MT-32 | `INSTALL.EXE` |  |
| The Ultimate DOOM | `DOOM.EXE` |  |  |  | General MIDI | `SETUP.EXE` | Network card |
| Uncharted Waters | `KOEI.COM` |  |  |  |  |  |  |
| Uncharted Waters 2 - New Horizons | `KOEI.COM` |  |  |  |  |  |  |
| Uninvited | `UNINVITE.EXE` |  |  | CGA |  |  |  |
| Utopia - The Creation of a Nation | `UTOPIA.EXE` |  |  |  |  |  |  |

### V

| Game | Program | Model | Memory | Video | Sound and MIDI | Setup | Other |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Veil of Darkness | `VEIL.COM` |  |  |  |  |  |  |
| Vette! | `VETTE.EXE` |  |  | EGA |  |  |  |
| Volfied | `VOLFIED.EXE` |  |  |  |  |  |  |

### W

| Game | Program | Model | Memory | Video | Sound and MIDI | Setup | Other |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Wacky Wheels | `WW.EXE` | Pentium 75 |  |  | General MIDI | `SETUP.EXE` |  |
| War of the Lance | `WL\START.EXE` | 386SX-20 |  | EGA |  |  | Turbo off |
| Warcraft II - Tides of Darkness | `WAR2.EXE` |  |  |  | General MIDI |  | Network card |
| Warcraft: Orcs and Humans | `WAR.EXE` |  |  |  | General MIDI | `SETUP.EXE` | Network card |
| Warlords II Deluxe | `WAR2.BAT` |  | EMS 5120 KB |  |  | `INSTALL.EXE` |  |
| Wasteland | `WL.EXE` | 486SX-33 |  | EGA |  |  |  |
| Waxworks | `RUNVGA.EXE` |  |  |  | MT-32 | `SETUP.EXE` |  |
| Waxworks | `RUNVGA.EXE` | 386DX-33 |  |  | MT-32 | `SETUP.EXE` |  |
| Ween - The Prophecy | `LOADER.EXE` |  |  |  |  |  |  |
| Weird Dreams | `WEIRD.EXE` |  |  |  |  |  |  |
| Welltris | `WELLTRIS.EXE` |  |  | EGA |  |  |  |
| Wheel of Fortune | `MENU.EXE` |  |  |  |  |  |  |
| Where in Europe is Carmen Sandiego | `CARMEN.EXE` |  |  |  |  |  |  |
| Where in the USA is Carmen Sandiego | `CARMEN.EXE` |  |  | CGA |  |  |  |
| Where in the USA is Carmen Sandiego Deluxe | `CARMEN.EXE` |  |  |  |  |  |  |
| Where in the USA is Carmen Sandiego Enhanced | `CARMEN.EXE` |  |  |  |  |  |  |
| Where in the World is Carmen Sandiego | `CARMEN.EXE` |  |  |  |  |  |  |
| Where in the World is Carmen Sandiego CD | `DELUXE\CARMEN.BAT` |  |  |  |  |  |  |
| Where in the World is Carmen Sandiego Deluxe | `CARMEN.EXE` |  |  |  |  |  |  |
| Where in the World is Carmen Sandiego Enhanced | `CARMEN.EXE` |  |  |  |  |  |  |
| Where in Time is Carmen Sandiego | `CARMEN.EXE` |  |  |  |  |  |  |
| Will Harvey's Zany Golf | `ZANY.COM` |  |  | EGA |  |  |  |
| Williams Arcade Classics | `ARCADE.EXE` |  |  |  |  |  |  |
| Wing Commander | `WC.EXE` | 386SX-20 | EMS 1024 KB |  | MT-32 |  | Standard joystick |
| Wing Commander Armada | `ARMADA\ARMADA.EXE` |  | EMS |  |  |  |  |
| Wing Commander II - Special Operations 1 | `SO1.EXE` | 386DX-33 | EMS 1024 KB |  | MT-32 | `INSTALL1.EXE` |  |
| Wing Commander II - Special Operations 2 | `SO2.EXE` | 386DX-33 | EMS 1024 KB |  | MT-32 | `INSTALL2.EXE` |  |
| Wing Commander II - Vengeance of the Kilrathi | `WC2.EXE` | 386DX-33 | EMS 1024 KB |  | MT-32 | `INSTALL.EXE` |  |
| Wing Commander II: Special Operations 1 | `SO1.EXE` | 386DX-33 | EMS 1024 KB |  | MT-32 | `INSTALL1.EXE` |  |
| Wing Commander II: Special Operations 2 | `SO2.EXE` | 386DX-33 | EMS 1024 KB |  | MT-32 | `INSTALL2.EXE` |  |
| Wing Commander III: Heart of the Tiger | `D:\WC3.EXE` | Pentium 75 | 32 MB |  |  | `D:\WC3.EXE -install` |  |
| Wing Commander: Privateer | `PRIV.EXE` |  | EMS 1024 KB |  | General MIDI |  |  |
| Wing Commander: Privateer - Righteous Fire | `PRIV.EXE` |  | EMS 1024 KB |  | General MIDI |  |  |
| Wing Commander: The Secret Missions 2 - Crusade | `SM2.EXE` | 386SX-20 | EMS 1024 KB |  | MT-32 |  | Standard joystick |
| Wings of Fury | `WOFE.EXE` |  |  |  |  |  |  |
| Wings of Glory | `WINGS\WG.EXE` |  | EMS |  |  |  |  |
| Wingstar | `WINGSTAR\WINGSTAR.EXE` |  |  |  |  | `WINGSTAR\SETUP.EXE` |  |
| Winter Games | `WINTER.COM` |  |  |  |  |  |  |
| Witchaven | `WH.EXE` |  |  |  | General MIDI | `SETUP.EXE` |  |
| Witchaven (Enhanced) | `EGWH1.EXE` |  |  |  | General MIDI | `EGSETUP.EXE` |  |
| Witchaven II: Blood Vengeance | `WH2.EXE` |  |  |  | General MIDI | `SETUP.EXE` |  |
| Witchaven II: Blood Vengeance (Enhanced) | `EGWH2.EXE` |  |  |  | General MIDI | `EGSETUP.EXE` |  |
| Wizardry 6: Bane of the Cosmic Forge | `WROOT.EXE` |  |  | EGA |  |  |  |
| Wizardry: Proving Grounds of the Mad Overlord | `WIZDOS.COM` |  |  |  |  |  |  |
| Wizardry V - Heart of the Maelstrom | `WIZDOS.COM` |  |  | CGA |  |  |  |
| Wizardry VII - Crusaders of the Dark Savant | `DS.EXE` |  |  |  |  |  |  |
| Wizard's Crown | `WC.EXE` | 386SX-20 |  | EGA |  |  | Turbo off |
| Wizball | `WIZBALL.EXE` | 386SX-20 |  | CGA |  |  | Turbo off |
| Wolfenstein 3D | `WOLF3D.EXE` | 486SX-33 |  |  |  |  |  |
| WolfPack | `WOLFPACK.EXE` |  |  |  |  |  |  |
| Wonderland | `GAME.EXE` |  |  |  | MT-32 |  |  |
| Word Rescue 1 | `WR1.EXE` |  |  |  |  |  |  |
| Word Rescue 2 | `WR2.EXE` |  |  |  |  |  |  |
| Word Rescue 3 | `WR3.EXE` |  |  |  |  |  |  |
| Word Rescue Plus | `WRPLUS.EXE` |  |  |  |  |  |  |
| Word Whiz 1 | `WW1.EXE` |  |  |  |  |  |  |
| Word Whiz 2 | `WW2.EXE` |  |  |  |  |  |  |
| Word Whiz 3 | `WW3.EXE` |  |  |  |  |  |  |
| Word Whiz 4 | `WW4.EXE` |  |  |  |  |  |  |
| World Circuit | `GP.EXE` |  |  |  |  |  |  |
| World Class Leader Board | `GOLF.EXE` |  |  |  |  |  |  |
| World Games | `WORLD.COM` |  |  | CGA |  |  |  |
| World Rally Fever - Born on the Road | `RALLY.EXE` |  |  |  |  |  |  |
| Worlds of Ultima: The Savage Empire | `SAVAGE.EXE` |  |  |  | MT-32 | `INSTALL.EXE` |  |
| Worms United | `WORMS.BAT` | 486SX-33 |  |  |  |  |  |
| WWF WrestleMania - The Arcade Game | `ACCLAIM\WMANIA\WWF4.EXE` |  |  |  |  |  |  |

### X

| Game | Program | Model | Memory | Video | Sound and MIDI | Setup | Other |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Xargon Trilogy | `XARGON.BAT` |  |  |  |  |  |  |
| X-COM: Apocalypse | `XCOMAPOC.EXE` | Pentium 75 |  |  | General MIDI | `SETUP.EXE` |  |
| X-COM: Terror from the Deep | `TERROR.COM` | 486SX-33 |  |  |  | `SETUP.EXE` |  |
| X-COM: UFO Defense | `GO.BAT` | 486SX-33 |  |  | General MIDI | `SETUP.EXE` |  |
| X-COM: UFO Defense | `UFO.BAT` |  |  |  | MT-32 | `SETUP.EXE` |  |
| Xenon 2 - Megablast | `XENON2.EXE` |  |  |  |  |  |  |
| XenoPhage - Alien Bloodsport | `XPR.BAT` |  |  |  | General MIDI | `SETUP.BAT` |  |
| XF5700 Mantis Experimental Fighter | `MANTIS.COM` |  |  |  |  |  |  |
| Xmas Lemmings | `LEMMINGS.EXE` |  |  |  |  |  |  |

### Y

| Game | Program | Model | Memory | Video | Sound and MIDI | Setup | Other |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Ys - The Vanished Omens | `YS.EXE` |  |  |  |  |  |  |
| Ys II Special | `YS2.EXE` |  |  |  |  | `INSTALL.EXE` |  |

### Z

| Game | Program | Model | Memory | Video | Sound and MIDI | Setup | Other |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Zak McKracken and the Alien Mindbenders Enhanced | `ZAK.EXE` |  |  |  |  |  |  |
| Zaxxon | `ZAXXONP.COM` |  |  | CGA |  |  |  |
| Zelda Classic | `ZELDA.EXE` |  | 64 MB |  | General MIDI | `AGSETUP.EXE` |  |
| Zeliard | `ZELIARD.EXE` |  |  |  |  |  |  |
| Zone 66 | `ZONE66.EXE` |  | No memory manager |  |  |  |  |
| Zool | `START.EXE` |  |  |  |  |  |  |
| Zool 2 | `ZOOL2.EXE` |  |  |  |  |  |  |
| Zork I: The Great Underground Empire | `ZORK1.COM` | 386SX-20 |  |  |  | `SETUP.EXE` | Turbo off |
| Zork I: The Great Underground Empire | `_ZORK1.COM` |  |  |  |  |  |  |
| Zork II: The Wizard of Frobozz | `ZORK2.COM` | 386SX-20 |  |  |  | `SETUP.EXE` | Turbo off |
| Zork II: The Wizard of Frobozz | `_ZORK2.COM` |  |  |  |  |  |  |
| Zork III: The Dungeon Master | `ZORK3.COM` | 386SX-20 |  |  |  | `SETUP.EXE` | Turbo off |
| Zork III: The Dungeon Master | `_ZORK3.COM` |  |  |  |  |  |  |
| Zork Zero: The Revenge of Megaboz | `ZORKZERO.EXE` | 486SX-33 |  |  |  |  |  |

<!-- GENERATED END -->
