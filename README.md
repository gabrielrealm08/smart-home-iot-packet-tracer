# Smart Home IoT Network – Cisco Packet Tracer

A smart home network in which IoT sensors trigger automated actions on their own: motion switches on a light, opening the door starts a security camera, and smoke starts a fire sprinkler and a siren. Built in Cisco Packet Tracer as the final project for **Networking Operating Systems & IoT Networks (BAI0176)**. Grade: **5 (excellent)**.

![Network topology](01-topology.png)

## What it does

| Scenario | Sensor (measures) | Actuator (acts) |
| --- | --- | --- |
| Comfort | Motion detector | Hallway light on / off |
| Security | Front door opens / closes | Security webcam on / off |
| Fire safety | Smoke level ≥ 0.1 / < 0.05 | Fire sprinkler + siren on / off |

Sensors report to a central IoT server, the server evaluates six automation rules, and actuators respond, with no human input. The fire rule uses two thresholds (hysteresis) so the sprinkler does not switch on and off while the smoke level fluctuates. Every device can also be monitored and controlled from a web dashboard on a laptop or smartphone.

## Network design

Two IPv4 subnets joined by a Cisco 2911 router:

| Network | Subnet | Contents |
| --- | --- | --- |
| A – Home & IoT | 192.168.10.0/24 | Switch, Wi-Fi access point (WPA2-PSK), 7 IoT devices, laptop, smartphone |
| B – Servers | 192.168.20.0/24 | Switch, IoT server, admin PC |

Separating IoT devices from servers applies network segmentation: all traffic between them must pass through the router.

| Device | Address | Method |
| --- | --- | --- |
| Router Gi0/0 / Gi0/1 | 192.168.10.1 / 192.168.20.1 | Static (default gateways) |
| IoT server | 192.168.20.10 | Static (DNS, HTTP dashboard, IoT rules) |
| Admin PC | 192.168.20.20 | Static |
| IoT devices, laptop, phone | 192.168.10.100–254 | DHCP from the router |

### Router configuration

```
hostname SmartHome-R1
interface gigabitEthernet0/0
 description HOME-IOT-LAN
 ip address 192.168.10.1 255.255.255.0
 no shutdown
interface gigabitEthernet0/1
 description SERVER-LAN
 ip address 192.168.20.1 255.255.255.0
 no shutdown
ip dhcp excluded-address 192.168.10.1 192.168.10.99
ip dhcp pool HOME-IOT
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 192.168.20.10
```

## Technologies used

- IPv4 subnetting, default gateways and routing between subnets
- DHCP (router as DHCP server) and DNS (`iot.smarthome.lab` A record)
- Ethernet switching, ARP and Wi-Fi (WPA2-PSK)
- TCP/UDP and ports (HTTP 80, DNS 53, DHCP 67/68)
- IoT registration server, sensors, actuators and rule-based automation with hysteresis

## Testing

- Pings from the laptop to the server by IP and by hostname: 0% packet loss, TTL 127 (one router hop)
- All six rules verified in Realtime mode
- Simulation Mode: observed DHCP DORA, the Discover broadcast being discarded by every non-server device, and the router stopping the broadcast at the subnet boundary

## How to open it

1. Install [Cisco Packet Tracer](https://www.netacad.com/) (free with a Cisco Networking Academy account).
2. Open `SmartHome_IoT_GabrielOyibo.pkt`.
3. Press the fast-forward button (>>) until all links are green.
4. Dashboard: on the laptop, open Desktop → Web Browser → `iot.smarthome.lab`.
5. Trigger the sensors by holding **Alt** and moving over (motion) or clicking (door, car for smoke) the devices.

## Files

| File | Contents |
| --- | --- |
| `SmartHome_IoT_GabrielOyibo.pkt` | Packet Tracer project |
| `Smart Home IoT Network – Project Documentation (BAI0176).docx` | Full project documentation (Word) |
| `Smart Home IoT Network – Presentation.pptx` | Presentation slides (PowerPoint) |
| `01-topology.png` | Network topology screenshot |

## Author

Gabriel Oyibo – Computer Science, University of Nyíregyháza
