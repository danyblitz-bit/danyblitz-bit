![Odd Studios — Custom software. Even for the hardware you already own.](assets/odd-studios-en.png)

[Italiano](README.md) · [Tell us about your project](mailto:8odd.studios8@gmail.com)

## What would you like a program or device to do?

We believe that many things that seem impossible, too expensive or available only to large companies can be achieved by combining **custom software, artificial intelligence and purpose-built hardware**.

Sometimes the solution already exists, but it costs too much. Sometimes only part of it exists. Other times we have to invent it.

We start with what you want to achieve and the tools you already use. We identify the hardest part and test it with a prototype before proposing a full project.

## [Termometri BLE](https://github.com/danyblitz-bit/termometri-ble) · From phone to PC

Three Bluetooth thermometers still worked perfectly. The phone running the manufacturer’s app was unavailable, and there was no equivalent app for Windows. **How could we keep using the same devices from a PC without losing their history?**

We reverse-engineered the sensors’ communication protocol and built an independent Windows application from scratch. It lets you read temperature and humidity, set alerts and view charts directly on a PC, even without a phone.

[![Termometri BLE on Windows with three connected sensors and 24 hours of temperature and humidity readings.](assets/termometri-ble.png)](https://github.com/danyblitz-bit/termometri-ble)

*Application screenshot with sample data.*

### The hidden problem in the readings

The models we tested return measurements in order, without a timestamp for each reading. If a sensor’s clock changes, even a smooth-looking chart can put an event in the wrong minute.

The app observes when the sensor records a new measurement and compares two complete reads of its memory. It retains earlier timing references when the clock changes and labels timestamps that are still **estimates**. That gives the person reading the chart a way to judge how precise the timeline is.

### How we tested it

We used three physical devices across two models, the TP350S and TP351S. After a test upgrade to version 2.3.0, all **104,394 observations** in the reference archive were still present. We then retrieved **1,000 new samples** without conflicts.

**[Explore the project](https://github.com/danyblitz-bit/termometri-ble)** · [Tests and limitations (Italian)](https://github.com/danyblitz-bit/termometri-ble/blob/main/VERIFICA_FUNZIONI.md) · [Windows download](https://github.com/danyblitz-bit/termometri-ble/releases/latest)

## What would you like to solve in your business?

Perhaps a machine you still rely on needs an old program to run. Or you want your existing cameras to alert you when a gate stays open. Whatever your idea, tell us how things work today and what you’d like to be able to do.

**[8odd.studios8@gmail.com](mailto:8odd.studios8@gmail.com)** · Danilo, founder of Odd Studios · Available for remote projects

---

[Other tools and distribution channels](catalogue/README.en.md)
