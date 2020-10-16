La aplicación más sencilla de filtros sobre imágenes es la conversión de color (RGB) a una escala de grises. Sin embargo, la calidad del resultado depende mucho de la cantidad de memoria que se tenga disponible para trabajar con cada pixel de la imagen. 

Para demostrar esta dependencia y su impacto en el resultado, se realizará el mismo procedimiento para transformar una imagen 2 veces y se utilizará la directiva ```malloc``` para reservar memoria en solo una de estas.

La imagen utilizada en ambas pruebas está en formato .BMP y cuenta con un tamaño de 858 × 1080 pixeles.

![sample_capture](https://user-images.githubusercontent.com/72100416/96293408-50d92180-0fb0-11eb-8795-395de86cb4e2.png)

# Sin malloc
Se deben declarar e inicializar los apuntadores a archivo de entrada y salida del programa y se debe copiar la cabecera de la imagen original a la imagen de salida. 

```c
FILE *image, *outputImage;
image = fopen("sample.bmp","rb");
outputImage = fopen("img2_dd.bmp","wb");

for(int i = 0; i < 54; i++) fputc(fgetc(image), outputImage);
```
A continuación, cada pixel de la imagen se debe descomponer en sus componentes RGB y cada uno de estos se multiplica por un coeficiente para convertirlos a una escala de gris apropiada. Los componentes resultantes se envían a sus posiciones correspondientes de la imagen de salida.

```c
unsigned char r, g, b;

while(!feof(image)){
  r = fgetc(image);
  g = fgetc(image);
  b = fgetc(image);

  unsigned char pixel = 0.21*r + 0.72*g + 0.07*b;
  fputc(pixel, outputImage);
  fputc(pixel, outputImage);
  fputc(pixel, outputImage);
}
```
Finalmente, se cierran los archivos de entrada y salida. 

```c
fclose(image);
fclose(outputImage);
```
El archivo de salida puede encontrarse en el explorador de archivos bajo el nombre que se le dió al inicializar el apuntador. 

![sinmalloc](https://user-images.githubusercontent.com/72100416/96295568-96e3b480-0fb3-11eb-9fa1-bd27334c7d95.png)

# Con malloc

Para mejorar la calidad de la imagen se puede reservar memoria del sistema y trabajar con cada pixel en estas localidades. Para mejorar aún más la calidad, se optó por paralelizar el proceso.

Los pasos iniciales son los mismos. A excepción de las llamadas a ```malloc``` para los archivos de entrada y salida:

```c
unsigned char *input, *output;
input = (unsigned char*)malloc(NUM_PIXELS*3*sizeof(unsigned char));
output = (unsigned char*)malloc(NUM_PIXELS*3*sizeof(unsigned char));
``` 
Cada pixel de la imagen se asigna a una localidad de memoria a partir del apuntador correspondiente.

```c
int j = 0;

while(!feof(image)){
*(input + j) = fgetc(image);
j++;
}
```
Y se realiza la misma operación anterior pero ahora referenciando directamente las localidades de memoria en las que se encuentra cada pixel. Estas operaciones están utilizando las directivas de la librería OpenMP para eficientar el proceso. 

```c
#pragma omp parallel
{
  #pragma omp for ordered
  for(int i = 0; i < NUM_PIXELS*3; i += 3){
    r = *(input + i);
    g = *(input + i + 1);
    b = *(input + i + 2);

    unsigned char pixel = 0.21*r + 0.72*g + 0.07*b;
    #pragma omp ordered
    {
      *(output + i) = pixel;
      *(output + i + 1) = pixel;
      *(output + i + 2) = pixel;
    }
  }
}
```
Finalmente, se copian los pixeles resultantes a la imagen de salida, se liberan las localidades de memoria reservadas y se cierran los archivos. 

```c
for(int i = 0; i < NUM_PIXELS*3; i++){
  fputc(*(output + i), outputImage);
}

free(input);
free(output);
fclose(image);
fclose(outputImage);
```

De igual manera, la imagen resultante puede encontrarse en el explorador de archivos. 

**Nota: la calidad de la imagen no se aprecia bien en GitHub debido a que no permite archivos .BMP en las wikis.**
![conmalloc](https://user-images.githubusercontent.com/72100416/96298029-66057e80-0fb7-11eb-8908-dd5bf00c17da.png)