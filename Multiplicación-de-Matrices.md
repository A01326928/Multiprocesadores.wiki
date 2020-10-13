Un inconveniente de trabajar con cualquier tipo de ciclo es la falta de eficiencia de tiempo y memoria que representan al ejecutarse. Esto se debe a que todos los ciclos necesitan una (o más) variables para inicializar el ciclo correctamente; esta variable debe evaluarse con cada ejecución del ciclo y modificarse para que eventualmente el ciclo pueda terminar y, finalmente, se deben considerar también todas las instrucciones que se realizarán con cada iteración.

Por esto mismo, se han inventado técnicas para recorrer ciclos para intentar eficientar el uso de los mismos en los programas. Para demostrar estas técnicas, se medirá el tiempo que le toma a cada técnica realizar la tarea de multiplicar una matriz NxN e imprimir el resultado en pantalla. Para mayor claridad, se compararán los resultados contra la forma natural de recorrer ciclos.

Para medir el tiempo, se hace uso de la librería ``` <omp.h>``` y de la función ```omp_get_wtime()``` incluída en la librería.

# Forma natural
La forma normal de hacer la operación es simplemente recorrer cada posición vertical y horizontal de las matrices y hacer la operación correspondiente. 

```c
  for(int i = 0; i < n; i++){
    for(int j = 0; j < n; j++){
      c[i][j] = 0.0;
      for(int k = 0; k < n; k++){
        c[i][j] = c[i][j]+(a[i][k]*a[k][j]);
      }
      printf("%.2f ",c[i][j]);
    }
    printf("\n");
  }
```
En una matriz de 500 x 500, esta forma de procesar matrices tuvo un tiempo de ejecución promedio de **0.535156 segundos**.

# Unrolled
En el caso del algoritmo de Unrolled, se debe hacer el unroll sobre un índice de la matriz para recorrer de 2 en 2 y declarar un ciclo que llenará los huecos por cada iteración

```c
for(int j = 0; j < n; j+=2){
  for(int i = 0; i < n; i++){
    c2[i][j] = 0.0;
    for(int k = 0; k < n; k++){
      c2[i][j] = c2[i][j]+(a[i][k]*a[k][j]);
    }
  }
  for(int i = 0; i < n; i++){
    c2[i][j+1] = 0.0;
    for(int k = 0; k < n; k++){
      c2[i][j+1] = c2[i][j+1]+(a[i][k]*a[k][j+1]);
    }
  }
}
```
Para una matriz del mismo tamaño, la multiplicación tuvo un ejemplo de ejecución de **0.480469 segundos**, haciéndo a este algoritmo más eficiente que la forma natural por una décima de segundo.
# Unrolled and Jammed
Finalmente, para el algoritmo Unrolled and Jammed, no es necesario hacer un segundo ciclo para llenar huecos en los índices porque estos son considerados directamente en el primer ciclo.

```c
for(int j = 0; j < n; j+=2){
  for(int i = 0; i < n; i++){
    c3[i][j] = 0.0;
    c3[i][j+1] = 0.0;
    for(int k = 0; k < n; k++){
      c3[i][j] = c3[i][j]+(a[i][k]*a[k][j]);
      c3[i][j+1] = c3[i][j+1]+(a[i][k]*a[k][j+1]);
    }
  }
}
```
Para una matriz del mismo tamaño, la multiplicación tuvo un ejemplo de ejecución de **0.457031 segundos**, haciéndo a este algoritmo más ligeramente más eficiente que el anterior.

# Conclusión
A pesar de que es posible mejorar la eficiencia de la lectura y operación de datos de arreglos y matrices implementando estos algoritmos, este tipo de operaciones siguen siendo muy demandantes para los recursos de la computadora. Estos algoritmos se probaron utilizando un procesador Intel i7-7700k con 16RAM y una matriz de 500x500 estuvo al borde de resultar en ```Segmentation fault (core dumped)```. Se recomienda utilizar herramientas para seccionar arreglos y matrices y operar sobre ellos de manera independiente para evitar este tipo de complicaciones.  