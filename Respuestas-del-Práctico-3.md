### 6) ¿Qué es una wiki?¿Para que suele usarse? Investigue, cómo usar la wiki del github. Cargue en la wiki de su repositorio todas las respuestas.

Una wiki es un tipo de página web en la que los usuarios pueden crear, editar y organizar contenido. Son muy útiles para documentar información de manera estructurada.

### 7) En la Wiki de su repositorio: explique con sus propias palabras cuál es la diferencia entre memoria dinámica y estática. ¿Cuáles son las características de cada una? ¿En qué casos se debe usar cada una?

La diferencia principal entre la memoria dinámica y estática es que una se asigna en tiempo de ejecución utilizando funciones como "malloc", "calloc", "realloc" y la otra se asigna en tiempo de compilación respectivamente.

### Características de la Memoria Estática: 
* Asignación de Memoria: se asigna en tiempo de compilación.
* Duración de vida: permanecen en la memoria durante toda la vida útil de nuestro programa.
* Ubicación: los datos están almacenados en el segmento de datos de la memoria.
* Tamaño: está determinado por las variables declaradas en el código y no cambia durante la ejecución del programa.
* Usos: Se utiliza para almacenar datos constantes durante la ejecución del programa o para variables globales y locales estáticas dentro de funciones.

### Características de la Memoria Dinámica:
* Asignación de memoria: se asigna en tiempo de ejecución con las funciones antes mencionadas.
* Duración de vida: Permanecen en la memoria hasta que se libera su memoria usando "free", pudiendo ocurrir esto en cualquier momento de la ejecución del programa.
* Ubicación: se almacenan en el heap de la memoria.
* Tamaño: se puede ajustar en tiempo de ejecución según las necesidades del usuario.
* Usos: Se utiliza para manejar datos de tamaño variable que pueden cambiar en tiempo de ejecución.

La memoria estática deberíamos usarla para datos de tamaño fijo y conocidos en tiempo de compilación, mientras que la memoria dinámica debemos usarla para datos de tamaño variable que cambien en tiempo de ejecución.
