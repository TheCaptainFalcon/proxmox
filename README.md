# Linux Home Lab with Proxmox VE
## Planned Implementation Intro

This documents the planned implementation for the physical aspect in regards to power and remote connectivity redundancy measures. 

In its current state, the home lab relies on BIOS settings that enable automatic reboot when there is a loss of power.

This in theory should be enough at the bare minimum, however this can be improved to further optimize uptime availability.


## Diagram of Improved Redundancy Workflow

![](./images/homelab_flow_light.png)

# Explanation of the Redundancy Workflow

## Step 1: Receptacle/Outlet to Uninterruptible Power Supply (UPS)

![](./images/step1.png)

A 600VA/330w Pure Sine Wave UPS will be inserted into a 15/20amp 120v residential wall plug.

This UPS will determine whether its battery gets used during a power outage or will be bypassed when energized by utility power.

This low capacity is more than sufficient to power appliances for a short time to send out notifications of a power outage and to expect shutdown procedures momentarily.

## Step 2: UPS to Power Distribution Unit (PDU)

![](./images/step2.png)

The PDU will provide metering functionality, expand UPS ports, and allow network control of each individual outlet. 

Most cheaper consumer UPS units have either an all or nothing option, which makes troubleshooting for testing finnicky. 

In addition, this will help for instances when any individual appliance/component is facing issues and a manual shutdown override is needed.

The expected continuous load for the UPS and PDU must handle the following:
- Smart Camera: 15w
- Mesh Router: 20w
- Modem: 20w
- PC/Server: 15-60w (idle to light load)*

Total: 70-115w

This is a generalized estimate, but the load is light enough that there is a more than sufficient cushion for any likely load variability.

### Device #1 - PC:

The only thing to really consider is the difference from the PC being on idle to power a small scale server and light usage where a browser is also used.

The PC in question is a stock Dell Optiplex 5060 SFF that has 24GB of DDR4 UDIMM RAM. The Proxmox distro OS is on a 256GB M.2 SSD, along with all the other OS files and logs.

As a future-proofing measure, internal storage and RAM should be expanded, but this is not an immediate need.

### Device #2 - Smart Camera:

This acts as another redundancy layer as sometimes the PC may malfunction at any point, whether this is prior to the boot process or in regular operation.

The camera provides another set of eyes to see exactly what's going on, while also allowing for remote hands when all measures have been exhausted and emergency intervention is needed.

### Device #3-4 - Router and Modem:

This is mostly self-explanatory. These are kept on as part of the PDU chain to ensure network connectivity when power outages are limited to the individual house.

When routers need a manual reboot, this can be done as well.

## Step 3: PC/Server Boot Login Methods

![](./images/step3.png)

Continuing down the path from the PC/Server, in order to access the shell during its normal boot process, login credentials must be provided.

This can be done manually either by said admin or remote hands through another trusted individual. If this cannot be done, then remote SSH is the other option.

However, this process is locked down by only enabling SSH by individuals within the PC/Server's Tailscale network.

Upon success, the boot login will continue enabling access to the Proxmox VE Shell, which also unlocks the ability to access its web GUI as well.

## Step 4: Proxmox Web GUI Functions

![](./images/step4.png)

### LXC Container #1:

The Proxmox Web GUI is already setup with 1 LXC container running Debian to allow for seamless transition and compatibility to house the dedicated server.

This container has an allocated partition of 32GB of space with 4 CPU cores and up to 4GB of RAM.

As this is a small scale server for gaming purposes, it is more than sufficient at the moment.

### LXC Container #2:

This is a work in progress, as this will be a container dedicated for dashboarding purposes. As there can be a lot variable faults across the host, the OS, or even between different containers or VM's this container will be used to ensure operational efficiency by monitoring different metrics, states, and overall health.

### Ubuntu Virtual Machine (VM) #1;

As the title suggests, this will be used for web browsing purposes for when I need access beyond the CLI/shell. 

However, the boot drive is encrypted and another set of credentials must be entered to even use this VM. This is more of a if you know the login stuff then fine, but if not, then you can't use this specific VM or access its drive contents.

A certain side business that I run is used in this process, as it has strict operations based on state jurisdictions and travel rules.

As all of this can be done remotely, I can operate 90% of its needs without being in the same state.