# Características, Historias de Usuario y Tareas

### Niveles
* Caracterisitca
	* Historia de Usuario
		* Tareas

### Primera Iteración
* Puntero MPointer
	* Yo como usuario de MPointer deseo tener un nuevo tipo de dato de tipo genérico para realizar trabajos programados.
		* Crear la clase template MPointer<T>.
		* Idear el atributo T* de MPointer.
	* Yo como usuario de MPointer deseo que se reserve memoria para MPointer y para el dato a introducir en MPointer.
		* Elaborar un constructor que me permita reservar un espacio de memoria para un MPointer.
	 	* Hacer que el constructor también reserve el espacio de memoria para un int.
	* Yo como usuario de MPointer deseo poder asignar un valor al dato MPointer creado.
		* Sobrecargar el operador * para realizar esta labor.
	* Yo como usuario de MPointer deseo poder obtener de vuelta el valor del dato MPointer.
		* Sobrecargar el operador & para realizar esta labor.
	* Yo como usuario de MPointer deseo que se verifique el tipo de datos declarado.
		* Sobrecargar el operador = para realizar esta labor.

* Biblioteca MPointer
	* Yo como usuario de MPointer deseo que MPointer cuente con una biblioteca de funciones para usarlas en mis proyectos.
		* Declarar una nueva librería en C++, con source file y header file.
	* Yo como usuario de MPointer deseo que esa biblioteca sea importable en cualquier programa que desarrolle.
		* Declarar una librería en C++ como una librería dinámica.
		* Realizar el testeo del contenido de la librería con un programa en tiempo real.

* MPointerGC(Garbage Collector)
	* Yo como usuario de MPointer deseo que exista un destructor que se encargue de liberar memoria de los MPointer instanciados .
		* Crear la clase template MPointerGC<T>.
		* Investigar sobre el patrón de diseño Singleton e implementarlo en GC.
	* Yo como usuario de MPointer deseo que el GC de MPointer se ejecute cada cierta cantidad de tiempo, como un thread para que limpie las variables que ya no son utilizadas .
		* Investigar sobre implementación de threads en C++.
		* Implementar un thread como método de MPointerGC que ejecute éste cada n segundos.
	* Yo como usuario de MPointer deseo que en GC de MPointer se guarden las referencias y direcciones de memoria de los MPointers declarados.
		* Declarar el operador "New", el cual guardará en GC las direcciones de memoria de los MPointers declarados.
		* Declarar un atributo o método, puede ser un contador, el cual cuente el número de referencias de un MPointer al declararlo.
	* Yo como usuario de MPointer deseo que en GC exista una estructura de datos que almacene todas las direcciones de memoria utilizadas.
		* Implementar listas enlazadas en C++, de preferencia <T>.
		* Hacer un atributo lista enlazada en GC, tal que las listas enlazadas guarden las direcciones de memoria de MPointer.
		* Hacer un atributo lista enlazada en GC, tal que las listas enlazadas guarden las referencias de MPointer.
	* Yo como usuario de MPointer deseo que GC elimine las referencias de los MPointers instanciados cuando se llame al destructor MPointer.
		* Llamar al destructor de MPointer cuando éste es invocado y obtener cuál referencia se ha eliminado.
		* Eliminar de las listas enlazadas tanto las referencias y las direcciones de memoria de MPointer.

* Ordenamiento
	* Yo como usuario de MPointer deseo implementar un algoritmo de ordenamiento con datos de tipo MPointer.
		* Implementar el algoritmo BubbleSort para listas doblemente enlazadas que contienen MPointer.
		* Implementar el algoritmo QuickSort para listas doblemente enlazadas que contienen MPointer.
		* Implementar el algoritmo InsertionSort para listas doblemente enlazadas que contienen MPointer.


