Para ejecutar el algoritmo usando hilos POSIX, se realizó el siguiente procedimiento.

1. Importar la librería de hilos POSIX para c++

```c++
#include <thread>
```

2. Apartar espacio de memoria para la cantidad de hilos que se van a lanzar.

```c++
thread m_threads[num_threads];
```

2. Lanzar el número de hilos y ejecutar la función `blur_thread` previamente vista para cada uno de ellos.

```c++
for(int i=0; i<num_threads; i++)
		m_threads[i] = thread(blur_thread, i*(height/num_threads), (i+1)*(height/num_threads));
```

3. Esperar que todos los hilos finalicen para guardar la imagen con el efecto borroso.

```c++
for(int i=0; i<num_threads; i++)
		m_threads[i].join();
```