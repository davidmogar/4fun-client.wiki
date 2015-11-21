Con el cliente REST desarrollado en el apartado anterior permitimos a los usuarios modificar la posición de sus personajes y enviar mensajes de texto, pero no disponen de un _feedback_ visual de lo que está sucediendo. Esto es algo intencionado, pues desde el primer momento quisimos tener un panel centralizado donde se mostraría el estado del _chat_. Esta parte del tutorial cubre la comunicación con el servidor mediante WebSockets así como el procesado de la respuesta. Sin embargo, dada la extensión del fichero y el uso de librerías gráficas no relacionadas directamente con el objetivo del tutorial, gran parte del código será comentado brevemente.

## 4fun-panel.js
![WebSockets logo](http://davidmogar.leakedbits.com/uploads/github/4fun/wiki/websockets.png)

La parte central de este fichero es, como podéis imaginar, la comunicación con el servidor para recibir actualizaciones de los usuarios. Empezaremos creando el fichero `4fun-panel.js` con el siguiente comando y, seguidamente, incluiremos el código mostrado:
```
$ vim /var/www/4fun/htdocs/panel/js/4fun-panel.js
```

``` javascript
/* 
 * Define players hashmap. Keys will be the token received and
 * values the player
 */
var players = {}
 
$(function() {

  var ws = new WebSocket('ws://[IP]:3001');

  /* We'll receive actions from the server. Process each one! */
  ws.onmessage = function(event) { processAnswer(event.data) };
  
  /* Initialize the game stage */
  initializeStage();
});
```

Aunque el código es prácticamente autodescriptivo, lo analizaremos brevemente. En el mísmo creamos un _hashmap_ para almacenar tuplas _token_ - jugador, para poder acceder a estos en cada petición recibida. Seguidamente, en la función, la cual se ejecuta automáticamente al cargar la página, creamos un socket usando la _url_ de nuestro servidor y nos subscribimos al evento `onmessage`, para ser notificados cada vez que haya un nuevo mensaje proveniente del servidor. Al recibirlo, llamaremos a la función que se encargará de procesar la respuesta. Finalmente, inicilizaremos el escenario por el cual caminarán los jugadores.

Nuevamente, de la misma manera que en el apartado dedicado al cliente REST, en el fragmento de código anterior deberéis sustituir `[IP]` con la dirección de vuestro servidor.

### Procesado de la respuesta

Al recibir un nuevo mensaje, procesaremos el mismo mediante la función `processAnswer`, cuyo código es el siguiente:
``` javascript
function processAnswer(data) {
  data = JSON.parse(data);

  switch(data.action) {
    case 'connect':
      processConnectAction(data.token, data.name);
      break;
    case 'move':
      processMoveAction(data.token, data.direction);
      break;
    case 'say':
      processSayAction(data.token, data.message);
      break;
    case 'stop':
      processStopAction(data.token);
      break;
  }
}
```

El primer paso será transformar la cadena de texto recibida al formato JSON, con el objetivo de trabajar más sencillamente con él. Después, en función de la acción recibida, invocaremos uno de los siguientes métodos.

#### `processConnectAction(token, name)`
Procesa una acción de conexión. Crea un objeto de tipo `Player` y almacena la tupla _token_ - jugador en el _hashmap_ que creamos anteriormente. Así mismo, escribe un mensaje en el _chat_ de la aplicación para informar de la conexión del jugador.
``` javascript
/**
 * Called every time a new player connects to the chat.
 *
 * @param {token} connection token.
 * @param {name} name given by the player.
 */
function processConnectAction(token, name) {
  if (!(token in players)) {
    var player = new Player(name);
    players[token] = player;
    stage.addChild(player);

    var chat = $('#chat');
    $('#chat').append('<p class="client-message">' + name +
            ' has been connected.</p>');
    chat.scrollTop(chat[0].scrollHeight);
  }
}
```

#### `processMoveAction(token, direction)`
De existir el jugador en el mapa, mueve al mismo en la dirección indicada.
``` javascript
/**
 * Called on move action. Moves the player in the specified direction.
 *
 * @param {token} connection token.
 * @param {direction} direction to where to move the player.
 */
function processMoveAction(token, direction) {
  if (token in players) { players[token].move(direction); }
}
```

#### `processSayAction(token, message)`
Si el jugador existe, añade el mensaje recibido al _chat_, anteponiendo el nombre del jugador y moviendo la barra de _scroll_ hacia abajo para que este no quede oculto.
``` javascript
/**
 * Called on say action. Prints a message on the chat panel.
 *
 * @param {token} connection token.
 * @param {message} message to be printed.
 */
function processSayAction(token, message) {
  if (token in players) {
    var chat = $('#chat');
    chat.append('<p><span>' + players[token].playerName +
            ':</span>' + message + '</p>');
    chat.scrollTop(chat[0].scrollHeight);
  }
}
```

#### `processStopAction(token)`
Detiene el movimiento del jugador si este existe en el mapa.
``` javascript
/**
 * Called when a player request to stop.
 *
 * @param {token} connection token.
 */
function processStopAction(token) {
  if (token in players) { players[token].halt(); }
}
```

### Escenario de juego
Antes de comenzar a definir el escenario por el cual se moverán los jugadores, es necesario definir las siguientes variables al principio del fichero:
``` javascript
var stage, stageWidth, stageHeight, loader;
```

Hecho esto, ya podremos crear la función `initializeStage`, la cual es la encargada de inicializar el _canvas_ definido en el fichero HTML y de cargar los _assets_ necesarios (véase la sección de recursos). Su código es el siguiente:
``` javascript
/**
 * Initializes the game stage.
 */
function initializeStage() {
  stage = new createjs.Stage('game-canvas');

  /* Add resize event listener to adjust images size */
  window.addEventListener('resize', resizeStage, false);

  /* Load assets of the game */
  manifest = [
    { src: 'player-bald.png', id: 'player-bald' },
    { src: 'player-beard.png', id: 'player-beard' },
    { src: 'player-young.png', id: 'player-young' }
  ];

  loader = new createjs.LoadQueue(false);
  loader.addEventListener('complete', handleComplete);
  loader.loadManifest(manifest, true, 'assets/');

  resizeStage();
}
```
Podemos ver como comenzamos por crear un objeto `Stage`, el cual nos permitirá trabajar transparentemente con el canvas. Seguidamente creamos un _listener_ para que cada vez que la ventana cambie de tamaño se invoque la función `resizeStage`, la cual definiremos más adelante. Por último, definimos un _manifest_ con todos los ficheros que deberá cargar nuestro cliente del directorio `assets` y un _listener_ para que una vez terminada la carga, se invoque la función `handleComplete`.

### Control de las dimensiones del escenario

Como vimos en el apartado anterior, la función encargada de recibir los eventos de redimensión de la ventana es `resizeStage`, cuyo código es el siguiente:
``` javascript
function resizeStage() {
  var canvas = document.getElementById('game-canvas');

  stage.canvas.height = canvas.clientHeight;
  stage.canvas.width = canvas.clientWidth;

  /* Grab canvas with and height for later calculations */
  stageHeight = stage.canvas.height;
  stageWidth = stage.canvas.width;
}
```
En el mismo nos limitamos a coger las dimensiones en ancho y altura del objeto _canvas_ y asignarselas al escenario. También aprovechamos para copiar estos valores en las variables `stageHeight` y `stageWidth`. Dichas variables no son estrictamente necesarias, pero nos permiten trabajar con nombres más cortos.

### Carga de los assets y evento `tick`

El `tick` es un evento que se recibe periódicamente y a un intervalo fijo. Este es el momento en el que debemos actualizar todos nuestros objetos antes de ser redibujados. Para definir la función encargada de recibir estos eventos y de actualizar el estado del juego, debemos definir la función `handleComplete`, la cual será invocada, como vimos anteriormente, al completarse la carga de los _assets_. Este es su código:

``` javascript
/**
 * Called once all the assets are loaded.
 */
function handleComplete() {
  createjs.Ticker.timingMode = createjs.Ticker.RAF;
  createjs.Ticker.addEventListener('tick', tick);
}
```
Lo único que hacemos en esta función es usar el módo RAF para ignorar el _framerate_ y definimos la función que recibirá los eventos `tick`, la cual recibe el mismo nombre. El código de esta función puede verse a continuación:

``` javascript
/**
 * Called on each tick. Update player positions here.
 */
function tick(event) {
  var delta = event.delta / 1000;

  /* Call each player tick function */
  for (var playerToken in players) { players[playerToken].tick(delta); }

  stage.update(event);
}
```
De nuevo se trata de un código muy sencillo. Obtenemos el valor de delta y recorremos todos los valores del _hashmap_ para invocar la función `tick` de cada jugador, la cual se encargará de actualizar su posición. La última linea, `stage.update(event)`, actualiza el escenario y solicita el redibujado del mismo.

### Definición del objeto `Player`
La última parte del fichero está dedicada a definir el objeto que representa a cada jugador. En el mismo, se usa el siguiente código para heredar los atributos del objeto `Sprite` de la librería [Ease.js](http://www.createjs.com/#!/EaselJS) y para solicitar la inicialización del mismo:

``` javascript
/**
 * Player definition. This object use an Sprite internally and defines
 * some useful variables like player's name and velocity.
 */
var Player = function(name) {
  this.initialize(name);
}

Player.prototype = new createjs.Sprite();
Player.prototype.Sprite_initialize = Player.prototype.initialize;
```

La función encargada de la inicialización establecerá los valores por defecto y cargará un _sprite_ de manera aleatoria para que todos los jugadores no sean iguales. La función es la siguiente:
``` javascript
/**
 * Initializes the player with random image and position.
 */
Player.prototype.initialize = function(name) {

  /* Define player sprite */
  var image = ['player-bald', 'player-beard', 'player-young']
          [Math.floor(Math.random() * 3)]; 
  var spriteSheet = new createjs.SpriteSheet({
    images: [loader.getResult(image)],
    frames: { width: 64, height: 64, regX: 0, regY: 0 },
    animations: {
      down: [0, 2, 'down', 0.2],
      left: [3, 5, 'left', 0.2],
      right: [6, 8, 'right', 0.2],
      up: [9, 11, 'up', 0.2]
    }
  });

  this.constructor(spriteSheet);

  this.playerName = name;
  this.width = 64;
  this.height = 64;
  this.x = Math.floor(Math.random() * (stageWidth - this.width));
  this.y = Math.floor(Math.random() * (stageHeight - this.height - 50));
  this.velocity = 60;
  this.gotoAndStop(['down', 'left', 'right', 'up']
          [Math.floor(Math.random() * 4)]);
  this.direction = '';
}
```
La parte de definición del _sprite_ es quizás la más difícil de comprender, ya que define valores propios del _spritesheet_ utilizado. Para entenderla correctamente se recomienda acudir a la [documentación oficial](http://createjs.com/Docs/EaselJS/classes/SpriteSheet.html) de la librería.

#### Gestión del movimiento
El control del movimiento de los jugadores se realiza a través de la funciones `move` y `halt`. Estas actúan sobre la variable `direction` alterando su valor, cambiando así mismo la animación del jugador en el caso de un cambio de dirección o deteniéndola si el usuario solicita detener a su jugador. El código de ambas funciones es el siguiente:

``` javascript
/**
 * Change the player direction.
 *
 * @param {direction} new player direction.
 */
Player.prototype.move = function(direction) {
  this.direction = direction;
  this.gotoAndPlay(direction);
}

/**
 * Halts the player in the current position. Not use stop as
 * method name. Won't work.
 */
Player.prototype.halt = function() {
  this.stop();
  this.direction = '';
}
```

#### Función `tick` del jugador
La última función, y la más importante pues es la encargada de actualizar el estado del jugador, es la función `tick` que invocábamos anteriormente. Sin entrar en mucho detalle en esta función, la misma actualiza la posición en función de la dirección del jugador, decrementando el valor en el eje `x` si se mueve hacia la izquierda o aumentándolo si avanza hacia la derecha. Al llegar a los bordes de la pantalla se invierte la dirección del movimiento y se actualiza la animación. El código de la función `tick` es el siguiente:
``` javascript
/**
 * Updates player position.
 *
 * @param {delta} delta value calculated on stage tick function.
 */
Player.prototype.tick = function(delta) {
  switch (this.direction) {
    case 'down':
      this.y += this.velocity * delta;
      if (this.y > stageHeight - this.height) {
        this.gotoAndPlay(this.direction = 'up');
      }
      break;
    case 'left':
      this.x -= this.velocity * delta;
      if (this.x < 0) {
        this.gotoAndPlay(this.direction = 'right');
      }
      break;
    case 'right':
      this.x += this.velocity * delta;
      if (this.x > stageWidth - this.width) {
        this.gotoAndPlay(this.direction = 'left');
      }
      break;
    case 'up':
      this.y -= this.velocity * delta;
      if (this.y < 0) {
        this.gotoAndPlay(this.direction = 'down');
      }
      break;
  }
}
```

### Código completo
A continuación se puede ver el código completo del fichero:
``` javascript
var stage, stageWidth, stageHeight, loader;

/* 
 * Define players hashmap. Keys will be the token received and
 * values the player
 */
var players = {}
 
$(function() {

  var ws = new WebSocket('ws://156.35.95.69:3001');

  /* We'll receive actions from the server. Process each one! */
  ws.onmessage = function(event) { processAnswer(event.data) };
  
  /* Initialize the game stage */
  initializeStage();
});

function processAnswer(data) {
  data = JSON.parse(data);

  switch(data.action) {
    case 'connect':
      processConnectAction(data.token, data.name);
      break;
    case 'move':
      processMoveAction(data.token, data.direction);
      break;
    case 'say':
      processSayAction(data.token, data.message);
      break;
    case 'stop':
      processStopAction(data.token);
      break;
  }
}

/**
 * Called every time a new player connects to the chat.
 *
 * @param {token} connection token.
 * @param {name} name given by the player.
 */
function processConnectAction(token, name) {
  if (!(token in players)) {
    var player = new Player(name);
    players[token] = player;
    stage.addChild(player);

    var chat = $('#chat');
    $('#chat').append('<p class="client-message">' + name +
            ' has been connected.</p>');
    chat.scrollTop(chat[0].scrollHeight);
  }
}

/**
 * Called on move action. Moves the player in the specified direction.
 *
 * @param {token} connection token.
 * @param {direction} direction to where to move the player.
 */
function processMoveAction(token, direction) {
  if (token in players) { players[token].move(direction); }
}

/**
 * Called on say action. Prints a message on the chat panel.
 *
 * @param {token} connection token.
 * @param {message} message to be printed.
 */
function processSayAction(token, message) {
  if (token in players) {
    var chat = $('#chat');
    chat.append('<p><span>' + players[token].playerName +
            ':</span>' + message + '</p>');
    chat.scrollTop(chat[0].scrollHeight);
  }
}

/**
 * Called when a player request to stop.
 *
 * @param {token} connection token.
 */
function processStopAction(token) {
  if (token in players) { players[token].halt(); }
}

/**
 * Initializes the game stage.
 */
function initializeStage() {
  stage = new createjs.Stage('game-canvas');

  /* Add resize event listener to adjust images size */
  window.addEventListener('resize', resizeStage, false);

  /* Load assets of the game */
  manifest = [
    { src: 'player-bald.png', id: 'player-bald' },
    { src: 'player-beard.png', id: 'player-beard' },
    { src: 'player-young.png', id: 'player-young' }
  ];

  loader = new createjs.LoadQueue(false);
  loader.addEventListener('complete', handleComplete);
  loader.loadManifest(manifest, true, 'assets/');

  resizeStage();
}

/**
 * Called once all the assets are loaded.
 */
function handleComplete() {
  createjs.Ticker.timingMode = createjs.Ticker.RAF;
  createjs.Ticker.addEventListener('tick', tick);
}

/**
 * Resize the stage and save dimmensions for later calculations.
 */
function resizeStage() {
  var canvas = document.getElementById('game-canvas');

  stage.canvas.height = canvas.clientHeight;
  stage.canvas.width = canvas.clientWidth;

  /* Grab canvas with and height for later calculations */
  stageHeight = stage.canvas.height;
  stageWidth = stage.canvas.width;
}

/**
 * Called on each tick. Update player positions here.
 */
function tick(event) {
  var delta = event.delta / 1000;

  /* Call each player tick function */
  for (var playerToken in players) { players[playerToken].tick(delta); }

  stage.update(event);
}

/**
 * Player definition. This object use an Sprite internally and defines
 * some useful variables like player's name and velocity.
 */
var Player = function(name) {
  this.initialize(name);
}

Player.prototype = new createjs.Sprite();
Player.prototype.Sprite_initialize = Player.prototype.initialize;

/**
 * Initializes the player with random image and position.
 */
Player.prototype.initialize = function(name) {

  /* Define player sprite */
  var image = ['player-bald', 'player-beard', 'player-young']
          [Math.floor(Math.random() * 3)]; 
  var spriteSheet = new createjs.SpriteSheet({
    images: [loader.getResult(image)],
    frames: { width: 64, height: 64, regX: 0, regY: 0 },
    animations: {
      down: [0, 2, 'down', 0.2],
      left: [3, 5, 'left', 0.2],
      right: [6, 8, 'right', 0.2],
      up: [9, 11, 'up', 0.2]
    }
  });

  this.constructor(spriteSheet);

  this.playerName = name;
  this.width = 64;
  this.height = 64;
  this.x = Math.floor(Math.random() * (stageWidth - this.width));
  this.y = Math.floor(Math.random() * (stageHeight - this.height - 50));
  this.velocity = 60;
  this.gotoAndStop(['down', 'left', 'right', 'up']
          [Math.floor(Math.random() * 4)]);
  this.direction = '';
}

/**
 * Change the player direction.
 *
 * @param {direction} new player direction.
 */
Player.prototype.move = function(direction) {
  this.direction = direction;
  this.gotoAndPlay(direction);
}

/**
 * Halts the player in the current position. Not use stop as
 * method name. Won't work.
 */
Player.prototype.halt = function() {
  this.stop();
  this.direction = '';
}

/**
 * Updates player position.
 *
 * @param {delta} delta value calculated on stage tick function.
 */
Player.prototype.tick = function(delta) {
  switch (this.direction) {
    case 'down':
      this.y += this.velocity * delta;
      if (this.y > stageHeight - this.height) {
        this.gotoAndPlay(this.direction = 'up');
      }
      break;
    case 'left':
      this.x -= this.velocity * delta;
      if (this.x < 0) {
        this.gotoAndPlay(this.direction = 'right');
      }
      break;
    case 'right':
      this.x += this.velocity * delta;
      if (this.x > stageWidth - this.width) {
        this.gotoAndPlay(this.direction = 'left');
      }
      break;
    case 'up':
      this.y -= this.velocity * delta;
      if (this.y < 0) {
        this.gotoAndPlay(this.direction = 'down');
      }
      break;
  }
}
```