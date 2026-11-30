# Practica-Final

# Seg-Parcial-Redes

## Link del Video

https://youtu.be/oxwDMqbJW1U

---

## Propósito
Tener servicio de SNMP en la red, un Router DHCP que este dando direcciones IP a los dispositivos, y un servicio Zabbix para monitorear los dispositivos (Router y Switch). Complementado con direccionamiento VLAN, y por Seguridad un Servidor Radius de NPS por Windows Server. Debido a estandares de Seguridad tambien se implementaron algunas configuraciones conforme al estandar CIS al equipo del Switch.

## Descripción de lo Implementado
En esta topología se implementó un Servidor Radius para autenticación del usuario del Switch, un Servidor Zabbix con SMB con conexión de solo lectura en el Router, también implemente SSH entre el switch y el Router, un Script que ayudaba a implementar normas del CIS y por último hubo un Router DHCP con Router-on-Stick y dos vlan la VLAN10 de servidores y VLAN20 de Usuarios. 

## Diagrama Lógico
<img width="1024" height="765" alt="image" src="https://github.com/user-attachments/assets/170d096a-36a9-41e7-8e3c-2a79c6806b81" />


---
## Topologia
<img width="663" height="457" alt="image" src="https://github.com/user-attachments/assets/e0830fe6-a692-4516-b29c-55bc6e10720a" />



---

## Dispositivos utilizados
1. Router (DHCP)
2. Switch
3. Servidor (SNMP)
4. Servidor (NPS)
5. Usuario (Linux)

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

