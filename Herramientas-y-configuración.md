### Librerías

Antes de ejecutar cualquier desarrollo, se deben instalar algunas dependencias con las cuales trabaja el proyecto.

**1. OpenCv**

La instalación de Opencv para el manejo de imágenes se hizo siguiendo el siguiente [tutorial](https://www.youtube.com/watch?v=2Pboq2LFoaI).


**2. CUDA**

La instalación de CUDA se realizó siguiendo este [tutorial](https://developer.nvidia.com/cuda-downloads?target_os=Linux&target_arch=x86_64&target_distro=Ubuntu&target_version=1604&target_type=deblocal)


**3. Nvcc**

Compilador de Nvidia. Después de instalar CUDA, se requiere el siguiente comando para compilar fácilmente los archivos CUDA.

`sudo apt install nvidia-cuda-toolkit`


### Algoritmo

El algoritmo para realizar el efecto borroso de una imagen se hace de la siguiente manera:

1. Un Kernel es un conjunto de pixeles que forman un cuadrado perfecto. Dado un Kernel de un tamaño determinado, como en el ejemplo.

![Kernel tamaño 3](https://github.com/joagranadosme/Paralela/blob/master/Images/pic1.png)

2. Se realiza un promedio entre el valor de cada canal (rojo, azul y verde) y se asigna este valor el pixel ubicado en el centro del Kernel.

3. Se repite el proceso para cada pixel en la imagen.

## Paralelismo

Para paralelizar el algoritmo de efecto borroso en una imagen, se divide la imagen horizontalmente entre el número de hilos que se vayan a lanzar, como se muestra en la imagen.

![Sección crítica](https://github.com/joagranadosme/Paralela/blob/master/Images/seccion.PNG)

Cada hilo se encarga de la división que le corresponde.