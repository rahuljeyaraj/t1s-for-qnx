<!--
SPDX-FileCopyrightText: 2026 Rahul Jeyaraj
SPDX-License-Identifier: Apache-2.0
-->

# T1S for QNX

T1S for QNX is a 10BASE-T1S network driver for QNX 8.0, with a gateway
that joins T1S to CAN FD. It runs on a Raspberry Pi 4. 10BASE-T1S is
10 Mbit/s Ethernet on one twisted pair of wires, shared by many nodes
like a CAN bus.

The project also has drivers for a touch screen, an audio codec, a
motion sensor and a climate sensor, an app that shows them all, and the
firmware of the two nodes on the buses.

![The Pi with QNX 8.0 running the T1S driver, the gateway and the other drivers, joined to the T1S pair and the CAN FD bus](media/what-it-does.png)

Below is the whole setup on the bench. The LED grid on the left is on
T1S and the one on the right is on CAN. The colours cross between them
through the gateway.

![The setup on the bench, with colours that cross between the LED grid of the T1S node and the LED grid of the CAN node](media/gateway-colours.gif)

Each part is a repository of its own. This one collects them as git
submodules, at versions that belong together.

## Parts

On the Raspberry Pi, with QNX 8.0:

| Part | Chip | How it fits into QNX |
|---|---|---|
| [qnx-t1s](https://github.com/rahuljeyaraj/qnx-t1s), the T1S driver | Microchip LAN8651 | Loads into io-sock and creates the interface `lan865x0` |
| [qnx-t1s-can-gateway](https://github.com/rahuljeyaraj/qnx-t1s-can-gateway), the gateway between T1S and CAN FD | none | One process between the T1S driver and QNX's CAN driver |
| [qnx-gt911](https://github.com/rahuljeyaraj/qnx-gt911), the touch driver | Goodix GT911 | Plugs into mtouch, QNX's touch input service |
| [qnx-tlv320aic3104](https://github.com/rahuljeyaraj/qnx-tlv320aic3104), the audio driver | TI TLV320AIC3104 | Plugs into io-snd, QNX's sound service |
| [qnx-asm330lhh](https://github.com/rahuljeyaraj/qnx-asm330lhh), the motion sensor driver | ST ASM330LHH | Programs read it at `/dev/imu0` |
| [qnx-sht4x](https://github.com/rahuljeyaraj/qnx-sht4x), the climate sensor driver | Sensirion SHT4x | Programs read it at `/dev/rht0` |
| [qnx-demo-app](https://github.com/rahuljeyaraj/qnx-demo-app), the touch screen app | none | Draws into a QNX Screen window. Also holds the start script and the security policy of the whole Pi |

On the two nodes, with no QNX code:

| Part | Board | What it does |
|---|---|---|
| [t1s-node-esp32s3](https://github.com/rahuljeyaraj/t1s-node-esp32s3) | XIAO ESP32S3 with a LAN8651 | A light and an LED grid on the T1S bus |
| [can-node-rp2350](https://github.com/rahuljeyaraj/can-node-rp2350) | XIAO RP2350 with an MCP2518FD | A light, a button and an LED grid on the CAN FD bus |

For learning:

| Part | What it holds |
|---|---|
| [qnx-driver-codelabs](https://github.com/rahuljeyaraj/qnx-driver-codelabs) | The code of beginner codelabs on QNX resource managers |

## Get the code

```sh
git clone --recurse-submodules https://github.com/rahuljeyaraj/t1s-for-qnx.git
```

## Build and run

Each part builds by itself. The QNX parts need the QNX Software
Development Platform (SDP) 8.0.

- **The T1S driver.** Start with its
  [build page](https://github.com/rahuljeyaraj/qnx-t1s/blob/main/docs/build.md)
  and its
  [hardware setup](https://github.com/rahuljeyaraj/qnx-t1s/blob/main/docs/hardware-setup.md).
- **The T1S driver with no T1S board.** The
  [testing page](https://github.com/rahuljeyaraj/qnx-t1s/blob/main/docs/testing.md)
  shows how to run it on a Pi with a simulated chip.
- **The gateway.** See its
  [build page](https://github.com/rahuljeyaraj/qnx-t1s-can-gateway/blob/main/docs/build.md)
  and its
  [usage page](https://github.com/rahuljeyaraj/qnx-t1s-can-gateway/blob/main/docs/usage.md).
- **The whole Pi.** The
  [usage page of the app](https://github.com/rahuljeyaraj/qnx-demo-app/blob/main/docs/usage.md)
  says what must run first. Its start script starts both buses, the
  gateway and the other drivers.

The repositories with QNX code have host tests, except
qnx-driver-codelabs. Run `make check` in one of them on a Linux PC. The
tests need no SDP and no board.

## Licence

Apache-2.0, see [LICENSE](LICENSE). Each submodule has its own `LICENSE`
and `NOTICE` files.

## Contributing

Open an issue or a pull request in the repository of the part it is
about. See [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems
as described in [SECURITY.md](SECURITY.md).
