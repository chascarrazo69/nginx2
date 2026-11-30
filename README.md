# Ejercicio Nginx 2

## Captura 1 y 2
Se comprueba que los dos archivos de configuración del Nginx, de los dos servidores, estén correctos.
![Imagen1](images/1.png)
![Imagen2](images/2.png)

## Captura 3 y 4
Se comprueba la conectividad de los contenedores
<br>
![Imagen3](images/3.png)
![Imagen4](images/4.png)

En la captura 4, se debería comprobar que al intentar acceder directamente al servidor web, debería dar un error, ya que como vemos en la captura 3, no tiene ningún puerto abierto como para poder acceder por HTTP, pero por alguna razón no funciona.

## Captura 5 y 6
Vemos como se cargan correctamente las paginas webs correspondientes
![Imagen5](images/5.png)
![Imagen6](images/6.png)

## Captura 7 y 8
Vemos los últimos logs de cada contenedor.
![Imagen7](images/7.png)
![Imagen8](images/8.png)

En la captura 7 se ve una dirección IP que es la del host (por el mismo problema de antes), los dos últimos registros son del host por ejemplo.
