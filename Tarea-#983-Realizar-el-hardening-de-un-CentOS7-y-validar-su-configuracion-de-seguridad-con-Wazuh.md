Para poder hacer esto necesitamos instalar tanto CentOS como Wazuh

![image](https://github.com/ValeriaG29/Security_sec1_Val/assets/54336086/15e12a57-a4e5-4f86-b799-b5d4353949e9)

Usamos Wazuh OVA que utilizaremos en una maquina virtual en virtualbox.

![image](https://github.com/ValeriaG29/Security_sec1_Val/assets/54336086/de421ac1-e252-4262-b873-531624f5c001)

Accedemos a la IP de nuestra maquina y en esta encontraremos el wazuh
Primero debemos tener el wazuh instalado

![image](https://github.com/ValeriaG29/Security_sec1_Val/assets/54336086/a159c517-5a73-41ee-9485-359e364a1b4d)

Una vez dentro del wazuh tendremos que ir al apartado de agentes para crear uno nuevo y llenamos campos de acuerdo a nuestro sistema (CentOS7) y la dirección IP de nuestro servidor.

![image](https://github.com/ValeriaG29/Security_sec1_Val/assets/54336086/9d917b62-bc71-41ba-8456-832506f73e2f)

Instalamos el agente y se ejecuta con el comando que se nos genera en wazuh.

![image](https://github.com/ValeriaG29/Security_sec1_Val/assets/54336086/3075d2ad-3ef9-4f9b-a6d2-b30e91c55a6d)

En este punto el estatus ya se está ejecutando por lo que en el wazuh debe aparecer.

![image](https://github.com/ValeriaG29/Security_sec1_Val/assets/54336086/b92f9a48-74bf-40a9-880e-58163cd66bb9)

Y en este punto ya lo revisamos y vemos que si sale el agente en nuestro wazuh.

![image](https://github.com/ValeriaG29/Security_sec1_Val/assets/54336086/2e62cb4d-bbc8-437a-a275-291e3988d04d)


![image](https://github.com/ValeriaG29/Security_sec1_Val/assets/54336086/7ce77c5b-e9fd-4bda-bb6a-0981802f85f5)

