Welcome to the Script-Instalando-Din-Is-Noise- wiki!

# Problemas con jack?

## 1 

<iframe src="https://archive.org/embed/WIkiDinProoblemaJack1" width="560" height="384" frameborder="0" webkitallowfullscreen="true" mozallowfullscreen="true" allowfullscreen></iframe>

### Una de los Problemas mas frecuentes para arrancar el servidor de jack es la ausencia de la linea ( @audio  - rtprio  99 )  en el archivo limits.conf ubicado en /etc/security 

Para editar el archivo vamos a necesitar permisos de super usuario entonces vamos a utilizar sudo  para pedir permiso y nano como editor de texto, con la siguiente linea 

sudo nano /etc/security/limits.conf

bajamos hasta el final del archivo  y agregamos la linea 

@audio  - rtprio  99



el archivo debe de quedar así 

En nano se guarda con ctrl o y se sale del edito con ctrl x


