<img width="791" alt="image" src="https://github.com/user-attachments/assets/9c4c39c1-2cc0-40c3-a3fd-813e87579891" />


Empezamos con un **nmap -p- --open -sS -sC -sV --min-rate 2000 -n -vvv -Pn 192.168.1.149**, y descubrimos los puertos **22**, **10000**


<img width="331" alt="image" src="https://github.com/user-attachments/assets/3987c579-a850-41ff-addc-6bcad4e5ca74" />


Comprobamos en la URL que hay en el puerto **10000**, vemos que hay un webmin ya que es el puerto por defecto.


<img width="693" alt="image" src="https://github.com/user-attachments/assets/c13f768b-27e4-4e5e-9336-fc6ca8332bd8" />


Ahora haremos accedemos a **msfconsole** y buscaremos exploit para webmin, **search webmin**, como observamos existen bastantes yo he elegido el 10
ya que no requiere de usuario ni contraseña para su explotación, solo y unicamente de **RHOSTS** que es la ip victima y del **LHOST** que es la ip de mi kali


<img width="472" alt="image" src="https://github.com/user-attachments/assets/f584d991-17ac-4592-8d2b-fe9684c120ab" />


Aqui les muestro en la captura lo que hay que configurar para ello usaremos **Set**, una vez configurado los parámetros lo lanzamos con **run** o **exploit**


<img width="476" alt="image" src="https://github.com/user-attachments/assets/754f8084-f386-4b2b-8df1-9d7ac6774c43" />


como observamos configuro el set RHOSTS con la ip del equipo victima

 
<img width="308" alt="image" src="https://github.com/user-attachments/assets/3854bcf0-b683-42f8-be33-25ebfabafcab" />


Ahora configuro con el Lhosts con el ip de mi kali


<img width="323" alt="image" src="https://github.com/user-attachments/assets/0c0ff621-05fd-40a4-bc99-b4b9f5f3e5e5" />


y como observamos ya tenemos acceso al equipo victima.


<img width="448" alt="image" src="https://github.com/user-attachments/assets/c829f89f-4137-4ac1-b6ce-a11f6131266a" />


Ahora pondremos el promp para que podamos ver en que directorio nos encontramos y con que usuario. **python3 -c 'import pty; pty.spawn("/bin/bash")'**


<img width="432" alt="image" src="https://github.com/user-attachments/assets/09283b2b-edd0-480b-96ce-e82aad87e2d6" />


Ahora en el directorio **/home/paella** encontramos la **flag de user** 



<img width="217" alt="image" src="https://github.com/user-attachments/assets/0177e145-259d-4d87-b980-8326d25b76c9" />



Ahora buscaremos como escalar privilegios para ser **root**, para ello usaremos el siguiente comando **getcap -r / 2>/dev/null**


<img width="427" alt="image" src="https://github.com/user-attachments/assets/835d2b91-9454-4925-992f-967effefcdca" />


Como observamos tenemos en el apartado de **capabilities** en la web de **GTFOBINS** la posibilidad de escalar privilegios a traves del binario **gbd**



<img width="705" alt="image" src="https://github.com/user-attachments/assets/d228bb92-6ca8-41f5-8065-d0a15fb4cd5c" />


para ello lo que haremos es situarnos en **cd /bin** una vez hecho lo que haremos es ejecutar la última linea, **./gdb -nx -ex 'python import os; os.setuid(0)' -ex '!sh' -ex quit**



<img width="434" alt="image" src="https://github.com/user-attachments/assets/40e2b48f-7748-4d8e-b49e-a1f2c9cbc55b" />



Ahora haremos un **whoami** y veremos que somos **root**



<img width="439" alt="image" src="https://github.com/user-attachments/assets/02d88619-76a9-4f28-b7d2-b6c42a589418" />



Ahora solo queda entrar en **cd /root** y conseguir la **flag root**


<img width="217" alt="image" src="https://github.com/user-attachments/assets/e5d76df2-de93-413c-bbed-ef7f55f40619" />















