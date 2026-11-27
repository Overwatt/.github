# Overwatt Labs

Open tools for the energy equipment at home.

Overwatt Labs is Andrew's workshop. Most of the equipment that makes, stores
and uses energy in a house is closed, or only talks to its maker's cloud.
These projects open it up, so you can see what it is doing and control it from
your own network.

## Projects here

| Project | What it is |
| --- | --- |
| [PackKeeper](https://github.com/Overwatt/packkeeper) | A desktop app and command line that back up, compare, restore and change a battery pack's BMS settings. Every write is checked by reading it back. |
| [Stopbit](https://github.com/Overwatt/stopbit) | Open firmware for the USR-N540, a four-port RS485-to-Ethernet gateway. |

## Projects elsewhere

Most of the older work is under [github.com/RAR](https://github.com/RAR):
ESPHome components for Tigo solar optimizers, EG4 and Eco-Worthy batteries,
SRNE inverters and SmartGen generator controllers, and replacement firmware
for the Eco-Worthy EC100 battery charger.

[OpenEVSE Nightshift](https://github.com/OpenEVSE/openevse-gui-nightshift),
the web interface for the OpenEVSE charging station, was donated to OpenEVSE
and lives there.

[overwattlabs.com](https://overwattlabs.com) lists everything, with how far
along each project is.

## How the work is done

- **Status.** A board that has not been built or tested says so. A board that
  is in service says that too.
- **Local first.** Everything works without a cloud account. Home Assistant
  and MQTT are supported, and optional.
- **Open when ready.** Source goes in the repository once a project is fit to
  share.

## Contact

Questions about a project, or building one yourself? Email
[andrew@overwattlabs.com](mailto:andrew@overwattlabs.com).
