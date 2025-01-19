<img width="584" alt="image" src="https://github.com/user-attachments/assets/254ed168-80d5-4d58-9939-0bf755c0c53e" />


Empezamos con un **nmap -p- --open -sS -sC -sV --min-rate 2000 -n -vvv -Pn 172.17.0.2**


<img width="670" alt="image" src="https://github.com/user-attachments/assets/68e2c5c1-2ca7-4596-9dd0-20737e8e082d" />


Añadimos la máquina victima en **/etc/hosts**


<img width="388" alt="image" src="https://github.com/user-attachments/assets/88d72e60-fb96-40a1-be7a-827d2ef203c6" />


Vemos que la web está totalmente limpia y no contiene ninguna pista, continuamos con un **gobuster dir -u http://express.dl  -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -x .php,html,txt,zip,jpg,png,py,sh**


<img width="597" alt="image" src="https://github.com/user-attachments/assets/43d92288-fc15-4c70-833d-10ba90ed80a2" />


Encontramos un directorio llamado **binary** al entrar vemos lo siguiente.


<img width="597" alt="image" src="https://github.com/user-attachments/assets/44e5c795-8670-4527-acbf-ca8a3b48d7fd" />


Solo vemos un juego, revisamos el directorio y no encontramos nada, descargamos el juego **game**, y lo abrimos 


<img width="614" alt="image" src="https://github.com/user-attachments/assets/b1841600-163a-4e9a-916a-5da4bc3f2c5f" />


Como tenemos que adivinar los 100 números, y es algo que seria invertir mucho tiempo, analizamos el juego con **ghidra**


<img width="492" alt="image" src="https://github.com/user-attachments/assets/72f1b344-46ca-4c3b-b387-fef3003c01cc" />


Donde analizando el código y cambinado el nombre de las variables, encontramos una función que se llama **hidden_key()** hacemos doble click y nos lleva a su contenido


<img width="470" alt="image" src="https://github.com/user-attachments/assets/8a3bca2d-7bef-4949-8898-50e5dbafe437" />



Como observamos la clave está formada por esas variables, así que nos ponemos encima y vemos su contenido


<img width="284" alt="image" src="https://github.com/user-attachments/assets/4bf1116c-a042-4b76-a0c1-69b54fa7a836" />
<img width="194" alt="image" src="https://github.com/user-attachments/assets/89799646-edc8-4174-a6a4-8ec6ceff3421" />
<img width="187" alt="image" src="https://github.com/user-attachments/assets/dc907648-800e-4884-ac4b-e4be0a695d36" />
<img width="208" alt="image" src="https://github.com/user-attachments/assets/eeae773c-2243-47ea-b266-9e798004667b" />
<img width="291" alt="image" src="https://github.com/user-attachments/assets/c2ef0628-376c-4380-aa8f-8afb85197d5d" />


Como observamos la clave es **P@ssw0rd!#--025163fhusGNFE** todo está escrito al revés, así que, una vez ordenado, entramos por **ssh**, primero creamos un txt con la pass para ver si es correcta 


<img width="584" alt="image" src="https://github.com/user-attachments/assets/dacb0fc7-5b6d-483b-a97a-214bacdf27d7" />


Lanzamos **hydra** para ver si el usuario es **admin**, **hydra -l admin -P pass.txt ssh://172.17.0.2**


<img width="^582" alt="image" src="https://github.com/user-attachments/assets/5beee580-3ee8-40d0-8a18-3763fcb2c165" />


Ya que tenemos usuario y contraseña solo queda entrar por **ssh**, **ssh admin@172.17.0.2**


<img width="552" alt="image" src="https://github.com/user-attachments/assets/9f29156f-467a-4e5f-a80e-d8b222ca3f06" />


Ahora para elevar privilegios hacemos un **sudo -l**


<img width="537" alt="image" src="https://github.com/user-attachments/assets/85a6bbda-cce9-4f6f-bc85-20e0db467d01" />


Como observamos tenemos que ejecutar **/usr/bin/python3 /opt/script/** así que vamos a la ruta **opt** vemos el contenido de **script.py**


<img width="534" alt="image" src="https://github.com/user-attachments/assets/e74ae05a-888f-4158-8a89-89e0b925c1d5" />


Donde observamos que si ejecutamos el **script**, nos da números aleatorios pero no hace nada mas, pero analizando el código vemos una libreria sospechosa que es la de **pytest** así que debemos buscarla y ver que hace, la ruta de la libreria es **/usr/lib/python3.12/**


<img width="306" alt="image" src="https://github.com/user-attachments/assets/32a8b201-4c67-4dbf-88af-dec38c557615" />
<img width="207" alt="image" src="https://github.com/user-attachments/assets/f5c9b223-c1ae-4109-8d08-5ed2690a51b0" />


Al ver el contenido de **pytest.py** y ver que está vacio, escribo en este el siguiente código **import os; os.system("/bin/sh")**, sacado de la web de **GTFOBINS**


<img width="941" alt="image" src="https://github.com/user-attachments/assets/a455907a-2319-486f-a2c2-e7032c9f959e" />
<img width="580" alt="image" src="https://github.com/user-attachments/assets/808efe79-8afb-4137-8b5a-ee113d4c4868" />


Ahora debemos ejecutar el script de la siguiente manera **sudo -u root /usr/bin/python3 /opt/script.py**


<img width="646" alt="image" src="https://github.com/user-attachments/assets/7c8d1e7e-7e26-411d-9e97-bef5bfb9665c" />


Las **flag** de **user** está en **/home/admin** y la **flag de root** está en **/root**


<img width="657" alt="image" src="https://github.com/user-attachments/assets/e452f51b-2a2e-4744-9c4a-d6895cc7f60f" />
















