# Instalación de OpenMP en Windows
OpenMP no es software que se descarga e instala de la misma forma que otras herramientas; la manera más sencilla de utilizarla en Windows es por medio del manager de instalación de **MinGW**. 

MinGW (Minimalist GNU for Windows) es un ambiente de desarrollo para Windows que contiene compiladores C, C++, ADA y Fortran, entre otras herramientas (incluyendo OpenMp). Se puede obtener a través del siguiente enlace: https://osdn.net/projects/mingw/downloads/68260/mingw-get-setup.exe/

En la página de selección de paquetes de instalación de MinGW, es necesario buscar los paquetes marcados como **pthreads** y seleccionarlos para su instalación. En caso de no hacerlo en la instalación inicial de MinGW, es posible abrir el manager posteriormente y marcarlos para su instalación.

![Capture](https://user-images.githubusercontent.com/72100416/94855336-f65a9580-03f3-11eb-8154-a16c7843938f.PNG)

Una vez instalados los paquetes, OpenMP puede ser utilizado libremente en todos los lenguajes que provee MinGW. 

# Uso de OpenMP

La API de OpenMP contiene directivas útiles para la paralelización de procesos, permitiendo la concurrencia de instrucciones y mejorando la eficacia de los programas. Dependiendo del constructor utilizado, el programa se comportará de la manera especificada.

## Sintáxis

En el caso de C, toda implementación de la API se comienza con la siguiente sentencia:
```C
# pragma omp
```
Después de la llamada al módulo de OpenMP, se incluye la **directiva** específica para definir el comportamiento del código.

### Directivas 
```C
# pragma omp parallel
```
Indica que el código dentro de la directiva puede ser ejecutada por varios hilos.
```C
# pragma omp for
```
Define un equipo de hilos para manejar una o más fracciones de iteraciones de un ciclo delimitado por la directiva.
```C
# pragma omp section
```
Destaca las secciones que se deben ejecutar por un único hilo dentro la de ejecución paralela del código.

Después de cada directiva, pueden seguir una o más **cláusulas** para especificar aún más la visibilidad, planificación o dependencias de los datos.
