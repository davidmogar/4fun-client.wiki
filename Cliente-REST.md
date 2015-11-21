El primer cliente que desarrollaremos será el cliente REST. Este será el que suministrará a los usuarios unos controles para manejar sus personajes y mandar mensajes de texto.

El tutorial entrará únicamente en detalle en el código JavaScript, quedando la hoja de estilos y el código HTML fuera del alcance del proyecto, aunque se suministrarán ficheros de ejemplo e instrucciones para incluirlos en el mismo.

## 4fun-client.js
![REST logo](http://davidmogar.leakedbits.com/uploads/github/4fun/wiki/restful.png)

El fichero más importante de este cliente es `4fun-client.js`, el cual crearemos y editaremos con el siguiente comando:
```
$ vim /var/www/4fun/htdocs/client/js/4fun-client.js
```

Empezaremos definiendo el esqueleto básico del mismo, el cual puede verse a continuación:

``` javascript
var url = 'http://[IP]:3000/user/';
var token;

$(function() {

});
```
En este código se crean dos variables. La primera de ellas, `url`, contiene la ruta a parcial de todas las peticiones al servidor REST (recordad cambiar `[IP]` por la dirección donde tengáis desplegado este). La segunda, `token`, guardará el _token_ del usuario una vez se conecte este. Después, se define una función de jQuery que se ejecutará una vez se cargue completamente la página. En lo sucesivo nos referiremos a esta función como `onReady`.

### Control de eventos de ratón
El sitio web contendrá 6 controles básicos, todos identificados por un `id` propio. Son los siguientes:
* `#down`: Enlace para solicitar mover el jugador hacia abajo.
* `#left`: Enlace para solicitar mover el jugador hacia la izquierda.
* `#right`: Enlace para solicitar mover el jugador hacia la derecha.
* `#up`: Enlace para solicitar mover el jugador hacia arriba.
* `#name`: Cuadro de texto donde introducir el nombre del usuario.
* `#say`: Cuadro de texto donde escribir un mensaje para ser enviado al servidor.

Los eventos de ratón actuarán sobre los enlaces de movimiento. Incluiremos el siguiente código dentro de la función `onReady`:

``` javascript
/* Call move function if the user clicks over an arrow button */
$('#down, #left, #right, #up').click(function() { move(this.id); });
```

Este código define una _callback_ que se ejecutará al hacer click sobre cualquiera de los enlaces. Posteriormente ejecutará la función `move`, la cual se comentará más adelante.

### Control de eventos de teclado
Necesitaremos tres eventos de teclado en este cliente. El primero de ellos, cuyo código insertaremos en la función `onReady`, actuará sobre los enlaces de dirección al igual que hacíamos con el ratón:
``` javascript
/*
 * Call move function if an arrow key is pressed or remove active
 * class if released-
 */
$(document).on('keydown keyup', function(e) {
  var direction = { 37: 'left', 38: 'up', 39: 'right',
          40: 'down' }[event.keyCode];

  if (typeof direction !== 'undefined') {
    (event.type == 'keyup')? move(direction) : $('#' + direction)
            .addClass('active');
  } 
});
```
En este código escuchamos eventos del tipo `keydown` y `keyup`. Obtenemos una cadena de texto que determina la dirección de movimiento solicitada y que se obtiene a partir del código de la tecla pulsada (`event.keyCode`). Posteriormente, si la dirección es válida, solicitamos que el jugador se mueva llamando a la función `move` si el usuario ha levantado el dedo de la tecla o, por el contrario, añadiremos la clase `.active` al enlace en el caso de que esté presionando, la cual añadirá un efecto que simulará una tecla presionada (véase el código CSS).

A continuación definiremos la porción de código que controla la conexión con el servidor para obtener un _token_ de usuario. Este código deberá ser añadido nuevamente dentro de la función `onReady`:

``` javascript
/* Send the connection request on enter */
$('#name').on('keyup', function(event) {
  if (event.which == 13 && !event.shiftKey) {
    var name = $('#name').val();
    if (name != '') {
      $.get(url + name, function(data) {
        token = data.token;
        $('#login').slideUp();
        $('#controls').slideDown();
      });
    }
  }
});
```

El evento se disparará cuando pulsemos la tecla `ENTER` en el elemento `#name` y la levantemos. Al hacerlo, obtendremos el valor de este y, si no es vacío, realizaremos una petición `get` mediante jQuery a la url formada por la ruta parcial vista anteriormente y el nombre introducido por el usuario. Esto, como vimos en el tutorial dedicado al [servidor REST](https://github.com/davidmogar/4fun-server/wiki/Servidor-REST), devolverá el _token_ del usuario, el cual almacenaremos como paso previo a ocultar el panel de _login_ y mostrar los controles de usuario.

El último evento que incluiremos en la función `onReady` será el encargado de enviar un mesaje de texto al servidor. Su código puede verse a continuación:

``` javascript
/* Send message on enter */
$('#say').on('keyup', function(event) {
  if (event.which == 13 && !event.shiftKey) {
    var sayInput = $('#say');
    $.post(url + token + '/say?message=' + sayInput.val());
    sayInput.val('');
  }
});
```

Como puede verse, el código es similar al del evento anterior. La función _callback_ se disparará al soltar la tecla `ENTER`, momento en el cual obtendremos el valor del cuadro de texto `#say` y realizaremos una petición `post` a la url formada por la ruta parcial, el _token_ del usuario, la acción `say?message=` y el mensaje del usuario. Una vez enviada esta petición, borraremos el contenido del cuadro de texto.

### Función `move`
La última porción de código que nos queda definir es la función `move`, la cual se ocupa de realizar la petición `get` que solicita el movimiento del jugador, y de eliminar la clase `.active` que incluíamos anteriormente, para que el enlace no parezca presionado. El código de esta función es el siguiente:

``` javascript
/* Sends an ajax request to move the player in the specified direction */
function move(direction) {
  $.get(url + token + '/move/' + direction);

  /* Remove active class on button. It is not pressed anymore */
  $('#' + direction).removeClass('active');
}
```

### Código completo
``` javascript
var url = 'http://156.35.95.69:3000/user/';
var token;

$(function() {

  /* Call move function if the user clicks over an arrow button */
  $('#down, #left, #right, #up').click(function() { move(this.id); });

  /*
   * Call move function if an arrow key is pressed or remove active
   * class if released-
   */
  $(document).on('keydown keyup', function(e) {
    var direction = { 37: 'left', 38: 'up', 39: 'right',
            40: 'down' }[event.keyCode];

    if (typeof direction !== 'undefined') {
      (event.type == 'keyup')? move(direction) : $('#' + direction)
              .addClass('active');
    } 
  });

  /* Send the connection request on enter */
  $('#name').on('keyup', function(event) {
    if (event.which == 13 && !event.shiftKey) {
      var name = $('#name').val();
      if (name != '') {
        $.get(url + name, function(data) {
          token = data.token;
          $('#login').slideUp();
          $('#controls').slideDown();
        });
      }
    }
  });

  /* Send message on enter */
  $('#say').on('keyup', function(event) {
    if (event.which == 13 && !event.shiftKey) {
      var sayInput = $('#say');
      $.post(url + token + '/say?message=' + sayInput.val());
      sayInput.val('');
    }
  });
});

/* Sends an ajax request to move the player in the specified direction */
function move(direction) {
  $.get(url + token + '/move/' + direction);

  /* Remove active class on button. It is not pressed anymore */
  $('#' + direction).removeClass('active');
}
```