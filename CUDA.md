Para ejecutar el algoritmo usando hilos de una GPU Nvidia, se realizó el siguiente procedimiento.

1. Importar las librerías de CUDA para c++

```c++
#include <cuda.h>
#include <cuda_runtime.h>
```

2. Para copiar los datos desde el host (CPU) al device (GPU) se copiaron los datos de la imagen a un arreglo de enteros. Como cada pixel es codificado como tres `unsigned char` (uno para canal de colores) se puede hacer una combinación lineal para guardarlos en un `int`.

```c++
int aux = 0;
for(int i=0; i<width; i++){
	for(int j=0; j<height; j++){
		h_image[aux] = image.at<Vec3b>(j,i)[0];
		h_image[aux] += image.at<Vec3b>(j,i)[1] * 1000;
		h_image[aux] += image.at<Vec3b>(j,i)[2] * 1000000;
		aux++;
	}
}
```

3. Una vez configurada la imagen, procedemos a separar espacio en la GPU para el arreglo que acabamos de crear, y para el arreglo que contendrá la imagen con el efecto borroso.

```c++
	int *d_image = NULL;
	err = cudaMalloc((void **)&d_image, size);
	if(err != cudaSuccess){
		cout<<"Error separando espacio imagen normal en GPU "<<cudaGetErrorString(err)<<endl;
		return -1;
	}

	int *d_blur = NULL;
	err = cudaMalloc((void **)&d_blur, size);
	if(err != cudaSuccess){
		cout<<"Error separando espacio imagen difuminada en GPU "<<cudaGetErrorString(err)<<endl;
		return -1;
	}
```

4. Copiamos el arreglo que contiene nuestra imagen desde la CPU a la GPU.

```c++
	err = cudaMemcpy(d_image, h_image, size, cudaMemcpyHostToDevice);
	if (err != cudaSuccess){
		cout<<"Error copiando datos a GPU "<<cudaGetErrorString(err)<<endl;
		return -1;
	}
```

5. Configuramos los bloques que serán lanzados en la GPU.

```c++
int blocksPerGrid = (height + num_threads - 1) / num_threads;	
```

6. Lanzamos los bloques y los hilos.

```c++
blur_thread<<<blocksPerGrid, num_threads>>>(d_image, width, height, kernel_size, height, d_blur);
err = cudaGetLastError();
if (err != cudaSuccess){
	cout<<"Fallo al lanzar Kerndel de GPU "<<cudaGetErrorString(err)<<endl;
	return -1;
}
```