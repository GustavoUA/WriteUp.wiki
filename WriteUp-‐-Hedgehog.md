
<img width="499" alt="image" src="https://github.com/user-attachments/assets/62952c3a-9313-485b-a0b7-fb73c9a9dd82">



Cuando realizamos el **nmap -p- --open -sT --min-rate 5000 -vvv -n -Pn -sC 172.17.0.2 -oG allPorts** descubrimos los siguientes puertos

<img width="470" alt="image" src="https://github.com/user-attachments/assets/27bd5e74-ddc9-4853-a7b3-4e134c0bf47c">

Al ver el puerto 80 analizamos la web, viendo únicamente la palabra **tails**, así que miramos su código fuente y vemos lo mismo.


<img width="307" alt="image" src="https://github.com/user-attachments/assets/57d04a2e-9fbb-45b3-b476-8ce737de42f2">


Así que, haremos una fuerza bruta con **hydra**, usaremos **tails** como usuario y usaremos el diccionario **rockyou** para las contraseñas, lo haremos de la siguiente forma:  **hydra -l tails -P /usr/share/wordlists/rockyou.txt ssh://172.17.0.2**, descubriendo la contraseña del usuario.

<img width="417" alt="image" src="https://github.com/user-attachments/assets/5b1ab572-0061-4092-ba15-7afe6094a49b">


Ahora accederemos por **ssh**, para este cometido haremos **ssh tails@172.17.0.2** y pondremos la contraseña obtenida anteriormente.


<img width="334" alt="image" src="https://github.com/user-attachments/assets/1deea36e-a44a-4512-bfb6-5ec3c4899367">


ya hemos ganado acceso como usuario, ahora debemos escalar privilegios, **sudo -l** 

<img width="326" alt="image" src="https://github.com/user-attachments/assets/36e30484-7e0e-4ca8-9806-45f7a740a308">


Descubrimos que para ser usuario **sonic** debemos de ejecutar cualquier binario, con lo que nos bastará con poner el siguiente comando **sudo -u sonic /bin/bash**

<img width="284" alt="image" src="https://github.com/user-attachments/assets/a7b8158e-8743-4f38-89e4-9a9b46321180">

Ahora para ser root volvemos a ejecutar **sudo -l** descubriendo que no necesitamos explotar ningun **binario**


<img width="298" alt="image" src="https://github.com/user-attachments/assets/0e0fc641-2932-452a-a7bd-54d2928a6fc4">

con lo que escalaremos privilegios de root de la siguiente manera **sudo su**


<img width="193" alt="image" src="https://github.com/user-attachments/assets/d3e2e3ad-cf37-4e9e-a00a-d349d2a10dae">










