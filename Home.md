## Why Tinystone

The goal of the Tinystone project is to create a full set of hardware and tools to build, deploy and manage Eddystone beacons.

### Open Hardware

Our Eddystone beacons are 100% open-source.

- We start with the nRF24l01+ radio module (which doesn't even support BLE) with a few software tricks to make it broadcast radio signal that matches part of the [BLE advertising spec](http://www.argenox.com/bluetooth-low-energy-ble-v4-0-development/library/a-ble-advertising-primer/). It costs less than $1 even at small quantities and is very popular among electronics enthusiasts.

- We use Atmel AVR microcontrollers because of their simplicity and the open-source toolchain and programming tools.

- We're creating open-source PCB designs and firmware to run the beacons.


### Open Deployment Tools

We're creating web based tools to configure and manage Eddystone beacon deployments with a free WordPress plugin.


## @todo

- Eddystone vs. Other Beacons
- Eddystone Applications
