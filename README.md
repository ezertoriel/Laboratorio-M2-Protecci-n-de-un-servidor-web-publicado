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
| Publica | Router e0/0 | 200.8.63.1/30 |
| Publica | Router e0/1 | 200.8.63.5/30 |
| Publica | Atacante Linux e0| 200.8.63.6/30 |
| Publica | Fortigate p1 | 200.8.63.2/24 |
| Privada | Fortigate p2 | 172.8.63.1/24 |
| Privada | Server e1 | 172.8.63.2/24 |


---

## Configure una comunidad SNMP de solo lectura en el router y demuestre que las lecturas


---

## Muestra de Lectura del servidor Zabbix hacia el router y no Escritura

