### Librerías

Antes de ejecutar cualquier desarrollo, se deben instalar algunas dependencias con las cuales trabaja el proyecto.

**1. OpenCv**

La instalación de Opencv para el manejo de imágenes se hizo siguiendo el siguiente [tutorial](https://www.youtube.com/watch?v=2Pboq2LFoaI).


**2. CUDA**

La instalación de CUDA se realizó siguiendo este [tutorial](https://developer.nvidia.com/cuda-downloads?target_os=Linux&target_arch=x86_64&target_distro=Ubuntu&target_version=1604&target_type=deblocal)


**3. Nvcc**

Compilador de Nvidia. Después de instalar CUDA, se requiere el siguiente comando para compilar fácilmente los archivos CUDA.

`sudo apt install nvidia-cuda-toolkit`


### Paralelismo

El algoritmo para realizar el efecto borroso de una imagen se hace de la siguiente manera:

Para paralelizar el algoritmo de efecto borroso en una imagen, se divide la imagen horizontalmente entre el número de hilos que se vayan a lanzar, como se muestra en la imagen.

![Sección crítica](https://github.com/joagranadosme/Paralela/blob/master/Images/seccion.PNG)

Cada hilo se encarga de la división que le corresponde.

1. Un Kernel es un conjunto de pixeles que forman un cuadrado perfecto. Dado un Kernel de un tamaño determinado, como en el ejemplo.

![Kernel tamaño 3](https://github.com/joagranadosme/Paralela/blob/master/Images/pic1.png)

2. Se realiza un promedio entre el valor de cada canal (rojo, azul y verde) y se asigna este valor el pixel ubicado en el centro del Kernel. A esta función se le llama `cal_intensity`. Se debe controlar que para cada hilo se mantenga en su sección crítica. Es decir, no debe escribir en los pixeles fuera de su sección crítica y no se deve salir de las dimensiones de la imagen.

```c++
int cal_intensity(int x, int y, int k, int c){
	int ic, ir, fc, fr, intensity = 0;
	x-(k/2)+1<0 ? ic = 0 : ic = x-(k/2);
	y-(k/2)+1<0 ? ir = 0 : ir = y-(k/2);
	x+(k/2)+1>height ? fc = height : fc = x+(k/2)+1;
	y+(k/2)+1>width ? fr = width : fr = y+(k/2)+1;

	for(int i=ic; i<fc; i++)
			for(int j=ir; j<fr; j++)
			intensity += image.at<Vec3b>(i,j)[c];

	return intensity/(k*k);
}
```

3. Se repite el proceso para cada pixel de la imagen. Para esto, se crea una función que dado el índice del hilo, este se encarga de realizar el proceso anterior para cada pixel de la región que le corresponda.

```c++
void blur_thread(int ir, int fr){
	for(int i=ir; i<fr; i++)
		for(int j=0; j<width; j++)
			for(int k=0; k<3; k++)
				blur_image.at<Vec3b>(i,j)[k] = cal_intensity(i,j,kernel_size,k);
}
```

