# Practica-Final Seg-Redes

## Link del Video
https://youtu.be/mV8vw16M2JE


## Propósito
El propósito de esta práctica es poder comprobar la seguridad del firewall ante ataques externos teniendo un servidor vulnerable. Y cual sería la respuesta ante los incidentes.


## Descripción de lo Implementado
En esta práctica de Laboratorio M2: Protección de un servidor web publicado, he implementado protección contra ataques DoS, WAF para detectar inyecciones SQL y XSS, IPS con firmas que bloquean y ponen en cuarentena con periodo de tiempo al atacante indicando la dirección IP de origen, IP Virtual para proteger la identidad del servidor en la red e identificadores de mi matricula y nombre con el fin de demostrar quien realizo este laboratorio. 

## Diagrama Lógico
<img width="1376" height="768" alt="image" src="https://github.com/user-attachments/assets/6cec87b5-1a5e-41a3-b062-dd4789ddd51c" />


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

##  Publicación. Publique el servidor mediante una IP virtual (port forwarding) solo en el puerto del servicio web.
<img width="1363" height="521" alt="image" src="https://github.com/user-attachments/assets/9e794a37-2ec4-4eae-899b-781ab2f3816b" />

<img width="1366" height="723" alt="image" src="https://github.com/user-attachments/assets/3b469ee1-f99c-4de2-bd45-9784ee40b8d3" />



## WAF. Aplique un perfil WAF y demuestre el bloqueo de una inyección SQL y de un XSS.
---
### Bloqueo de Inyección SQL

<img width="678" height="667" alt="image" src="https://github.com/user-attachments/assets/a7e5deb5-d062-46cf-90ea-22fe6451a419" />
<img width="1366" height="576" alt="image" src="https://github.com/user-attachments/assets/c92d52f1-bca8-4aa1-9e53-32ceedcf71c4" />

---

### Bloqueo de XSS

<img width="1359" height="655" alt="image" src="https://github.com/user-attachments/assets/ac09b560-09f6-4ea9-a0a3-fb477f027806" />
<img width="1364" height="683" alt="image" src="https://github.com/user-attachments/assets/bf36dc30-22e5-4244-9790-617fb98d3a13" />

---

## Protección DoS. Configure una política DoS contra SYN flood y escaneo de puertos

### Escaneo de Puerto y Syn Flood

<img width="684" height="661" alt="image" src="https://github.com/user-attachments/assets/69249621-8d5b-4248-9494-49208bb919b0" />


---

### Anomalia Detectada.

<img width="1366" height="722" alt="Logs DoS,SynFlood" src="https://github.com/user-attachments/assets/c52cc834-059c-402f-93e8-a16175f7d686" />
<img width="1366" height="721" alt="Logs DoS,Port_Scan" src="https://github.com/user-attachments/assets/bbe09f29-e4f1-4e55-a688-c68cd4f10392" />


##  IPS y cuarentena. Cree un sensor IPS o una firma que detecte un ataque contra el servidor, lo bloquee y ponga al atacante en cuarentena.

<img width="1365" height="677" alt="IPS Funcionado con logs" src="https://github.com/user-attachments/assets/d7424f78-b609-4181-b65e-0bc715564e7c" />
<img width="1362" height="681" alt="image" src="https://github.com/user-attachments/assets/dd882349-03dc-42b6-8fc1-77113a73ed00" />



