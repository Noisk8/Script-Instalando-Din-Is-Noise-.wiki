Welcome to the Script-Instalando-Din-Is-Noise- wiki!

# Problemas con jack?

## 1 

![problema jack 1 ](https://ia601503.us.archive.org/12/items/WIkiDinProoblemaJack1/WIki%20Din%20Prooblema%20Jack.png)

### Una de los Problemas mas frecuentes para arrancar el servidor de jack es la ausencia de la linea ( @audio  - rtprio  99 )  en el archivo limits.conf ubicado en /etc/security 

Para editar el archivo vamos a necesitar permisos de super usuario entonces vamos a utilizar sudo  para pedir permiso y nano como editor de texto, con la siguiente linea 

sudo nano /etc/security/limits.conf

bajamos hasta el final del archivo  y agregamos la linea 

@audio  - rtprio  99

el archivo debe de quedar así 


![solucion problema Jack 1](https://ia801500.us.archive.org/3/items/SolucionProblemaJack1/solucion%20Problema%20jack%201.png)

En nano se guarda con ctrl o y se sale del edito con ctrl x


