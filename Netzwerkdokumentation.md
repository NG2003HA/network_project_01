# Netzwerkprojekt 01 – Unternehmensnetzwerk mit VLANs

## 1. Projektbeschreibung
In diesem Projekt wurde ein kleines Unternehmensnetzwerk mit Cisco Packet Tracer geplant und konfiguriert.

## 2. Netzwerkkomponenten
- Cisco Router 2911
- Cisco Switch
- Server
- Client-PCs

## 3. Netzwerksegmentierung

| VLAN | Name | Netzwerk |
|---|---|---|
| 10 | MANAGEMENT | 192.168.10.0/24 |
| 20 | USERS | 192.168.20.0/24 |

## 4. Router-Konfiguration
Die Kommunikation zwischen den VLANs wurde mit Router-on-a-Stick eingerichtet.

## 5. Server
- IP-Adresse: 192.168.10.10
- Subnetzmaske: 255.255.255.0
- Gateway: 192.168.10.1
- DNS: 192.168.10.10

## 6. DHCP
Für das VLAN 20 wurde ein DHCP-Pool eingerichtet.

## 7. Netzwerkdienste
- DHCP
- DNS
- HTTP

## 8. Testergebnisse
Die Netzwerkverbindungen und die Kommunikation zwischen den VLANs wurden getestet.

## 9. Verwendete Software
Cisco Packet Tracer
