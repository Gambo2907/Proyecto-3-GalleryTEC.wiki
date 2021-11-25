## Listas

Las listas se utilizan en este proyecto para el manejo del guardado de imágenes en el RAID, guardando los arreglos de los bytesimages y el bloque de paridad.

Imagen del código

## Arreglos

Los arreglos son utilizados para guardad los bytes de cada imagen, luego de esto se realiza una división de los bytes en tres bloques y uno restante donde se calcula el bloque de paridad de la imagen correspondiente, para así guardarlos en el arreglo de discos utilizado en el proyecto.

Imagen del código