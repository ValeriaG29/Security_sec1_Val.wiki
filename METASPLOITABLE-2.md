Realizar el hardening de un CentOS7 y validar su configuracion de seguridad con Wazuh


Primero, con la direccion ip del objetivo revisamos los puertos que tiene vulnerables.

![image](https://github.com/ValeriaG29/Security_sec1_Val/assets/54336086/8d76be25-5607-43c7-adf5-0fb1d0d39ee1)


Se utiliza el comando msfconsole pues es un framework que viene con kali linux que nos ayudará para esta prueba de concepto.

![image](https://github.com/ValeriaG29/Security_sec1_Val/assets/54336086/3373099c-a11c-4fd1-b300-2e9b0cc6a6ac)

para esta prueba, usaremos el puerto 25 smtp, que pertenece al puerto de correos electrónicos.
ahora hacemos el comando search smtp_enum es una utilidad que se utiliza para enumerar usuarios en un servidor SMTP. 

Después de ejecutar este comando, el usuario puede utilizar diferentes opciones específicas del módulo para configurar el escaneo. En este caso, al ejecutar show options, se muestran las opciones disponibles para este módulo en particular. Algunas de estas opciones incluyen:

RHOSTS: Especifica el o los hosts objetivo a escanear.
RPORT: Especifica el puerto SMTP en el que escanear (por defecto, el puerto 25).
THREADS: Especifica el número de hilos concurrentes para el escaneo.
UNIXONLY: Indica si se deben omitir los servidores con banner de Microsoft cuando se prueban usuarios de Unix.
USER_FILE: Especifica la ruta del archivo que contiene una lista de cuentas de usuarios probables.

![image](https://github.com/ValeriaG29/Security_sec1_Val/assets/54336086/5417c6d2-928f-424e-b12a-0d64efdf8f22)
![image](https://github.com/ValeriaG29/Security_sec1_Val/assets/54336086/4a517323-bdd6-47e1-8d7e-446ea476b013)

En Metasploit, RHOSTS se refiere a los hosts objetivo que se escanearán o atacarán. En este caso la IP del objetivo.

![image](https://github.com/ValeriaG29/Security_sec1_Val/assets/54336086/e73ee032-5c02-447c-881f-db51d465ced1)

ahora cuando se hace el exploit muestra los usuarios encontrados en el servidor SMTP. Estos son los nombres de las cuentas de usuario que se encontraron durante el escaneo

![image](https://github.com/ValeriaG29/Security_sec1_Val/assets/54336086/f2a36873-4642-477c-bc6c-9eda23eeae80)

Si usamos hydra podemos hacer un ataque de fuerza bruta que en este caso es de un usuario man de los tantos que nos saco. Y lo interesante aqui es la respuesta que nos devuelve, no está usando ningúna autenticación.

![image](https://github.com/ValeriaG29/Security_sec1_Val/assets/54336086/f81348cf-9513-4941-822a-caec595071af)

Esto es un poco de la interacción que se puede hacer con este puerto. Ya que aún así necesitamos un correo registrado valido para tener un destinatario, pero no significa que este tipo de entradas permitan hacer cosas como phishing hacia nuestra propia empresa o a otras personas o empresas.

![image](https://github.com/ValeriaG29/Security_sec1_Val/assets/54336086/9d330344-62b4-4948-a804-aac2bb6bcb05)
