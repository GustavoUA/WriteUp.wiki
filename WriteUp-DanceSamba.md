<img width="612" alt="image" src="https://github.com/user-attachments/assets/83b5b5ce-2587-45a1-bcc9-ad53059c548e" />


Empezamos con un **nmap -p- --open -sS -sC -sV --min-rate 2000 -n -vvv -Pn 172.17.0.2**, donde descubrimos los siguientes puertos.


<img width="574" alt="image" src="https://github.com/user-attachments/assets/84a0a6de-7c45-4cd7-a1b0-bdbe1046f7da" />


Como observamos tenemos un puerto **21** correspondiente al **FTP** donde tenemos acceso **Anonymous**, donde se aloja una nota.


<img width="437" alt="image" src="https://github.com/user-attachments/assets/2a029cb2-c169-4938-b1f3-c3813c4e0792" />


Accedemos con el siguiente comando **ftp 172.17.0.2** ponemos el usuario **Anonymous** y le damos a **enter**


<img width="267" alt="image" src="https://github.com/user-attachments/assets/560ce2a5-84c8-4f21-bbf2-56d62c652c6f" />


Hacemos un **get nota.txt** para desdcargarla.


<img width="573" alt="image" src="https://github.com/user-attachments/assets/208df59b-2629-4e70-a2d6-c0168681af3b" />


Una vez descargada, vemos lo que contiene **cat nota.txt**, descubriendo el siguiente mensaje **No se que hacer con Macarena pero está obsesionada con Donald**


<img width="572" alt="image" src="https://github.com/user-attachments/assets/9de9abd9-6ace-419a-a592-6e230f1e9342" />


Así que ya tenemos dos nombres de posibles usuarios, **macarena**, **donald** lo cual combinaremos para ver que encontramos, como tenemos el puerto **445** correspondiente a **SMB** vamos a listar su contenido para ver que encontramos, **smbclient -L //172.17.0.2 -N**


<img width="569" alt="image" src="https://github.com/user-attachments/assets/6482bbf8-b49f-4219-9155-a28afcebac29" />


Como observamos tenemos una carpeta que pone **macarena**, por lo que debemos de descubrir cual es la contraseña, para ello vamos a realizar **fuerza bruta al servidor smb** de la siguiente manera **crackmapexec smb 172.17.0.2 -u 'macarena' -p /usr/share/wordlists/rockyou.txt**, descubriendo la contraseña del usuario **macarena**


<img width="563" alt="image" src="https://github.com/user-attachments/assets/e2b3a0ac-cc7e-4ff9-badf-e0d1bc4bae14" />


Ahora usaremos esta contraseña para acceder al recurso compartido en **smb** , **smbclient -U macarena%donald //172.17.0.2/macarena**


<img width="378" alt="image" src="https://github.com/user-attachments/assets/3c13f9e0-018c-4336-b778-03df0c48cc30" />


Ahora vemos el contenido del directorio, y nos descargaremos un archivo que se llama **user.txt**


<img width="540" alt="image" src="https://github.com/user-attachments/assets/9928dae2-9985-47e3-94bb-46ff7ef01ca3" />


Como observamos el contenido de este archivo puede ser algo encriptado o una sencilla **flag** de usuario.


<img width="528" alt="image" src="https://github.com/user-attachments/assets/a4a83c4a-4d82-4794-8dde-8c2a6e48eaa0" />


Por ahora no nos sirve de mucho, así que listamos los permisos que tenemos sobre el FTP a ver que podemos hacer. **smbmap -H 172.17.0.2  -u macarena -p donald**, como observamos sobre el directorio **macarena** tenemos permisos de **escritura y lectura** con lo que nos puede dar una ligera idea de como acceder a la máquina, ya que al intentar acceder por SSH ya que tenemos la contraseña nos da error por falta de un **id_rsa**


<img width="587" alt="image" src="https://github.com/user-attachments/assets/84af5531-3eec-481a-a803-77bb2a2bc5bc" />


