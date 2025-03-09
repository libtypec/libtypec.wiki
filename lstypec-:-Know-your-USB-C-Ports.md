# lstypec - Know your USB-C Ports
_Understanding USB-C ports, partners and cables_

***
_ACK: Jameson Thies , Benson Leung, Rajaram Regupathy_

# Introduction
Legacy USB Linux utilities allow users to understand the capabilities and characteristics of successfully enumerated USB devices. There is no necessity to understand USB host capabilities in many legacy systems because the data path has fixed power or data roles. This changed with the introduction of USB Type-C (USB-C) & USB Power Delivery (USB PD) specifications. With USB PD, devices using USB-C connectors can effectively communicate with one another to negotiate power delivery and alternate mode entry. In this system of USB PD negotiation, the port, partner and cable all contribute to how the USB-C connection is used. This necessitates a new Linux utility to expose information about ports, partners and cables which impacts what types of connections between devices can be established.

# lstypec
lstypec is a utility that displays information about USB-C ports, partners and cables in a readable format based on ‘libtypec’. With Linux, port drivers can register relevant information about the state of USB-C ports with the USB Type-C Connector Class. In turn, the USB Type-C Connector Class will make it available in userspace at /sys/class/typec. libtypec organizes this USB-C data and provides APIs similar to the USB Type-C Connector System Software Interface (UCSI) specification for utilities like lstypec to consume ,

# Options
To be added - planned options are verbosity and help.

# Example

* ### USB Type-C Host <-> USB PD Charger`
```

lstypec 0.2 Session Info
	Using libtypec 0.2
	chromeos with Kernel 5.10.109-15734-g9e7a56736b9b

USB-C Platform Policy Manager Capability
	Number of Connectors:		3
	Number of Alternate Modes:	0
	USB Power Delivery Revision:	0.0
	USB Type-C Revision:		0.0

Connector 0 Capablity/Status
	Operation Mode:		DRP
	Cable Property in Port 0:
		Cable Type	:	Unknown
		Cable Plug Type	:	Non-USB Type
	Alternate Modes Supported:
		No Local Modes listed with typec class
	Cable Identity :
		ID Header	:	0x00000000
		Cert Stat	:	0x00000000
		Product		:	0x00000000
		Product VDO 1	:	0x00000000
		Product VDO 2	:	0x00000000
		Product VDO 3	:	0x00000000
	Partner Identity :
		ID Header	:	0x018003f0
			USB Vendor ID	:	0x3f0
			Product Type (DFP)	:	Power Brick
			Modal Operation Supported	:	No
			Product Type (UFP)	:	Undefined
			USB Capable as a Device	:	No
			USB Capable as a Host	:	No
			Decoded VID	:	0x03f0 (Hewlett-Packard)
		Cert Stat	:	0x00000000
			XID	:	0x0
		Product		:	0x0d6f8002
			bcdDevice	:	0x8002
			USB Product ID	:	0xd6f
		Product VDO 1	:	0x00000000
			USB Highest Speed	:	USB 2.0 only
			Alternate Modes	:	0x0
			Device Capability	:	0x0
			UFP VDO Version	:	Version 1.0
		Product VDO 2	:	0x00000000
			USB3 Max Power	:	0x0
			USB3 Min Power	:	0x0
			USB4 Max Power	:	0x0
			USB4 Min Power	:	0x0
		Product VDO 3	:	0x00000000

Connector 1 Capablity/Status
	Operation Mode:		DRP
	Alternate Modes Supported:
		No Local Modes listed with typec class

Connector 2 Capablity/Status
	Operation Mode:		DRP
	Alternate Modes Supported:
		No Local Modes listed with typec class
```

* ### USB Type-C Host <-> Active Cable <-> Display

