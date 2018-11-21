Welcome to the fbcmd4j wiki!
# fbcmd4j
Cliente de consola para Facebook para propositos escolares.

## Instalación
1. Clonar el repositorio con git
2. Importar a eclipse

¡Listo!

Para crear un JAR.
Haz clic derecho al proyecto en Eclipse
Exportar -> Runnable JAR file -> Siguiente -> Siguiente -> Finalizar

¡Listo!

## Diagrama de flujo

![](https://i.imgur.com/B13U7Gj.png)

## Clases

`Main`
Menu principal y cargado de configuración.


`Utils`
Implementación para obtener, modificar configuración y posts de facebook.

### Métodos

`loadConfigFile`: carga el archive fbcmd4j.properties

`configFacebook`: inicia una conexión de facebook4j.

`printPost`: imprime un post.

`postStatus`: publica un estado en Facebook.

`postLink`: publica links en Facebook


## Uso

Antes de correr la aplicación, modifica el archivo fbcmd4j.properties, en la carpeta config, agregando tu access token en "oauth.accessToken=", para que este configurado para tu cuenta.

### NewsFeed

Seleciona la opción "1".

### Wall

Seleciona la opción "2".

### Estado

Seleciona la opción "3".

### Link

Seleciona la opción "4".

### Salir

Seleciona la opción "5".

## Créditos
José Rada, el curso, y a todos los involucrados en Java o cualquier librería usada aqui.

## Licencia
Licencia MIT. Ver LICENSE
