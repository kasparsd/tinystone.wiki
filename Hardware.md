## Eddystone Beacon Specification

### Hardware

- ATtiny13A microcontroller
- nRF24l01+ module
- Coin-cell battery CR2032
- Photoresistor (LDR) for configuration
- All components are SOIC
- Expose all un-used ATtiny pins for sensors, etc.


### Software

Configuration options:
  - Broadcast URLs (support multiple URLs in a loop?)

Configuration and setup using stroboscopic light:
  - Configuration mode is enabled for 10 seconds after startup.