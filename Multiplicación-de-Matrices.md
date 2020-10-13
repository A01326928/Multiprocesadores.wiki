Un inconveniente de trabajar con cualquier tipo de ciclo es la falta de eficiencia de tiempo y memoria que representan al ejecutarse. Esto se debe a que todos los ciclos necesitan una (o más) variables para inicializar el ciclo correctamente; esta variable debe evaluarse con cada ejecución del ciclo y modificarse para que eventualmente el ciclo pueda terminar y, finalmente, se deben considerar también todas las instrucciones que se realizarán con cada iteración.

Por esto mismo, se han inventado técnicas para recorrer ciclos para intentar eficientar el uso de los mismos en los programas. Para demostrar estas técnicas, se medirá el tiempo que le toma a cada técnica realizar la tarea de multiplicar una matriz NxN e imprimir el resultado en pantalla. Para may 
or claridad, se compararán los resultados contra la forma natural de recorrer ciclos.

Independientemente de la forma de realizar la multiplicación, se debe generar una matriz:
```c
  int n = 5;
  double x = 0.0;
  float c[n][n], a[n][n];

  for(int ai = 0; ai < n; ai++){
    for(int aj = 0; aj < n; aj++){
      a[ai][aj] = x;
    }
    x = x+1.0;
  }
```
En este caso, se creo una matriz de 5 x 5, con cada fila corresponiendo a un entero del 0 al 4.
```c
0.00 0.00 0.00 0.00 0.00 
1.00 1.00 1.00 1.00 1.00 
2.00 2.00 2.00 2.00 2.00 
3.00 3.00 3.00 3.00 3.00 
4.00 4.00 4.00 4.00 4.00 
``` 
# Forma natural

# Unrolled

# Unrolled and Jammed