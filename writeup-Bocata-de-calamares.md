<img width="788" alt="image" src="https://github.com/user-attachments/assets/ac1a1f4c-72fc-4c56-bdca-c0830de689d4" />

Empezamos con un **nmap -p- --open -sS -sC -sV --min-rate 2000 -n -vvv -Pn 192.168.1.178**, donde descubrimos los puertos **22** y **80**


<img width="570" alt="image" src="https://github.com/user-attachments/assets/458da4eb-95f2-41a3-9042-c1fccadabf77" />


Entramos en la url para ver que front tenemos.


<img width="1053" alt="image" src="https://github.com/user-attachments/assets/7ef91334-d158-4df1-bd62-19e9426d5e5d" />


Como no tenemos forma de logearnos y el código fuente esta limpio, haremos un **gobuster dir -u http://192.168.1.178  -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -x php,html,txt,zip,jpg,png** , donde descubrimos los siguientes directorios.


<img width="506" alt="image" src="https://github.com/user-attachments/assets/529ddcf0-546b-4450-9f0a-24dcdc81cc13" />


Como observamos un **login.php** haremos un ataque de **sql injection** , **sqlmap -u 'http://192.168.1.178/login.php' --dump --batch -forms**, donde obtendremos usuarios y contraseñas en texto claro.


<img width="563" alt="image" src="https://github.com/user-attachments/assets/eafb5800-5065-4b6f-a73a-d86e4b1b7494" />


Ahora accedemos con el usuario **admin** en el **login.php** donde vemos un front con un enlace.


<img width="668" alt="image" src="https://github.com/user-attachments/assets/221fcac0-aec8-4077-bf91-7604d1a787ca" />


Al acceder al enlace vemos unos **check** donde nos indica que ha codificado una página con el nombre **lee_archivos** en base64, así que nosotros lo codificaremos y haremos añadiendo al wordlists la codificacion.


<img width="561" alt="image" src="https://github.com/user-attachments/assets/10f664fe-45e4-4399-b75d-7659f35380ac" />
<img width="573" alt="image" src="https://github.com/user-attachments/assets/39df44c6-ec20-43e4-a9a7-332143ff7844" />


Ahora realizamos el  **gobuster dir -u http://192.168.1.178  -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -x php,html,txt,zip,jpg,png** nuevamente para que nos indique si contiene extensión o si es directorio.


<img width="410" alt="image" src="https://github.com/user-attachments/assets/05a9f469-5103-4e18-864e-541b28cccd35" />


Como observamos contiene la extension **.php** lo ponemos en nuestra URL y vemos lo siguiente.


<img width="493" alt="image" src="https://github.com/user-attachments/assets/1d6f00da-d605-421b-bbc3-e223a0c2e1ba" />


Ponemos el siguiente comando para que nos muestre los usuarios **/etc/passwd**


<img width="356" alt="image" src="https://github.com/user-attachments/assets/96173962-d8ad-47e7-8a96-b5bee11fddef" />


Ahora realizamos un ataque de fuerza bruta sobre el puerto **22** , **hydra -l superadministrator -P /usr/share/wordlists/rockyou.txt ssh://192.168.1.178**


<img width="473" alt="image" src="https://github.com/user-attachments/assets/05cef17f-171a-4ae3-8f40-884e2111214b" />


Ahora accedemos por **ssh** con el usuario y contraseña. **ssh superadministrator@192.168.1.178**


<img width="379" alt="image" src="https://github.com/user-attachments/assets/7e466d38-0ddc-48d3-b5d3-98f3c2560e7e" />


Donde al realizar un **ls** encontramos dos archivos txt


<img width="360" alt="image" src="https://github.com/user-attachments/assets/f3869bbb-c595-4193-9a7b-9e224706f6fa" />


Cuando realizamos un **cat flag.txt** encontramos el siguiente mensaje codificado en base 64.


<img width="401" alt="image" src="https://github.com/user-attachments/assets/2e8fd5fb-4a13-43d8-b34d-4df08ae403cf" />


Al descodificarlo encontramos lo siguiente.


<img width="414" alt="image" src="https://github.com/user-attachments/assets/b661c1aa-eee6-4357-8759-fc37847596bf" />


Al abrir el siguiente archivo encontramos el siguiente mensaje


<img width="567" alt="image" src="https://github.com/user-attachments/assets/e3526441-c7aa-4827-9d71-eb8d62636711" />


Asi que, realizamos un **sudo -l**


<img width="445" alt="image" src="https://github.com/user-attachments/assets/b72188ae-4996-4210-904f-b3c6d3c7055a" />


Como bien indica el mensaje anterior, nos vamos a **GTFOBINS**, donde vemos que para escalar privilegios con el binario **find** debemos realizar lo siguiente.


<img width="330" alt="image" src="https://github.com/user-attachments/assets/d339693d-8a9a-4e76-8204-99f23141ad6d" />


Modificamos el binario para poder ejecutarlo **sudo /usr/bin/find . -exec /bin/sh \; -quit** y vemos que ya somos **root**


<img width="573" alt="image" src="https://github.com/user-attachments/assets/d57a9988-f3a4-4aa7-a761-297ef6c2bc44" />


Las banderas de root la encontramos en **/root/root.txt** y la bandera usuario en **/home/superadministrator/flag.txt**


<img width="392" alt="image" src="https://github.com/user-attachments/assets/1682b3d9-4604-4616-af10-cdeba52c7e9f" />
<img width="443" alt="image" src="https://github.com/user-attachments/assets/ec7ec3e3-6ae1-43de-a2cc-da31e7b498c7" />


