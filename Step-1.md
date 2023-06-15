# Control hardware

## Setup:
Here is the list:
1. https://www.amazon.com/gp/product/B0BJP472ZN
1. https://www.amazon.com/Lenovo-USB-C-4-USB-Hub/dp/B08PVNP128
1. https://www.amazon.com/gp/product/B07RJXCKV2/

## Software Control of devices

Send a signal from software to 
1. turn on/off device
2. press a button on a device


## Control Device with smart USB hub and USB relay

Use `uhubctl` to control power to the USB hub, see https://github.com/mvp/uhubctl

## Lenovo USB-C to 4 Port USB-A Hub

<img src="https://m.media-amazon.com/images/I/31cEJZ8LQML._AC_SL1000_.jpg" width=400 alt="Lenovo USB-C hub with 4 USB-A ports"/>

    USB Vendor ID: 0x17ef  (Lenovo)
    USB Product ID: 0x103a

https://www.lenovo.com/us/en/p/accessories-and-software/cables-and-adapters/cables-&-adapters_adapters/gx90x21431

`uhubctl` addressable port numbers looking from the top of the USB Hub

```
┌─────────────────────────┐
│                         │
│                         │              ┌──────┐
│                         ├──────────────┤ USB-C│
│                         │              └──────┘
│   3     3     4     4   │
└─┬───┬─┬───┬─┬───┬─┬───┬─┘
  └───┘ └───┘ └───┘ └───┘
           USB-A
```

## USB Relay

https://www.smart-prototyping.com/USB-Relay-1-Channel

<img src="https://m.media-amazon.com/images/I/51U5rKNwy0L._SL1001_.jpg" width=200/>


## Cable Connection

Connect USB-A power cable from Impulse pack to either of ports 3 of the hub. 
See script that turns On and Off of port 3 power:

```
# Turn USB Power On then Off to reset device state to OFF
uhubctl --vendor $LenovoHub --action on --ports $UsbPower
sleep 1
uhubctl --vendor $LenovoHub --action off --ports $UsbPower
sleep 1
```
https://github.com/paulz/hardware-fun/blob/bfe046ce55c849a3397843ce95daace165f6542c/control-device.zsh#L5-L9

Connect relay to either of ports 4. This should create a local file: `/dev/cu.usbserial-3140`. Connecting relay to the incorrect port 3, will create file `/dev/cu.usbserial-3130` and script won't work.

See script that controls relay via serial file interface:

```
usbRelayPath=/dev/cu.usbserial-1140
usbRelayOn='\xA0\x01\x01\xA2'
usbRelayOff='\xA0\x01\x00\xA1'
echo -en $usbRelayOn > $usbRelayPath
sleep 2
echo -en $usbRelayOff > $usbRelayPath
```

demo pre soldered relay to the button wiring