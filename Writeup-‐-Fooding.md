
<img width="497" alt="image" src="https://github.com/user-attachments/assets/e9111d02-9cc5-45c1-b9d9-6b1409939889">


Empezamos realizando un **nmap -p- --open -sS -sC -sV --min-rate 2000 -n -vvv -Pn 172.17.0.2** descubriendo los siguientes puertos


<img width="229" alt="image" src="https://github.com/user-attachments/assets/c8ebc828-2a61-4a58-b366-61255fc5dfa6">

al comprobar los puertos por navegador encontramos en el puerto 8161 un portal de login


<img width="604" alt="image" src="https://github.com/user-attachments/assets/1fbdaa53-79be-4b1f-8fa0-cb09770a5b76">


Compruebo que puedo acceder usando **admin:admin** y vemos un gestor de mensajes llamado **ACTIVEMQ**


<img width="946" alt="image" src="https://github.com/user-attachments/assets/a737595e-5011-4b88-9e62-9342cd94a8e3">


Tras hacer click en **Manage ActiveMQ broker** ya podemos ver la versión del gestor.


<img width="456" alt="image" src="https://github.com/user-attachments/assets/9f489d9d-fb17-43ae-a53a-e6148a65ed38">

Así que, buscamos en google este gestor de mensajes donde encontramos un exploit **https://github.com/NKeshawarz/CVE-2023-46604-RCE/tree/main?tab=readme-ov-file**, lo descargamos con **git clone** 

<img width="308" alt="image" src="https://github.com/user-attachments/assets/bef5bbbe-5ca6-47a0-b119-1b59ddd13086">

Entramos en el directorio y damos permisos al exploit

<img width="166" alt="image" src="https://github.com/user-attachments/assets/451efe94-aeb9-4488-b809-64f8f16fc59a">

vemos la **ayuda** para entender y ver como funciona.

<img width="410" alt="image" src="https://github.com/user-attachments/assets/b5ce0025-e343-40ff-972c-de5cc5fa5ebe">

Así que, tras revisar el archivo **poc.xml** hay que cambiar una linea por una **reverse-shell**

<img width="449" alt="image" src="https://github.com/user-attachments/assets/76412671-4ba1-4f5f-84e8-b8bcaf9d229b">

Tras cambiar lo que he remarcado, quedaría de la siguiente manera, he puesto **mi ip y mi puerto**

<img width="459" alt="image" src="https://github.com/user-attachments/assets/97f22268-9c6c-48cf-bcee-a6e44ba2bb04">

Así que, lo siguiente sería poner nuestro equipo en **escucha** con **nc -lvnp 1234** y otra shell compartiendo el recurso, **python -m http.server 90**

<img width="268" alt="image" src="https://github.com/user-attachments/assets/d0f80a68-cd6d-4452-956f-303dfc7c67eb">
<img width="247" alt="image" src="https://github.com/user-attachments/assets/c4ff92f2-42cb-4670-a9f1-10326bf0567c">


Ahora iniciaremos el script y ya tendremos acceso a la máquina victima.

<img width="347" alt="image" src="https://github.com/user-attachments/assets/4246c937-3bf4-4691-9cf6-3b6a78198729">
<img width="398" alt="image" src="https://github.com/user-attachments/assets/f71a6910-2c4d-4fd9-a12a-162b122f2ae5">













