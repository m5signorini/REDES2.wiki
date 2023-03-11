# Gestión de identidades y usuarios

Se realiza desde id_management.py, y permite crear, buscar y borrar identidades a través de las funciones que siguen:

## Create_id

En primer lugar, se obtiene el par de claves pública y privada que van a estar asociadas al nuevo id. Son claves RSA de 2048b de longitud. Seguidamente, estas claves se transforman a formato pem, que va a ser el formato en que se guarden. Estas claves se almacenan localmente, en el path relativo especificado por la aplicación para tal efecto, y de donde serán recuperadas más adelante. Después, se manda una petición POST al API, que lleva como cabecera la autorización de acceso dada por el token del usuario, y como argumentos nombre, email y clave pública asociados al nuevo id. Tras esta llamada al API, si no ha habido ningún problema, el nuevo id queda creado y asociado a dichos parámetros.

## search_id

Dada una cadena a buscar, se construye una petición POST para el API, que lleva como cabecera la autorización de acceso dada por el token del usuario, y como argumento la cadena a buscar. Una vez realizada esta petición, si no ha habido ningún error, obtenemos una lista de usuarios registrados cuyo nombre o email contienen la cadena pedida. Imprimimos entonces un mensaje que indique el número de usuarios encontrados, seguido de una lista con nombre, email e id de los mismos.

## delete_id

Dado un id a borrar, se construye una petición POST para el API, que lleva como cabecera la autorización de acceso dada por el token del usuario, y como argumento el id a borrar. Se envía la petición de borrado al API, y, si no hay ningún problema, se informa al usuario de que su id se ha borrado correctamente. En el caso de que se pida borrar un id inexistente o que no esté asociado al token del usuario, el servidor responderá con un error 401, informando de que el id pedido no existe.

# Cifrado y firma de archivos

Se realiza desde encryption.py, y permite cifrar y firmar archivos, por separado o ambas cosas a la vez. Lo hace a través de las siguientes funciones:

## generate_encrypted_signed_file

Esta función nos permite firmar un fichero y después cifrarlo para unas claves pública y privada dadas, en el caso de que estas se pasen por parámetro, o para las clave privada del usuario, obtenida al registrarse y la correspondiente a un id dado. Para comenzar, se obtienen los datos contenidos en el fichero a subir, así como su nombre. Después, si no se ha pasado una clave como argumento, recupera la clave privada del usuario de donde está almacenada localmente. Una vez hecho esto, lo primero es firmar los datos, es decir, cifrarlos con la clave privada del usuario. En segundo lugar, si no se ha especificado una clave pública del destinatario, realizamos una petición al servidor para obtener la clave pública del id pedido. Si no hay ningún id, no se podrá recuperar dicha clave y se imprimirá un mensaje de error. Ahora, ciframos los datos, concatenados a la firma previamente obtenida. Para ello, primero se cifran los datos y la firma con AES, usando una clave de sesión generada aleatoriamente. Después, se cifra esta clave con RSA, usando la clave pública del destinatario. El resultado final de la operación son estas tres cosas concatenadas: el vector de inicialización usado por AES, la clave de sesión cifrada con RSA, y el mensaje y firma cifrados con AES.

## generate_encrypted_file

Esta función nos permite cifrar un fichero para una clave dada, en el caso de que esta se pase por parámetro, o para la asociada a un id dado. Para comenzar, se obtienen los datos contenidos en el fichero a subir, así como su nombre. Después, si no se ha pasado una clave como argumento, se realiza una petición al servidor para obtener la clave pública del id pedido. Si no hay ningún id, no se podrá recuperar dicha clave y se imprimirá un mensaje de error. Ahora, ciframos los datos. Para ello, primero se cifran con AES, usando una clave de sesión generada aleatoriamente. Después, se cifra esta clave con RSA, usando la clave pública dada. El resultado final de la operación son estas tres cosas concatenadas: el vector de inicialización usado por AES, la clave de sesión cifrada con RSA, y el mensaje cifrado con AES.

## generate_signed_file

Esta función nos permite firmar un archivo y guardaro bajo la extensión _signed. Se puede firmar el archivo para una clave pasada como parámetro, o, en caso de que no se pase ninguna, para la clave privada obtenida por el usuario al registrarse y que está almacenada localmente (en este caso, primero deberemos recuperarla). Una vez tengamos la clave, ciframos el archivo con ella, y guardamos lo obtenido en un nuevo fichero de nombre \[nombre del fichero original]\_signed.

## verify_file 

