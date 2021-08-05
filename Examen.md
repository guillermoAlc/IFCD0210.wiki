# EXAMEN 

![ejercicio1](https://user-images.githubusercontent.com/82201666/128344500-eccbb965-0e6e-47a2-9999-019e9e4a53b0.PNG)

# Ejercicio 1

* Clona tu repositorio IFCD0210 en una carpeta de tu máquina virtual
 > git clone https://github.com/guillermoAlc/IFCD0210.git
* Crea una carpeta MF0493_3 - Intranet a nivel raíz
 > mkdir MF0493_3-Intranet
* Crear carpeta examen
 > mkdir Examen
* Dentro de examen crea un archivo examen_tuNombre.md
 > touch examen_guillermo.md
* Crea un commit con e mensaje "inicio Examen - Tu nombre"
 > git commit -am "inicio Examen - Guillermo"
* Sincroniza tu repositorio con un push de los cambios realizados
 > git push origin master
* En github, crea en el wiki del repositorio IFCD0210 una página titulada Examen
* Dentro de la página del Wiki Examen - Crea un apartado de primer nivel con una captura de pantalla de tu repositorio mostrando la estructura del repositorio


------------

# Ejercicio 2 
* Abrir Virtual-Box y crear una nueva máquina virtual
![nueva](https://user-images.githubusercontent.com/82201666/128346941-857d7d0d-4bf4-4fbb-99a9-1c367c7d34d9.GIF)

* Damos un nombre a la máquina virtual y especificamos el sistema operativo y la arquitectura.

![nombre](https://user-images.githubusercontent.com/82201666/128347025-23c11e9c-386d-49d6-8366-78c8cfcd5120.png)

* Especificamos la memoria teniendo en cuenta que esta memoria se toma de la máquina anfitriona. Se recomienda no sobrepasar el 50% de la memoria total de la máquina anfitriona.

![memoria](https://user-images.githubusercontent.com/82201666/128347275-dfcd16ee-8014-447f-9b44-9a80bd2cff2e.PNG)


*  Especificamos el tamaño y tipo del disco. Podemos dejar las opciones que vienen por defecto.

![hd4](https://user-images.githubusercontent.com/82201666/128347167-5629a2e5-d371-476f-a523-6f366a2e9085.PNG)

***


# Ejercicio 3

* Buscamos la imagen en Docker Hub
> https://hub.docker.com/_/getting-started

* Corremos la imagen en la consola:
> docker run -d -p 3000:80 docker/getting-started

* Para ejecutar getting-started abrimos el navegador e introducimos:
> localhost://3000/
:
* Podemos consultar los logs y las estadísticas desde el portainer:

![logs](https://user-images.githubusercontent.com/82201666/128349635-6cdc6863-6f7a-40cb-8820-5afbeb142e56.PNG)

![stats](https://user-images.githubusercontent.com/82201666/128349732-c30bea03-49c8-4083-9713-45cf3ac21174.PNG)



***

# Ejercicio 4

* Creamos el archivo docker-compose.yml con los servicios

![docker compose](https://user-images.githubusercontent.com/82201666/128348863-b437935c-1958-48ff-b755-545940ea4dfa.png)
```
version: '3'

services:
  mysql:
    image: mysql:5.7.28
    ports:
      - 3306:3306
    environment:
      - MYSQL_ROOT_PASSWORD=guillermo
      - MYSQL_DATABASE=focyl
      - MYSQL_USER=user
      - MYSQL_PASSWORD=password
    volumes:
      - mysql_data:/var/lib/mysql

  phpmyadmin:
    image: phpmyadmin/phpmyadmin
    ports:
      - 8080:80
    environment:
      - PMA_HOST=mysql
    depends_on:
      - mysql

volumes:
```

* Desde el directorio donde tenemos guardado el yml, ejecutamos:
```console
docker-compose up  
```

***

# FIN EXAMEN

![finalExamen](https://user-images.githubusercontent.com/82201666/128351118-3200cfae-f605-4fca-bd6a-3971504e2209.PNG)
