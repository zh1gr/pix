# PIX Web v0.1.4

A lightweight, static Web Bluetooth controller for the [PIXEL](https://github.com/zh1gr/pix) ESP32 companion devices. No backend, build step, framework or cloud data storage is required.

Live controller: https://zh1gr.github.io/pix/

## Getting started

1. Flash a PIXEL with compatible firmware (v0.6.5.8 recommended).
2. Open the controller on an HTTPS page. On desktop/Android, use a Web Bluetooth-compatible browser; on iPhone, use Bluefy (the tested route for this project).
3. Select a PIXEL, pair using the PIN shown on its OLED and wait for connection.
4. Choose a local action, face expression, custom text or a group event. RGB controls are displayed only on a board reporting RGB capability.

## Publish on GitHub Pages

Copy **index.html**, **README.md** and **LICENSE** to the root of the GitHub repository. Commit and push. In repository Settings → Pages, choose deployment from the branch containing these files, using the root folder. Open the published HTTPS URL; refresh if the browser has cached the older version. No extra build or dependency installation is necessary.

## Group behavior

- Group actions: start after about 20 seconds.
- Group text: 48 UTF-8 bytes max; 20–25 seconds on firmware v0.6.5.8+, 45 seconds on v0.6.5.7. The exact countdown depends on fragment count.
- Local text: up to 96 UTF-8 bytes. Screen fonts support EN/RU/ES/KK; emoji availability is limited.
- The connected device broadcasts events and other compatible PIXELs relay them. Manual group events take priority over ordinary activity on devices that receive them.
- The receipt accepts/schedules a command; it is **not** delivery confirmation from every device. The network is bounded best effort; incomplete text is discarded. Older firmware remains usable, but unsupported controls are hidden/disabled.

## BLE interface

GATT v1 service: `a7e10000-7c9d-46c8-b330-6a85734b5000`. Command / receipt / info use suffixes 0001/0002/0003 respectively, with the rest of the UUID unchanged. Opcodes 1–8: ping, action, mood, text, RGB, clear, collective action, collective text. Capabilities are read from Info/Receipt, including bit 7 (fast group text timing); original packet encodings retained.

## License

Copyright (c) 2026 zh1gr (PIXEL project).

Licensed under [GNU General Public License v3.0 only](LICENSE), with the following attribution term under GPLv3 §7(b): preserve the reasonable attribution notice “PIXEL — original project by zh1gr, https://github.com/zh1gr/pix” and the copyright notice in redistributed source or its accompanying legal notices. Mark modified versions as modified. A link to the original project in the distribution documentation is sufficient for attribution. Please notify the original project of interesting forks or changes through GitHub Issues or pull requests; notification is encouraged, not an additional license condition. No warranty. Third-party dependencies retain their own licenses.
