Con la instalación del ClearOS se podrá acceder mediante el navegador con la ruta IP que da desde la máquina virtual, siempre y cuando se haga desde las misma red. En esta caso se usó la red en modo bridge con el host.

![image](https://github.com/ValeriaG29/Security_sec1_Val/assets/54336086/b3a0f423-2f24-4298-8062-4cfac764020c)

En este caso no descargamos nada

![image](https://github.com/ValeriaG29/Security_sec1_Val/assets/54336086/ab5e2241-ec85-4073-8a0b-1351d82d9c5a)

Para poder completar nuestra tarea necesitamos crear una subred, de esta manera las maquinas que se conecten a esta pasaran el tráfico a partir del firewall hacia la máquina conectada.

![image](https://github.com/ValeriaG29/Security_sec1_Val/assets/54336086/fbfb0c1f-8632-4f87-a11d-2144add65538)

En esta parte tendremos que modificar estos campos en caso de ser necesario, lo importante en esta parte es que la máquina que conectemos a la subred debe estar con una IP dentro de este rango de IPs además de tener el Gateway configurado en el mismo que el que aparece aquí.

![image](https://github.com/ValeriaG29/Security_sec1_Val/assets/54336086/cadffc52-ffb8-4ad8-aab7-370ae022a14b)

Una vez hecho eso tendremos que acceder al apartado de firewall donde tendremos que establecer las reglas que queramos para nuestro firewall. Existe incluso una versión de firewall más tradicional donde establecemos la IP junto con la acción, pero esta versión es bastante simple.

![image](https://github.com/ValeriaG29/Security_sec1_Val/assets/54336086/c32fda40-dc8d-44f4-bf47-803c032656dd)

Recordemos que para el caso de Metasploitable tenemos estos puertos abiertos, muchos de ellos son puertos que no necesariamente tienen que estar cerrados. En algunos casos necesitan alguna contraseña pero otro si deberían de cerrarse.

![image](https://github.com/ValeriaG29/Security_sec1_Val/assets/54336086/f11b512f-d3f4-4b15-b338-624bcc273414)
![image](https://github.com/ValeriaG29/Security_sec1_Val/assets/54336086/70166269-1d6c-42be-93e7-dee20d8836fc)

Por útlimo, en nuestra máquina de metasploitable tendremos que cambiar la dirección IP a una que se encuentre en el rango que definimos en la subred, además de cambiar el gateway.

![image](https://github.com/ValeriaG29/Security_sec1_Val/assets/54336086/a4acd2ef-b0bc-4f4d-865c-4079a7cdc8bc)



