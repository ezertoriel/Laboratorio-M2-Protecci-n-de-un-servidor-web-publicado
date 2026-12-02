# Practica-Final

# Seg-Redes

## Link del Video


---

## Propósito
El propósito de esta práctica es poder comprobar la seguridad del firewall ante ataques externos teniendo un servidor vulnerable. Y cual sería la respuesta ante los incidentes.

## Descripción de lo Implementado


## Diagrama Lógico
<img width="1413" height="736" alt="image" src="https://github.com/user-attachments/assets/695c948a-ab9f-4cd7-be62-665f71bc8643" />


---
## Topologia
<img width="326" height="386" alt="image" src="https://github.com/user-attachments/assets/15d3d1bd-eead-4de4-8205-7b2586ab9b47" />



---

## Dispositivos utilizados
1. Router (ISP)
2. Fortigate
3. Servidor (Web-Server)
4. Atacante (Linux)


---

## Direccionamiento IP (basado en los ultimos digitos de mi matricula 0863)
| Red | Equipo/Puerto | IP |
| :--- | :---: | ---: |
| VLAN10 | Router GIG0/0.10 | 10.8.63.1 |
| VLAN20 | Router GIG0/0.20 | 10.8.64.1 |
| LAN | Switch VLAN10 | 10.8.63.5 |
| VLAN10 | Server Zabbix e1 | DHCP |
| VLAN10 | Server NPS e0 | 10.8.63.10 |
| VLAN20 | Usuario e0 | DHCP |


---

## Configure una comunidad SNMP de solo lectura en el router y demuestre que las lecturas


---

## Muestra de Lectura del servidor Zabbix hacia el router y no Escritura

