* Primera Iteración: <br /> 
En la primera iteracion se plantea el desarrollo de la librería MPointer para que pueda ser utilizada de manera local por el programador que incluya la librería. La primera iteracion incluye aspectos como: Instanciar objetos de la clase MPointer, utilizar los métodos sobrecargados de `&` y de `*` incluidos en la librería, comprobar que las instancias estén bien creadas entre otras. <br />
Además en la primera iteración se crea el MPointerGC, el encargado de verificar que los MPointers creados por el desarrollador sigan referenciados, en caso contrario esta Intancia de GC se encarga de destruir la referencia.
<br />
<br />

* Segunda Iteración <br />
Se pretende que se haga uso del objeto MPointer mediante la administración de un servidor, usando de la misma manera la biblioteca de MPointer. Para ello se utiliazará un servicio Cliente/Servidor mediante la comunicación vía archivos JSON<br />



