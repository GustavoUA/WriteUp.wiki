<img width="554" alt="image" src="https://github.com/user-attachments/assets/6dc0ef73-179a-4478-9b66-bd0f14159ffc">


Comenzamos con un **nmap -p- --open -sS -sC -sV --min-rate 2000 -n -vvv -Pn 172.17.0.2**


<img width="185" alt="image" src="https://github.com/user-attachments/assets/f8d50cc8-c603-4293-9135-3cd30a7b08a6">


Seguimos con un **enum4linux 172.17.0.2**, Donde descubrimos dos usuario **memehydra** y **memesploit**


<img width="323" alt="image" src="https://github.com/user-attachments/assets/258c1b2c-604f-419b-a333-b733a63bbd95">


Descubriendo los directorios compartidos por los puertos **139** y **445**


<img width="315" alt="image" src="https://github.com/user-attachments/assets/b1688bc5-da3a-4335-b36e-3916332bf0d2">


Teniendo los usuarios, ya solo nos queda realizar fuerza bruta **crackmapexec smb 172.17.0.2 -u 'memesploit' -p /usr/share/wordlists/rockyou.txt**
descubriendo su contraseña.


<img width="475" alt="image" src="https://github.com/user-attachments/assets/781b1516-8d9f-40a3-9c7f-b9731155c89c">


Como vemos tenemos un usuario y una contraseña pero no tenemos permisos ni acceso a nada, lo cual nos llevará a añadir la máquina victima al **/etc/host**, de esta forma veremos la web que corre por este puerto


<img width="826" alt="image" src="https://github.com/user-attachments/assets/992552d9-e4c4-40fb-9727-cceb87ed47a6">


Tras esto, deberemos crear un diccionario personalizado, con el contenido que tiene la web, para ello usaremos **cewl -w diccionario_personalizado.txt http://memehydra.dl**


<img width="367" alt="image" src="https://github.com/user-attachments/assets/f0a26746-27e5-4aa5-b833-a326bf4546b2">


Ahora volveremos a usar **crackmapexec smb 172.17.0.2 -u 'memehydra' -p diccionario_personalizado.txt** y obtendremos la pass de este usuario


<img width="436" alt="image" src="https://github.com/user-attachments/assets/0e7693d5-8a1e-4429-9486-d234ba483b06">


Ahora veremos los persmisos del usuario **memehydra** sobre el **SMB**, para esto haremos **smbmap -H 172.17.0.2 -u memehydra -p fuerzabrutasiempre**


<img width="476" alt="image" src="https://github.com/user-attachments/assets/3a35c5ee-141e-4cb8-980f-5215a402babd">


Ahora entraremos en el directorio para ver el contenido **smbclient -U memehyra%fuerzabrutasiempre //172.17.0.2**


<img width="359" alt="image" src="https://github.com/user-attachments/assets/b7fed0ba-8f63-423a-9e4b-33db29a54499">



Al listar el contenido vemos **secret.zip**


<img width="350" alt="image" src="https://github.com/user-attachments/assets/256554a8-f24c-4a4e-88f3-f1103d95fc53">


Lo descargaremos con **get secret.zip**


<img width="460" alt="image" src="https://github.com/user-attachments/assets/b443c71e-d948-48aa-a3d6-209ed3a0947e">


Comprobamos que nos pide una contraseña, así que, usaremos **zip2john secret.zip > secret** creando un hash que se guarda en **secret**
y que ahora explotaremos


<img width="466" alt="image" src="https://github.com/user-attachments/assets/515a45cd-c0e2-4e73-adb0-a44195b911d8">


Tras usar unos 5 diccionarios y no encontrar nada, me he puesto a mirar el código fuente de la web buscando algo que pueda servir de forma clara como pass, encontrando **memesploit_ctf**


<img width="708" alt="image" src="https://github.com/user-attachments/assets/1e91256d-c083-4877-8fa9-7ff48d141059">


Tras probarlo, funciona correctamente y descargamos el contenido


<img width="225" alt="image" src="https://github.com/user-attachments/assets/3aea651a-0114-4fe5-bc37-3fb1a61755ec">


Descubriendo un usuario y contraseña para el acceso por **ssh** 


<img width="160" alt="image" src="https://github.com/user-attachments/assets/c9914cc7-eb64-49a8-a1dc-936d118ef3a3">


Observamos que ya tenemos acceso a la máquina.

<img width="319" alt="image" src="https://github.com/user-attachments/assets/57e67811-204a-4719-940e-28bdf2741516">


Tras realizar un **sudo -l**, vemos que podemos escalar privilegios explotando el binario. **/usr/sbin/service**


<img width="452" alt="image" src="https://github.com/user-attachments/assets/ac80240f-26d4-4f4c-be02-2141603462fc">


No logro escalar privilegios por este medio, con lo que reviso la máquina y encuentro realizando **ps -faux** un proceso que se llama 
**login_monitor**


<img width="453" alt="image" src="https://github.com/user-attachments/assets/1bcc9df4-741a-4855-90cc-50602d3613a7">


Tras buscarlo por la máquina lo encuentro en el siguiente directorio **/etc/login_monitor** accedemos a este con un **cd /etc/login_monitor**
tras listarlo con **ls** me encuentro los siguientes archivos.


<img width="386" alt="image" src="https://github.com/user-attachments/assets/382c7ff3-5e4c-4a36-a9a6-9caba5659380">


Accemos al primero, **cat actioban.sh**, deduciendo que genera una ip cuando se conectan al equipo ya sea permitida o no, lo registra en **# Ruta del archivo que simula el registro de bloqueos BLOCK_LOG="/tmp/block_log.txt"**


<img width="408" alt="image" src="https://github.com/user-attachments/assets/7491daa2-7998-4753-9bdd-7ffd05209f86">
<img width="308" alt="image" src="https://github.com/user-attachments/assets/b77a3966-5d6a-429f-a0bf-9026d5d44049">


Así que como veo que esto se ejecuta cada vez que entramos a la máquina, pues añado una nueva linea **chmod u+s /bin/bash**


<img width="337" alt="image" src="https://github.com/user-attachments/assets/09b1cdbb-e408-481c-a82c-1101464272ff">


Me abro una nueva terminal y vuelvo a acceder via **ssh**, **ssh memesploit@172.17.0.2** y verifico que ahora me ha cambiado el prompt,
con lo que solo me queda realizar es un **/bin/bash -p**


<img width="238" alt="image" src="https://github.com/user-attachments/assets/6705c09e-af94-415b-bc4d-7ccbe027dbf0">















