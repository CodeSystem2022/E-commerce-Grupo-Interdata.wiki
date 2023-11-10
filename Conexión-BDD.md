### Iniciar servidor y configurar middlewares

En este bloque de código, se realiza la configuración del servidor y los middlewares que se utilizarán en la aplicación:

```javascript
// Solución para __dirname
const __dirname = path.dirname(fileURLToPath(import.meta.url));

// Servidor
const app = express();
app.set("port", 4000);
app.listen(app.get("port"));
console.log("Servidor corriendo en puerto", app.get("port"));

// Configuración
app.use(express.static(__dirname + "/public"));

// Middlewares
app.use(cors({
  origin: ["http://127.0.0.1:5501", "http://127.0.0.1:5500"]
}));
app.use(morgan("dev"));
app.use(express.json());
```

#### Solución para `__dirname`

Para poder utilizar la variable `__dirname` , es necesario solucionar un problema causado por los módulos ESM (ECMAScript Module) de Node.js. En este caso, se utiliza la función `fileURLToPath()` para obtener la ruta del archivo actual y la función `path.dirname()` para obtener la carpeta del archivo actual. Finalmente, se define la constante `__dirname` con la ruta a la carpeta actual del archivo.

#### Iniciar servidor

Se crea una instancia de la aplicación de Express y se configura para escuchar en el puerto 4000. Luego, se muestra un mensaje en la consola para indicar que el servidor está en funcionamiento.

#### Configuración

Se configura la carpeta `public` como carpeta estática para los archivos de la aplicación. Esto significa que los archivos almacenados en esta carpeta pueden ser accedidos de manera directa a través de una URL.

#### Middlewares

Se configuran los middlewares que se utilizarán en la aplicación:

- Se utiliza el middleware `cors` para permitir solicitudes cross-origin (CORS) desde las URL `http://127.0.0.1:5501` y `http://127.0.0.1:5500`.
- Se utiliza el middleware `morgan` para registrar las solicitudes y respuestas en la consola.
- Se utiliza el middleware `express.json()` para analizar el cuerpo de las solicitudes y convertirlo en objetos JSON.

### Rutas

En este bloque de código, se definen las rutas de la aplicación:

```javascript
// Rutas
app.get("/", (req, res) => res.sendFile(__dirname + "/pages/login.html"));

app.get("/register", (req, res) => res.sendFile(__dirname + "/pages/register.html"));

app.get("/productos", async (req, res) => {
  // Obtener una conexión a la base de datos
  const connection = await database.getConnection();

  // Ejecutar la consulta
  const result = await connection.query("SELECT * FROM producto");

  // Devolver el resultado como respuesta en formato JSON
  res.json(result);
});

app.post("/carrito/comprar", async (req, res) => {
  if (req.body && req.body.length > 0) {
    return res.sendStatus(200);
  }

  res.sendStatus(400);
});
```

Se define cada ruta con un método de Express (`get`, `post`, `put`, `delete`, etc.), que indica el método HTTP que se utilizará para acceder a la ruta (en este caso, `get` y `post`). Además, se especifica la URL de la ruta y se define un controlador de ruta que se ejecutará cuando se acceda a la ruta.

#### Controladores de ruta

Los controladores de ruta son funciones que se ejecutan cuando se accede a una ruta específica. En este caso, se utilizan funciones anónimas para cada controlador de ruta. 

- La función que se ejecuta en la ruta raíz (`/`) envía el archivo HTML de la página de inicio de sesión al cliente.
- La función que se ejecuta en la ruta `/register` envía el archivo HTML de la página de registro al cliente.
- La función que se ejecuta en la ruta `/productos` realiza una consulta a la base de datos para obtener todos los productos en la tabla `producto`. Luego, devuelve la respuesta JSON al cliente con el resultado de la consulta.
- La función que se ejecuta en la ruta `/carrito/comprar` verifica si hay datos en el cuerpo de la solicitud. Si hay datos, devuelve un código de estado 200 (OK); de lo contrario, devuelve un código de estado 400 (Bad Request).
