## Configuracion del entorno de desarrollo
1. **Instala node js**

En Hyadi SRT utilizamos tecnologias web para lograr construir una interfaz moderna, eficiente y a la vez agradable a simple vista, por lo que node js es parte vital de nuestro stack de desarrollo, actualmente utilizamos la version 17.3.1.

2. **Instala las dependencias**

Una vez tengas instalado node js, será de vital importancia que instales las dependencias, para lograrlo solo ejecuta
``` 
npm install
```
en tu linea de comandos y listo, con solo estos dos pasos tendrás listo tu entorno de desarrollo.

## Linea de comandos
Para que tu trabajo sea más rapido y eficiente es recomendable hacer uso de la linea de comandos, ya sea para crear archivos, moverte entre carpetas, así como para el uso del gestor de versiones, que en este caso es git, a continuación te dejo unas guias dependiendo tu sistema operativo.

[Guía para windows](https://programminghistorian.org/es/lecciones/introduccion-a-powershell#crear-archivos-con-new-item-ni)

[Guía para linux](https://www.freecodecamp.org/espanol/news/comandos-de-linux/)

## Estructura de carpetas
El proyecto diseñado con el fin de poder reutilizar componentes, por lo que se designo la siguiente estructura de carpetas
- node_modules
- public
    - styles
    - media
        - images
        - icons
        
- src
    - components
    - context
    - hooks
