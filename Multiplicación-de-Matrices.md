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
En una matriz de 100 x 100, esta forma de procesar matrices tuvo un tiempo de ejecución promedio de **0.037109 segundos**.

# Unrolled

# Unrolled and Jammed