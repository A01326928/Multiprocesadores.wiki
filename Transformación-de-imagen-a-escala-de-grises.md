La aplicación más sencilla de filtros sobre imágenes es la conversión de color (RGB) a una escala de grises. Sin embargo, la calidad del resultado depende mucho de la cantidad de memoria que se tenga disponible para trabajar con cada pixel de la imagen. 

Para demostrar esta dependencia y su impacto en el resultado, se realizará el mismo procedimiento para transformar una imagen 2 veces y se utilizará la directiva ```malloc``` para reservar memoria en solo una de estas.

La imagen utilizada en ambas pruebas está en formato .BMP y cuenta con un tamaño de 858 × 1080 pixeles.

![sample_capture](https://user-images.githubusercontent.com/72100416/96293408-50d92180-0fb0-11eb-8795-395de86cb4e2.png)

# Sin malloc

# Con malloc