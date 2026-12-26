Many DOS games can be played together, over a network, a modem or a serial cable. Geardox connects several machines in a **network session**, either as several Geardox windows on one computer, or on computers far apart. This page explains how.

## How It Works

In a session, one Geardox **hosts** and the others **join** it. Up to 8 machines can take part. They share one emulated network, as if they were PCs in the same room.

Each machine can take part in two ways:

- With a **network card**, an NE2000, for games that play over a network. Most of them use IPX, and some later ones use TCP/IP.
- With a **serial port**, for games that play over a null modem cable or a modem.

## Playing Over the Network

### 1. Fit the Network Card

Use **Emulator → Machine → Network Card → NE2000 (ISA)**, and reset. Its port is 300 and its IRQ is 10, unless you change them in the same menu.

Games from the [game database](Game-Database) that play over a network already have it. A running PC without a network card or a serial link also offers to fit it when it hosts or joins.

### 2. Host the Session

On one computer, choose **Network → Host Session**.

**Network → Host** has the settings of the host:

- **Address** is the address it listens on. The default, `0.0.0.0`, listens on all of them.
- **Port** is 28183 by default. It takes TCP and UDP.
- **Password** is optional. Joining machines need the same one.
- **Max Machines** is how many machines the session lets in, this one included, from 2 to 8.
- **Addresses** lists the addresses of this computer, with the port. Click one to copy it for the others.

### 3. Join the Session

On each of the other machines:

1. Type the host's address in **Network → Join → Address**.
2. Change the port and type the password, if the host changed them.
3. Choose **Network → Join Session**.

**Join → Recent Hosts** remembers the hosts you joined before. **Network → Name** sets how the others see this machine.

### 4. Start the Game

Start the game on every machine, and choose its network game, usually called IPX. In Doom, Duke Nukem 3D or Warcraft II, for example, choose the IPX option.

## Playing Over the Internet

For players over the internet, the host's router must let them in. Forward the host's port, 28183 by default, for TCP and UDP, to the host's computer. The others then join with the router's public address.

## In the Session

- The menu bar shows the session, as `NET: 1/2 (HOST)` on the host, and `NET: 2/2 (GUEST)` on the others.
- **Network → Machines** lists the machines, and the round-trip delay of each one.
- **Network → Leave Session** leaves it.
- During a session, Geardox keeps running when its window isn't in front, so two windows on one computer both play.

### Speed and Delay

Most DOS network games play in step. Every machine waits for the slowest one at each turn, so a slow computer slows the game down for everyone. Some games don't start when the delay is over about 100 ms each way.

## Several Windows on One Computer

To play against yourself, or to test a game, run several Geardox windows on one computer. Host in one, and join from the others at `127.0.0.1`.

On macOS, **Network → New Geardox Window** opens another window. It needs **Emulator → Single Instance** off.

Up to eight copies of one game can run on one computer. The second machine keeps its changes in `Machine 2`, inside the game's save folder, so the first player's files stay with the first machine. See [Game Saves](Game-Saves#two-copies-of-a-game).

## The DOS Drivers

The network card needs drivers in DOS. A **packet driver** talks to the card, and other programs use it to send and receive:

- An **NE2000 packet driver**, at interrupt 60h. Programs with their own TCP/IP, such as mTCP, use it.
- **GDXIPX**, Geardox's IPX driver, for IPX games.

A game's DOS loads both before the game starts, when the card is fitted. The built-in disks carry them without loading them. Type `NE2000 0x60 10 0x300`, then `GDXIPX`. If you changed the card's IRQ or port, use those values instead. On MS-DOS, the drivers are in `C:\GEARDOX`.

The session's network gives addresses to the machines from `10.68.0.100`, and answers pings at `10.68.0.1`. It is local to the session, without access to the internet.

## Modem and Serial Cable Games

Some games play over a serial port instead of a network card:

1. Choose the port: COM1, or COM2 if the PC has a serial mouse, which uses COM1.
2. On both machines, set that port in **Emulator → Machine → Serial Ports** to **Null Modem** or **Modem**, and reset.
3. Connect the machines as for network games.
4. Choose the game's serial or modem game, on that port.

- A **null modem** links the same port of both machines, in a session of two.
- A **modem** answers AT commands, and dials the other machines by their number. `ATDT2` calls machine 2. In a session of two, `ATDT` with no number, or with `0`, calls the other machine. Answer with `ATA`, or the game's answer option.

## Windows Networking

Windows 95, Windows 98 and Windows for Workgroups 3.11 can use the network card too. See [Windows 3.11 and Windows 95](Windows-3.11-and-Windows-95#network).

## Descriptors and the Command Line

A descriptor sets the network card and the serial ports under `[network]`. See [Game Descriptor Reference](Game-Descriptor-Reference#network).

From the command line, `--host [PORT]` hosts a session, and `--join HOST[:PORT]` joins one. See [Command Line](Command-Line#network).

## RetroArch

In RetroArch, start a session from its **Netplay** menu. See [Libretro Core](Libretro-Core#netplay).