Para ello haremos lo siguiente, con la herramienta puttygen crearemos ese id_rsa y lo subiremos a través de ftp, y ya podemos acceder ya que el servidor nos validará la entrada, bueno, volviendo por el principio, haremos lo siguiente **puttygen -t rsa -b 2048 -O private-openssh -o id_rsa**, 


<img width="583" alt="image" src="https://github.com/user-attachments/assets/354d7034-c401-4aa9-bebe-1259b69f3df1" />


una vez creado el id_rsa (lo he generado sin clave), ahora generamos la clave publica llamada "authorized_keys"(tiene que llamarse así para que funcione), **puttygen id_rsa -o authorized_keys-O public-openssh**


<img width="557" alt="image" src="https://github.com/user-attachments/assets/9e6faf4d-1385-410c-8e7b-29b1dc034aa6" />


Ahora le daremos permisos, **chmod 600 id_rsa**


<img width="557" alt="image" src="https://github.com/user-attachments/assets/a49bdbf8-72aa-4367-ab3e-d8fb58126789" />


Y por último, subiremos al servidor la **authorized_keys** pero antes crearemos una carpeta que debe llamarse **.ssh** para que el servidor busque aqui la clave.**mkdir .ssh**, **cd .ssh** , **put authorized_keys**


<img width="557" alt="image" src="https://github.com/user-attachments/assets/f36cd4a3-1d23-4366-b35e-5a814e9d44da" />


Ahora probaremos el acceso por **ssh**


<img width="443" alt="image" src="https://github.com/user-attachments/assets/533ac1e5-d982-4e13-9774-606817a49f11" />


Como observamos ya tenemos acceso, pero para escalar privilegio nos haría falta la clave del servidor del usuario **macarena** que no tenemos, 
así que, revisando la máquina victima, encontré una carpeta en **home** que se llama **SECRET** 


<img width="560" alt="image" src="https://github.com/user-attachments/assets/4cc3b45b-d384-4c47-ad32-8f2dd65bfb06" />


Accedemos a ella y veremos un **hash** , **cd secret**, **cat hash**


<img width="583" alt="image" src="https://github.com/user-attachments/assets/79984d1c-4b93-4019-898e-dcd24498c39f" />


Y encontramos una cadena codificada, para desconodicarla usaremos **echo "MMZVM522LBFHUWSXJYYWG3KWO5MVQTT2MQZDS6K2IE6T2===" | base32 -d**


<img width="415" alt="image" src="https://github.com/user-attachments/assets/065599b3-0dcc-451f-9ab6-f0631530d99e" />


Esto generará otra cadena que descodificaremos de igual manera, **echo "c3VwZXJzZWN1cmVwYXNzd29yZA==" | base64 -d**


<img width="468" alt="image" src="https://github.com/user-attachments/assets/169cb5fe-bf18-40cb-ab61-f96dc8b2d0db" />


Ya tenemos la contraseña ahora podemos hacer un **sudo -l** y ver como escalar.


<img width="576" alt="image" src="https://github.com/user-attachments/assets/d38c1de6-7e8d-4735-a66c-1f0b9bc0209a" />


El binario indica que debemos podremos **leer** cualquier archivo dando igual el permiso que tenga, así que buscando archivos de root que contenga contraseña, he encontrado uno en el directorio **opt**


<img width="680" alt="image" src="https://github.com/user-attachments/assets/e3d7b7ac-0723-4014-be54-d06eb1353ee6" />


Como observamos sus permisos son de root y con el usuario macarena no podríamos abrirlo y ver su contenido.


<img width="670" alt="image" src="https://github.com/user-attachments/assets/2185c024-cf88-4b6a-8971-1214f303674f" />


Así que, usaremos el binario para esto, **sudo -u root /usr/bin/file -f /opt/password.txt**


<img width="674" alt="image" src="https://github.com/user-attachments/assets/237ff293-752a-4232-be60-fe4ba4df38cb" />


Ahora nos logeamos como usuario **root**, **su root**....


<img width="682" alt="image" src="https://github.com/user-attachments/assets/fe4b43fd-7a6a-4e9d-b3ed-1cb680b64c1f" />


 














