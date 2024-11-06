<img width="767" alt="image" src="https://github.com/user-attachments/assets/6ed70c80-597e-411d-80b1-35f2fd90c390">

primero hacemos un nmap, **nmap -p- --open -sS -sC -sV --min-rate 2000 -n -vvv -Pn 10.10.11.30** , donde descubrimos los puertos 22 y 80

<img width="443" alt="image" src="https://github.com/user-attachments/assets/2487734e-e80b-458b-94fa-82f86230af5e">

En el puerto 80 encontramos una web, pero tras intentar acceder nos da error, así que lo primordial cuando esto sucede es añadirla a **/etc/hosts**
e intentamos acceder de nuevo, mostrando la siguiente web

<img width="661" alt="image" src="https://github.com/user-attachments/assets/6e5166fc-27b5-4efe-9c6e-89cae15fd69f">

así que procedemos con un **obuster dir -u http://monitorsthree.htb/ -w /usr/share/wordlists/dirbuster/directory-list-lowercase-2.3-medium.txt -x php,txt,py,html,zip,md** descubriendo varios directorios 

<img width="407" alt="image" src="https://github.com/user-attachments/assets/c1a90e41-221b-4e04-95bd-70f78f00c6be">


Así que pruebo hacer un **sqlmap -u http://monitorsthree.htb/forgot_password.php --forms  --dbs -batch**, y descubrimos dos bases de datos

<img width="196" alt="image" src="https://github.com/user-attachments/assets/be1e17e5-7ce5-40b6-8087-cf5848dd3ff6">


Ahora averiguaremos que hay dentro de la base de datos **monitorsthree_db** para ello ejecutaremos el siguiente comando **sqlmap -u http://monitorsthree.htb/forgot_password.php --forms  -D monitorsthree_db --tables  -batch** , donde descubrimos 6 tablas.

<img width="249" alt="image" src="https://github.com/user-attachments/assets/748b9c6d-8328-40e2-b269-94165c1dbd40">

Ahora entraremos en la tabla **users** donde veremos que columnas contiene, para este cometido haremos lo siguiente 
**http://monitorsthree.htb/forgot_password.php --forms  -D monitorsthree_db -T users --columns  -batch** , donde descubrimos 9 columnas...

<img width="136" alt="image" src="https://github.com/user-attachments/assets/b63c5a64-3968-43fb-9f32-0671107ed0cb">

donde descubriremos el contenido de las columnas **username,password** de la siguiente forma **http://monitorsthree.htb/forgot_password.php --forms  -D monitorsthree_db -T users -C username,password --dump  -batch** , obteniendo como resultado...

<img width="267" alt="image" src="https://github.com/user-attachments/assets/5715c90d-6b87-4488-9e60-8f099ee86dbb">

Tras obtener la tabla con los hashes me dispongo a crackearlos usando crackstations, donde solo obtengo el hash del usuario **admin**

<img width="827" alt="image" src="https://github.com/user-attachments/assets/8cbcc73b-4d0f-465c-82e3-2f54848752aa">

tras iniciar sesion en la web y no ver nada, realizo un **FUZZING** de la siguiente manera **ffuf -c -ac -w /usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt -H 'Host: FUZZ.monitorsthree.htb' -u http://monitorsthree.htb** donde descubro un subdominio llamado **cacti**

<img width="440" alt="image" src="https://github.com/user-attachments/assets/b1e49ce0-aa59-45ba-a3ad-c8177acc832f">

descubriendo este portal de login, donde usaremos el usuario **admin**

<img width="587" alt="image" src="https://github.com/user-attachments/assets/f6e4aa6b-c377-4864-8da1-39a5dc27cf4c">

una vez dentro vemos a mano izquierda **import package**

<img width="95" alt="image" src="https://github.com/user-attachments/assets/d8df6558-7740-4729-9eda-4bccab012813">

Donde observamos que necesita subir un archivo **xml** comprimido en **gzip**

<img width="164" alt="image" src="https://github.com/user-attachments/assets/96343a79-3714-4780-88dc-1c680736e9af">


para ello creamos una **reverse-shell** con el siguiente contenido, donde debemos cambiar por **nuestra ip y puerto de escucha** donde tengo marcado.

