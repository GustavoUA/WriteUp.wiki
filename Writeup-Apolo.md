
<img width="502" alt="apolo" src="https://github.com/user-attachments/assets/28678f71-f59a-4487-a5ca-393fd8ae79a5" />


Empezamos con un **nmap -p- --open -sS -sC -sV --min-rate 2000 -n -vvv -Pn 172.17.0.2**


<img width="424" alt="image" src="https://github.com/user-attachments/assets/72bf410b-2b2c-448d-8c5e-03d1b86a96e4" />


Seguimos con un **gobuster dir -u http://172.17.0.2  -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -x php,html,txt,zip,jpg,png**


<img width="492" alt="image" src="https://github.com/user-attachments/assets/48da110e-cdb4-4c05-a489-b9ec14027ff5" />


como vemos un **mycart.php** haremos un **sql injection** pero con una diferencia esta vez usaremos la **cookie de sesion** de esta manera, **sqlmap -u 'http://172.17.0.2/mycart.php?search=' --cookie='PHPSESSID=c9s483e07h1c1ikjatd1p6arrp' --level=5 --risk=3 --dump --batch**


<img width="606" alt="image" src="https://github.com/user-attachments/assets/d6ce6976-3113-42b0-9c94-873f720b33db" />


Donde obtendremos los usuarios que hayamos creado y los usuarios que esten registrados en la máquina, asi que, en este caso lo interesantes son **admin** y **luisillo**, sus contraseñas estan codificada.


<img width="420" alt="image" src="https://github.com/user-attachments/assets/931deeba-bce1-4c63-bed6-aaa82fd6abf5" />


Para descodificarlas usaremos un **john** asi que antes metemos las dos contraseñas en un archivo txt que llamaremos **hash**,de la siguiente manera **john hash --wordlist=/usr/share/wordlists/rockyou.txt**


<img width="378" alt="image" src="https://github.com/user-attachments/assets/9d457dca-5306-4b5e-a590-7bf8d4d37e9c" />
<img width="438" alt="image" src="https://github.com/user-attachments/assets/68e80242-cd27-43d2-9e2e-5694d98c3146" />


usaremos la contraseña de **admin** para acceder al **login.php** y observamos que podemos subir un archivo.


<img width="687" alt="image" src="https://github.com/user-attachments/assets/7a3dbedf-d617-46e1-803a-c0596b992534" />
<img width="731" alt="image" src="https://github.com/user-attachments/assets/2f9ae413-154d-42a5-9219-fe3e72a0bc9a" />
<img width="405" alt="image" src="https://github.com/user-attachments/assets/dc541af8-2e3a-49e2-ada4-3600918f5ce6" />
<img width="895" alt="image" src="https://github.com/user-attachments/assets/8760a564-6a5f-4d79-918b-4794f4006d43" />


Ahora que podemos subir un archivo tenemos que buscar que extension acepta, probe directamente **php** pero no lo acepta pero si **zip** asi que, cambie la extension de mi exploit por **shell.phtml**


<img width="433" alt="image" src="https://github.com/user-attachments/assets/62de70e7-5beb-48f1-b56a-08ea7e7730da" />


Puse mi máquina en escucha...


<img width="330" alt="image" src="https://github.com/user-attachments/assets/cf3c181b-29e8-45ac-a226-3c865f49f026" />


Y me redirigi a la url **172.17.0.2/uploads/**, pinche sobre el **shell.php**, y ganamos acceso a la máquina


<img width="413" alt="image" src="https://github.com/user-attachments/assets/256901da-aacd-4729-9911-41cd7a431ec9" />


Hacemos tratamiento de la **TTY**


<img width="473" alt="image" src="https://github.com/user-attachments/assets/6912910d-b117-47b8-9197-91f5bfdb1678" />


Se revisa toda la máquina victima y no veo forma de escalar privilegios así que pongo mi kali en a compartir el **Linux-Su-Force.sh y el diccionario rockyou.txt**, le doy permisos a este script **chmod +x Linux-Su-Force** y lo ejecuto **./Linux-Su-Force.sh luisillo_o rockyou.txt**, encontrando como **password**.


<img width="296" alt="image" src="https://github.com/user-attachments/assets/b883b365-9d8c-4888-ba63-7a4f0d0623a9" />


Nos logeamos como **luisillo_o**


<img width="343" alt="image" src="https://github.com/user-attachments/assets/79278ef5-a523-421b-a355-0137748334ad" />


Ahora hacemos un **id** y observamos que el usuario pertenece al grupo **shadow** y como pensaba podemos leer el archivo **etc/shadow**


<img width="564" alt="image" src="https://github.com/user-attachments/assets/09583418-4a60-45b8-ba55-613afd6e1907" />


Donde encontramos la pass de root encriptada


<img width="519" alt="image" src="https://github.com/user-attachments/assets/4e2e721d-626f-4fda-b17e-99df48af1f31" />


Lo copio y lo agrego a un archivo que he llamado **root_pass** y ahora usaré **john** para desencriptarlo, **john root_pass --wordlist=/usr/share/wordlists/rockyou.txt --format=crypt**


<img width="521" alt="image" src="https://github.com/user-attachments/assets/6e2582b4-c7a7-4e87-a192-8380ac8ee36f" />
<img width="673" alt="image" src="https://github.com/user-attachments/assets/15067cea-e701-42e2-859a-d9dedffc55f5" />

Ahora nos logeamos como **root**


<img width="670" alt="image" src="https://github.com/user-attachments/assets/e1293a60-7703-456f-8b90-2df522b68caf" />