```
lstypec 0.2 Session Info
	Using libtypec 0.2
	chromeos with Kernel 5.10.109-15734-g9e7a56736b9b

USB-C Platform Policy Manager Capability
	Number of Connectors:		3
	Number of Alternate Modes:	0
	USB Power Delivery Revision:	0.0
	USB Type-C Revision:		0.0

Connector 0 Capablity/Status
	Operation Mode:		DRP
	Cable Property in Port 0:
		Cable Type	:	Active
		Cable Plug Type	:	USB Type C
	Alternate Modes Supported:
		No Local Modes listed with typec class
	Cable Plug Modes 0:
		SVID	:	0x8087
		VDO	:	0xcb0001
	Cable Plug Modes 1:
		SVID	:	0xff01
		VDO	:	0xc0c0c
	Cable Plug Modes 2:
		SVID	:	0x05ac
		VDO	:	0x0005
	Cable Plug Modes 3:
		SVID	:	0x05ac
		VDO	:	0x0007
	Cable Plug Modes 4:
		SVID	:	0x05ac
		VDO	:	0x0002
	Cable Identity :
		ID Header	:	0x240005ac
			USB Vendor ID	:	0x5ac
			Modal Operation Supported	:	Yes
			Product Type (Cable Plug)	:	Active Cable
			USB Capable as a Device	:	No
			USB Capable as a Host	:	No
			Decoded VID	:	0x05ac (Apple, Inc.)
		Cert Stat	:	0x00000000
			XID	:	0x0
		Product		:	0x72043002
			bcdDevice	:	0x3002
			USB Product ID	:	0x7204
		Product VDO 1	:	0x434858da
			USB Highest Speed	:	USB 3.2/USB4 Gen2
			SOP'' Controller Present	:	Yes
			Vbus Through Cable	:	Yes
			Vbus Current Handling	:	5A
			SBU Type	:	SBU is active
			SBU Supported	:	SBU connections supported
			Maximum Vbus Voltage	:	20V
			Cable Termination Type	:	Both ends active, Vconn required
			Cable Latency	:	10ns to 20ns (~2m)
			Conector Type	:	USB Type-C
			VDO version	:	Reserved
			Firmware Version	:	0x3
			HW Version	:	0x4
		Product VDO 2	:	0x5a5f0001
			USB Gen	:	Gen 2 or higher
			Optically Isolated Active Cable	:	No
			USB Lanes Supported	:	One Lane
			USB 3.2 Supported	:	USB 3.2 SuperSpeed supported
			USB 2.0 Supported	:	USB 2.0 supported
			USB 2.0 Hub Hops Consumed	:	0x0
			USB4 Supported	:	USB4 Supported
			Active element	:	Active Redriver
			Physical connection	:	Copper
			U3 to U0 transition mode	:	U3 to U0 direct
			U3/Cld Power	:	>10mW
			Shutdown Tempurature	:	0x5f
			Maximum Operating Tempurature	:	0x5a
		Product VDO 3	:	0x00000000
	Partner Modes 0:
		SVID	:	0xff01
		VDO	:	0x40045
	Partner Modes 1:
		SVID	:	0x04e8
		VDO	:	0x40045
	Partner Identity :
		ID Header	:	0x6c0004e8
			USB Vendor ID	:	0x4e8
			Product Type (DFP)	:	Undefined
			Modal Operation Supported	:	Yes
			Product Type (UFP)	:	Alternate Mode Adapter
			USB Capable as a Device	:	Yes
			USB Capable as a Host	:	No
			Decoded VID	:	0x04e8 (Samsung Electronics Co., Ltd)
		Cert Stat	:	0x000f4246
			XID	:	0xf4246
		Product		:	0xa0200212
			bcdDevice	:	0x212
			USB Product ID	:	0xa020
		Product VDO 1	:	0x110000db
			USB Highest Speed	:	billboard only
			Vbus required	:	Yes
			Vconn required	:	Yes
			Vconn power	:	6W
			VDO Version	:	Version 1.0
			Firmware Version	:	0x1
			HW Version	:	0x1
		Product VDO 2	:	0x00000000
		Product VDO 3	:	0x00000000

Connector 1 Capablity/Status
	Operation Mode:		DRP
	Alternate Modes Supported:
		No Local Modes listed with typec class

Connector 2 Capablity/Status
	Operation Mode:		DRP
	Alternate Modes Supported:
		No Local Modes listed with typec class

```

* ### USB Type-C Host <-> USB Thunderbolt Dock
```

lstypec 0.2 Session Info
	Using libtypec 0.2
	chromeos with Kernel 5.10.109-15734-g9e7a56736b9b

USB-C Platform Policy Manager Capability
	Number of Connectors:		3
	Number of Alternate Modes:	0
	USB Power Delivery Revision:	0.0
	USB Type-C Revision:		0.0

Connector 0 Capablity/Status
	Operation Mode:		DRP
	Cable Property in Port 0:
		Cable Type	:	Passive
		Cable Plug Type	:	USB Type C
	Alternate Modes Supported:
		No Local Modes listed with typec class
	Cable Plug Modes 0:
		SVID	:	0x1e4e
		VDO	:	0x90310119
	Cable Plug Modes 1:
		SVID	:	0x8087
		VDO	:	0x30001
	Cable Identity :
		ID Header	:	0x1c002b1d
			USB Vendor ID	:	0x2b1d
			Modal Operation Supported	:	Yes
			Product Type (Cable Plug)	:	Passive Cable
			USB Capable as a Device	:	No
			USB Capable as a Host	:	No
			Decoded VID	:	0x2b1d ()
		Cert Stat	:	0x00000000
			XID	:	0x0
		Product		:	0x15120001
			bcdDevice	:	0x1
			USB Product ID	:	0x1512
		Product VDO 1	:	0x11082043
			USB Highest Speed	:	USB4 Gen3
			Vbus Current Handling	:	5A
			Maximum Vbus Voltage	:	20V
			Cable Termination Type	:	Vconn Not Required
			Cable Latency	:	<10ns (~1m)
			Connector Type	:	USB Type-C
			VDO version	:	Version 1.0
			Firmware Version	:	0x1
			HW Version	:	0x1
		Product VDO 2	:	0x00000000
		Product VDO 3	:	0x00000000
	Partner Modes 0:
		SVID	:	0xff01
		VDO	:	0x1c0045
	Partner Modes 1:
		SVID	:	0x8087
		VDO	:	0x0001
	Partner Identity :
		ID Header	:	0x4cc01e91
			USB Vendor ID	:	0x1e91
			Product Type (DFP)	:	PDUSB Hub
			Modal Operation Supported	:	Yes
			Product Type (UFP)	:	PDUSB Hub
			USB Capable as a Device	:	Yes
			USB Capable as a Host	:	No
			Decoded VID	:	0x1e91 ()
		Cert Stat	:	0x00000000
			XID	:	0x0
		Product		:	0xde430069
			bcdDevice	:	0x69
			USB Product ID	:	0xde43
		Product VDO 1	:	0x0d00003b
			USB Highest Speed	:	USB4 Gen3
			Alternate Modes	:	0x7
			Device Capability	:	0xd
			UFP VDO Version	:	Version 1.0
		Product VDO 2	:	0x00000000
			USB3 Max Power	:	0x0
			USB3 Min Power	:	0x0
			USB4 Max Power	:	0x0
			USB4 Min Power	:	0x0
		Product VDO 3	:	0x00000000

Connector 1 Capablity/Status
	Operation Mode:		DRP
	Alternate Modes Supported:
		No Local Modes listed with typec class

Connector 2 Capablity/Status
	Operation Mode:		DRP
	Alternate Modes Supported:
		No Local Modes listed with typec class

```