Esta función recibe un archivo firmado (es decir, la firma concatenada a los datos sin alterar) y una clave pública, y comprueba que el archivo ha sido firmado con la clave privada de la persona a quien corresponde la clave pública dada. Para ello, descifra la firma con la clave pública por una parte, y calcula el hash de los datos por otra. Después, comprueba que ambos resultados coinciden. Si es así, el archivo está verificado correctamente. Si no, el archivo ha sido corrompido.

## verify_encrypted_file

Esta función recibe un archivo cifrado y firmado, y claves privada y pública, y comprueba que el archivo ha sido firmado por quien dice. Para ello, primero se recupera el vector de inicialización usado por AES, la clave de sesión y el mensaje cifrado, que vienen concatenados. La clave viene cifrada con RSA, por lo que la desciframos usando la clave privada dada (ya que ha sido cifrada con la clave pública). Una vez obtenida la clave en claro, descriframos el mensaje usando el vector de inicialización y la clave de sesión. Ahora que tenemos el mensaje, lo separamos en dos partes que están concatenadas, por una parte el mensaje en sí, y por otra parte la firma. Ahora se descifra la firma con la clave pública por una parte, y se calcula el hash de los datos por otra. Después, se comprueba que ambos resultados coinciden. Si es así, el archivo está verificado correctamente. Si no, el archivo ha sido corrompido.

# Envío y descarga de ficheros

## upload

Para comenzar, se obtienen los datos contenidos en el fichero a subir, así como su nombre. Después, se recupera la clave privada del usuario de donde está almacenada localmente. Una vez hecho esto, lo primero es firmar los datos, es decir, cifrarlos con la clave privada del usuario. En segundo lugar, realizamos una petición al servidor para obtener la clave pública del destinatario a través de su id. Ahora, ciframos los datos que vamos a enviar, concatenados a la firma previamente obtenida. Para ello, primero se cifran los datos y la firma con AES, usando una clave de sesión generada aleatoriamente. Después, se firma esta clave con RSA, usando la clave pública del destinatario. Lo que vamos a subir al servidor son estas tres cosas concatenadas: el vector de inicialización usado por AES, la clave de sesión cifrada con RSA, y el mensaje y firma cifrados con AES. Ahora que tenemos todo preparado, enviamos una petición POST para el API, que lleva como cabecera la autorización de acceso dada por el token del usuario, y como argumentos el nombre del fichero y los datos encriptados y firmados. Si no hay ningún error, informamos al usuario de que el fichero se ha subido correctamente y le mostramos el id que tiene el archivo en el servidor, para que pueda buscarlo o descargarlo.

## download 

Para comenzar, el usuario que nos haya enviado un fichero debe darnos su id. Una vez tengamos esto, recuperamos nuestra clave privada de donde está almacenada localmente. En segundo lugar, enviamos una petición POST al API, que lleva como cabecera la autorización de acceso dada por el token del usuario, y como argumento el id del fichero. Si no hay ningún error, el servidor nos devuelve el contenido del fichero, cifrado y firmado. Después, intentamos encontrar el nombre original del fichero en los datos. Si no lo encontramos, se guardará como "download". Ahora comenzamos el proceso de descifrado y verificación. Al igual que hemos descrito en verify\_encrypted_file, primero separamos vector de inicializacion, clave de sesión cifrada y mensaje y firma cifrados. Seguidamente, descriframos la clave de sesión con nuestra clave privada, y el mensaje y firma con la clave de sesión y el vector de inicialización. Luego separamos mensaje y firma, desciframos esta última con la clave pública del emisor (que previamente hemos obtenido del servidor con su id) y la comparamos con el hash del mensaje. Si no hay ningún error, tendremos el archivo descargado y disponible, aunque puede que tengamos que cambiar su extensión para verlo, ya que por defecto se descarga como txt. Si hay algún error, informaremos de ello al usuario con el mensaje correspondiente.

## list_files

Esta función realiza una petición POST al API, que lleva como cabecera la autorización de acceso dada por el token del usuario, y que accede a la lista de archivos asociados al mismo. Si no hay ningún error, se muestra un mensaje que informa del número de archivos subidos, y después los lista con nombre e id.

## delete_file 

Dado un id, correspondiente a un archivo, a borrar, se construye una petición POST para el API, que lleva como cabecera la autorización de acceso dada por el token del usuario, y como argumento el id a borrar. Se envía la petición de borrado al API, y, si no hay ningún problema, se informa al usuario de que el archivo se ha borrado correctamente. En el caso de que se pida borrar un archivo inexistente o que no esté asociado al token del usuario, el servidor responderá con un error 401, informando de que el archivo pedido no existe o no se tiene permiso para acceder a él.
