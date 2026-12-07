# Changelog

## 0.9.0

- The vØrk node v0.9.0 ([release notes](https://github.com/vooteleaer/vork/releases/tag/v0.9.0)): vØrk Lite devices' services are really announced on Home Assistant's network, and `mdns_share` shares a machine's mDNS services with your devices on other networks.

## 0.8.0

- The vØrk node v0.8.0 ([release notes](https://github.com/vooteleaer/vork/releases/tag/v0.8.0)): round-trip times for every device, and turning the exit switch on or off in the dashboard takes effect at once.

## 0.7.0

- The vØrk node v0.7.0 ([release notes](https://github.com/vooteleaer/vork/releases/tag/v0.7.0)): your devices' names, `.vork` names and IPv4 addresses are kept in the list of devices they share, so they stay the same on every device whether a device is online or not.

## 0.6.1

- The node's local API for applications is in `/share/vork` (the add-on maps `/share`), so the new vØrk storage add-on can run on it.

## 0.6.0

- The vØrk node v0.6.0 ([release notes](https://github.com/vooteleaer/vork/releases/tag/v0.6.0)): Home Assistant can be an exit node for your other devices, IPv6 included when its network has it (turn on **Offer this node as an exit** on the dashboard's Exit node page).

## 0.5.0

- The vØrk node v0.5.0 ([release notes](https://github.com/vooteleaer/vork/releases/tag/v0.5.0)): ESP32s with ESPHome join as vØrk Lite devices, linked from the dashboard, and the add-on announces their ESPHome API on Home Assistant's network, so Home Assistant discovers them wherever they are.

## 0.4.0

- The vØrk node v0.4.0 ([release notes](https://github.com/vooteleaer/vork/releases/tag/v0.4.0)): sessions to a service on a device next to you take the direct path alone (storage between two devices on one network is far faster), and your devices tell each other what runs on them.

## 0.3.2

- The vØrk node v0.3.2 ([release notes](https://github.com/vooteleaer/vork/releases/tag/v0.3.2)): sessions no longer get stuck, direct links come back after an address changes, devices that went away show as offline.

## 0.3.1

- The vØrk node v0.3.1 ([release notes](https://github.com/vooteleaer/vork/releases/tag/v0.3.1)): the map of your network moves smoothly.

## 0.3.0

- The vØrk node v0.3.0 ([release notes](https://github.com/vooteleaer/vork/releases/tag/v0.3.0)): a new node starts in the same network as everyone else, the dashboard draws a map of your devices.

## 0.2.1

- A name changed on the dashboard stays after a restart: the add-on's `name` option is given to the node only at the first start and when it is changed.

## 0.2.0

- The vØrk node v0.2.0 ([release notes](https://github.com/vooteleaer/vork/releases/tag/v0.2.0)).
- The dashboard inside Home Assistant (ingress): **Open Web UI** and **Show in sidebar**, signed in by Home Assistant.

## 0.1.0

- First version: the vØrk node v0.1.0 with its interface, its dashboard behind Open Web UI, a UDP port of its own asked of the router, the name from the add-on's options.
