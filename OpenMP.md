Para ejecutar el algoritmo usando Openmp, se realizó el siguiente procedimiento.

1. Importar la librería de openmp para c++

```c++
#include <omp.h>
```

2. Editar la variable de número de hilos de acuerdo a los dados por consola.

```c++
omp_set_num_threads(num_threads);
```

3. Lanzar el número de hilos y ejecutar la función `blur_thread` previamente vista para cada uno de ellos.

```c++
#pragma omp parallel
{
		int ID = omp_get_thread_num();
		blur_thread(ID*(height/num_threads), (ID+1)*(height/num_threads));
}
```

4. Una vez finalizada la sección `#pragma`, todos los hilos han finalizado. Por esto, ya se puede escribir la imagen con el efecto borroso sin temor a que un hilo continúe ejecutándose.