<img width="573" alt="image" src="https://github.com/user-attachments/assets/01c1f9ee-7988-4ece-a09d-ecdea0662f9c">

una vez tengamos este **script creado** para comprimirlo solo debemos teclear **php shell.php**

<img width="155" alt="image" src="https://github.com/user-attachments/assets/ff72901d-0452-468c-b07b-464aeb766ed5">

Esto generará un archivo **shell.xml.gz** que es el que subiremos, así que primero pondremos nuestra shell en escucha

<img width="200" alt="image" src="https://github.com/user-attachments/assets/dfc3890b-6619-4a76-8f40-b3de0dded5d2">

subiremos el archivo, donde observamos que nos da la ruta donde se guardará.

<img width="888" alt="image" src="https://github.com/user-attachments/assets/fc95576a-eed4-424d-b8a6-4e601501b060">

una vez subido y con nuestra shell en escucha, accedemos a la ruta siguiente **http://cacti.monitorsthree.htb/cacti/resource/shell.php**

<img width="185" alt="image" src="https://github.com/user-attachments/assets/53c61b50-b004-4e77-a020-6b38939194ec">

ya tenemos acceso a la máquina victima ahora debemos dirigirnos a buscar la clave de usuario de la base de datos, para ello nos dirigimos a la siguiente ruta **var/www/html/cactic/resource/include/config.php** donde encontramos el usuario y contraseña de SQL.

<img width="335" alt="image" src="https://github.com/user-attachments/assets/1e9cc200-c7e9-41ea-b4a1-58a600aa65fa">

ahora accedemos por **mysql** de la siguiente forma **mysql -h 10.10.11.30 -u cactiuser -p** y ahora debemos escribir el siguiente comando para mostrar las bases de datos **Show tables;** donde le debemos dar el comando **exit** para que nos muestre las tablas cargadas.

<img width="193" alt="image" src="https://github.com/user-attachments/assets/2a49162f-022c-482c-8413-e79c2f2c312a">

donde deberiamos de ver la siguiente tabla, **user_auth** y posteriormente deberiamos hacer el select de los campos **username** y **password**,
**SELECT username,password from user_auth**, ya que si se lo hacemos de todos sus campos, veremos mucha información...

<img width="462" alt="image" src="https://github.com/user-attachments/assets/eb2e43e0-e17f-4f51-90f3-e631ef6f043d">

Así que una vez realizado el **Select** correspondiente veremos la siguiente información

<img width="390" alt="image" src="https://github.com/user-attachments/assets/944d03a2-a69f-41ed-9ce0-6b41ae26f6ef">

Ahora que tenemos los **usuarios** y las **contraseñas** hay que descifrarlas, para ello usé **hashcat** descubriendo la contraseña del usuario 
**marcus** para ello, primero metemos el **hash** en un archivo que yo he llamado **marcus_pass** 

<img width="281" alt="image" src="https://github.com/user-attachments/assets/84eb0d3f-845b-4302-8e00-8093a4b86c23">

y posteriormente usamos **hascat -m 3200 marcus_pass /usr/share/wordlists/rockyou.txt**


<img width="264" alt="image" src="https://github.com/user-attachments/assets/db74bf06-fff9-4f41-9ac4-a5d878069fc8">


descubriendo la contraseña de este usuario.


<img width="320" alt="image" src="https://github.com/user-attachments/assets/b5bfefce-c10e-4563-8df1-e90390e8ba72">

antes de acceder por ssh con el usuario **marcus** ya que nos pide la **id_rsa**, lo haremos desde la terminal que ya tenemos acceso de la siguiente forma, **su marcus** con su **pass** 

<img width="249" alt="image" src="https://github.com/user-attachments/assets/8b0adae5-cd23-4150-a85e-f02cdf1e0c64">

una vez ya estamos con el usuario **marcus**, revisamos el directorio y encontramos la flag de **user.txt**


<img width="248" alt="image" src="https://github.com/user-attachments/assets/f6445dbc-30c9-4e27-9360-d0bb6c2dbf15">


y en una carpeta que pone **pepe** vemos la flag **root.txt**

<img width="278" alt="image" src="https://github.com/user-attachments/assets/c06dfd0e-c153-43e6-a132-426d60f9335f">






























