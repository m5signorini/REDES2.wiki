La práctica se estructura en un programa principal, cuya única labor es llevar a cabo las inicializaciones necesarias, y 4 clases que se encargarán de controlar el funcionamiento de la aplicación una vez esta haya sido lanzada por el main. Las inicializaciones consisten en guardar nuestra ip y puertos, crear un objeto de cada clase necesaria y asociarlos a la aplicación, y lanzar un hilo encargado de escuchar en la conexión de control. Una vez hecho esto, se inicia la aplicación. 

# Config

El fichero de configuración nos permite indicar ip y puertos tcp y udp, de forma que el programa, para inicializar estos datos, únicamente tiene que leer el fichero. Si la IP se especifica como 'default', esta se inicializará como la IP local del equipo, obtenida con gethostbyname().

# VideoData

Esta clase, definida en video.py, se encarga de la comunicación UDP. Guarda IP y puerto del usuario y del destinatario, inicializa el socket del usuario para la comunicación UDP, y envía y recibe paquetes UDP por dicho socket (en este caso, los frames de vídeo).

# DiscoveryServer

Esta clase, definida en dserver.py, se encarga de la comunicación con el servidor de descubrimiento. Así, abre un socket TCP con el servidor, por el que podrá enviar los comandos REGISTER, QUERY, LIST_USER y QUIT.

# VideoControl

Esta clase, definida en vcontrol.py, se encarga de las comunicaciones TCP de control. Inicializa un hilo que llevará a cabo esta tarea, crea un socket de escucha y otro para enviar, y podrá enviar los comandos CALLING, CALL\_HOLD, CALL\_RESUME, CALL\_END, CALL\_ACCEPTED, CALL\_DENIED y CALL\_BUSY. También se encarga de recibir estos comandos de parte del otro extremo y los procesa.

# VideoClient

Esta clase se encarga de manejar la interfaz gráfica y su interacción con el cliente. Así, al iniciar la aplicación, se muestra la ventana principal con la imagen dada por la webcam y cuatro botones: _Conectar_, _Colgar_, _Salir_ y _Log In_. Los dos primeros se encuentran deshabilitados, ya que no se puede realizar ninguna acción sin registrarse previamente (excepto salir).

## Registro

Si pulsamos sobre el botón de _Log In_, se abre un formulario de registro, que tomará los datos introducidos por el usuario (nick y contraseña) y los enviará al servidor de descubrimiento. Esto se hace a través de la clase **dserver**, que envía al servidor el comando REGISTER con los datos aportados y devuelve la respuesta del mismo. Si el usuario ha introducido una contraseña incorrecta, se le informará de ello, impidiéndole hacer nada más mientras no introduzca la correcta (excepto salir). Si todo va bien, se habilitará el botón de _Conectar_ y se dará la bienvenida al usuario.

## Conexión

Si, una vez registrados, pulsamos sobre el botón de _Conectar_, se abre un nuevo formulario, que despliega una lista de usuarios cuyo nick tenga alguna coincidencia con el que vamos escribiendo. Dicha lista se obtiene, de nuevo, a través de la clase **dserver**, que envía al servidor el comando LIST\_USERS y obtiene una lista con todos los nicks registrados. Una vez introducido un nick, podremos iniciar una conexión con el usuario al que corresponda pulsando _Llamar_. Para ello, **dserver** envía al servidor el comando QUERY, que buscará el nick pedido y nos devolverá su IP y puerto para que podamos conectar con él. Si el nick introducido no existe, se informará de ello al usuario para que pueda introducir uno nuevo. Si el nick es correcto, se inicia una conexión de control con el puerto del receptor, y se enviará al usuario correspondiente el comando de control CALLING, a través de **vcontrol**, por dicho puerto.

## Llamada

Desde el punto de vista del que llama, tras el envío del CALLING se comprueba su resultado. Si el receptor no está conectado en este momento, o está ocupado(CALL\_BUSY), vencerá un tiempo de espera asociado a la conexión de control y se informará al emisor del error. Si el receptor rechaza la llamada(CALL\_DENIED a través de **vcontrol**), de nuevo se informará al emisor. Si la llamada es aceptada, se pedirá al emisor que elija si quiere enviar la imagen de su webcam o un vídeo (en este caso se abrirá una ventana para seleccionar el archivo con el vídeo a enviar). Tras esto, se ponen los flags de control a su valor correspondiente para indicar que estamos en una llamada (inACall = 1) y que el botón de pause o de stop no han sido pulsados (flag\_hold = flag\_end = 0). El sieguiente paso es crear dos hilos, uno que se encargará del envío de vídeo al otro extremo (t\_send) y otro que se encargará de la recepción del vídeo entrante (t\_receive) y de mostrar dicho vídeo.

Desde el punto de vista del llamado, tras recibir un CALLING por el socket correspondiente, un popup informa de que se está recibiendo una llamada, permitiendo así al usuario aceptarla o rechazarla. Si se rechaza, se enviará al emisor un CALL\_DENIED a través de **vcontrol** por la conexión abierta. Si se acepta, tras un QUERY para obtener su IP y puerto, se abre una conexión de control con el emisor por la que se envía un CALL_ACCEPTED. Después se seguirá la misma secuencia de acciones que en el emisor para elegir vídeo o cámara y lanzar los hilos.

## Envío de vídeo

Para comenzar, el thread encargado de enviar vídeo fija la dirección de destino como la tupla que continene la ip del destinatario (obtenida tras QUERY) y su puerto udp (pasado como parámetro en CALLING). Después, en un bucle, va leyendo frames de la cámara o del vídeo especificado, según qué opción de las dos se haya seleccionado, y los va enviando. Esto se hace a través de la función de **video** send_video. Esta recibe un frame y una resolución, prepara una cabecera especificando nº de paquete, tiempo, resolución y fps, lo comprime y codifica como jpg, le añade los headers y lo envía por udp a través del la dirección de destino fijada al principio.

## Recepción de vídeo

Para comenzar, el thread encargado de recibir vídeo actualiza la imagen mostrada en el interfaz según lo que vayamos a enviar (cámara o vídeo) y añade los botones de play, pause y stop para el control. Una vez hecho esto, crea una cola para ir almacenando los frames recibidos para después irlos mostrando. Para recibir un frame, se usa la función receive_video de **video**, que recibe en nuestro puerto udp el tamaño de bytes especificado, lo decodifica, extrae la cabecera y devuelve por una parte esta y por otra el frame a mostrar. Ahora, en un bucle iremos recibiendo frames y mostrándolos en la segunda imagen de la pantalla, mientras no se finalice la llamada.

## Play, pause, stop

El control se realiza gracias a las banderas _flag\_hold_ y _flag\_end_. Cuando la bandera de espera está activa, el bucle de recepción no carga nuevos frames, por lo que la imagen recibida se queda pausada hasta que se baje la bandera y los frames recibidos en este tiempo quedarán guardados en la cola. Cuando la bandera de fin está activa, el bucle de recepción se para, y se deja de mostrar la imagen recibida y los botones de control. Así, el botón de pause activa _flag\_hold_, el de play lo desactiva, y el de stop y colgar activan _flag\_end_. Además, con la bandera _inACall_ indicamos si estamos en una llamada o no, con lo que solo se envía vídeo si esta bandera está activa (stop y colgar la desactivan). 
