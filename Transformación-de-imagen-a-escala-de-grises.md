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