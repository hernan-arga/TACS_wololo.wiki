A continuación, se procederá a justificar las diferentes decisiones tomadas en cuanto al código y en cuanto a decisiones de diseño.

* ERole es un enum debido a la alta flexibilidad que este proporciona a la hora de habilitar un cambio de decisión en cuanto a la creación de un usuario. Por ejemplo, si un usuario quiere volverse administrador en el futuro, este podrá hacerlo gracias a esta decisión de diseño.

* La clase GeoRef tiene modos de lectura en json y haciendo request por internet, implementados con un patrón strategy, para poder hacer tests con los datos de la api sin conectarse a Internet.

* Además, se utiliza un enum para los estados de juego, lo que nos permite cambiar facilmente entre un estado a otro al juego. Ya que, si por ejemplo se tuviese clases del estilo: JuegoCreado, JuegoTerminado, esto no nos sería util porque es necesario que el juego cambie el estado con facilidad. También, al ser un enum, si en el día de mañana aparece un nuevo estado de juego, basta con agregarlo al enum, haciendo que sea sencillo hacer esta operación brindándonos flexibilidad.

* Decidimos modelar los movimientos de gauchos utilizando un patrón command, de esta manera fue mas facil la estadistica de los mismos, y nos es posible volver atras en caso de ser necesario

* Para lograr ubicar los municipios en las imágenes de las provincias utilizamos interpolación lineal, de manera que generamos una relacion entre las posiciones X e Y de la imagen y las latitudes y longitudes.

* Por útimo, se decidió tener una clase por cada modo de municipalidad, para que si en algún futuro hay un nuevo requerimiento que haya un nuevo modo de Municipalidad, solo basta con crear una nueva clase para el nuevo modo de Municipalidad.