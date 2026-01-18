# Primera Página Node.js con Express 🚀

## 📖 Introducción

Este es un proyecto educativo que introduce los conceptos fundamentales del desarrollo web en el lado del servidor usando **Node.js** y **Express**. Aquí aprenderás cómo crear un servidor web, definir rutas, servir archivos estáticos y generar contenido dinámico con plantillas EJS.

---

## 🗂️ Estructura del Proyecto

```
primera-pagina-node/
│
├── app.js              # Archivo principal del servidor
├── package.json        # Configuración del proyecto y dependencias
├── package-lock.json   # Versiones exactas de las dependencias
│
├── public/             # Carpeta de archivos estáticos (HTML, CSS, imágenes)
│   └── index.html      # Página de inicio con menú de navegación
│
└── views/              # Carpeta de plantillas EJS (vistas dinámicas)
    └── saludo.ejs      # Plantilla que muestra un saludo personalizado
```

### ¿Por qué esta estructura?

- **`app.js`**: El "cerebro" del servidor. Aquí se configura todo y se definen las rutas.
- **`public/`**: Todo lo que está aquí es accesible directamente desde el navegador (archivos estáticos).
- **`views/`**: Las plantillas EJS que usamos para generar HTML dinámico en el servidor.

---

## 🚀 Cómo Ejecutar el Proyecto

### 1. Instalar dependencias
```bash
npm install
```

### 2. Iniciar el servidor
```bash
node app.js
```

### 3. Abrir en el navegador
```
http://localhost:3000
```

---

## 🔧 Dependencias del Proyecto

Las dependencias están definidas en `package.json`:

- **express**: Framework web minimalista para Node.js que facilita la creación de servidores
- **ejs**: Motor de plantillas que permite generar HTML dinámico

**Analogía**: Express es como el mostrador de una cafetería (gestiona las peticiones), y EJS es como las tarjetas de precios personalizables (genera contenido dinámico).

---

## 📝 Análisis del Código Principal (app.js)

### 1️⃣ Importaciones y Configuración Básica

```javascript
const express = require("express");
const app = express();
const path = require("path");
const PORT = 3000;
```

**¿Qué hace esto?**
- Importamos Express y creamos una aplicación (nuestro servidor)
- Importamos `path` para manejar rutas de archivos de forma segura
- Definimos que el servidor escuchará en el puerto 3000

---

### 2️⃣ Configuración de Archivos Estáticos

```javascript
app.use(express.static(path.join(__dirname, "public")));
```

**Concepto clave: Archivos Estáticos**

Los archivos estáticos son aquellos que **no cambian** (HTML, CSS, imágenes, JS del cliente). Esta línea le dice a Express: *"Todo lo que esté en la carpeta `public/` puede ser accedido directamente por el navegador"*.

**Ejemplo práctico:**
- Si tienes `public/index.html`, podrás acceder a él en: `http://localhost:3000/index.html`
- Por defecto, Express sirve `index.html` cuando visitas la raíz: `http://localhost:3000/`

---

### 3️⃣ Configuración del Motor de Plantillas EJS

```javascript
app.set("view engine", "ejs");
```

**¿Qué hace esto?**

Le indica a Express que usaremos EJS para renderizar vistas dinámicas. Por defecto, Express busca las plantillas en la carpeta `views/`.

**Nota:** Si quisieras usar otra carpeta (ej: `templates/`), podrías hacerlo así:
```javascript
app.set("views", path.join(__dirname, "templates"));
```

---

## 🛣️ Las Rutas del Proyecto

### Ruta 1: `/saludo` - Vista Dinámica con EJS

```javascript
app.get("/saludo", (req, res) => {
  res.render("saludo", { nombre: "Jonathan" });
});
```

**¿Qué sucede aquí?**

1. Cuando visitas `http://localhost:3000/saludo`
2. Express busca el archivo `views/saludo.ejs`
3. Le pasa un objeto con la variable `nombre: "Jonathan"`
4. EJS procesa la plantilla y reemplaza `<%= nombre %>` con "Jonathan"
5. El servidor devuelve el HTML final generado

**Dentro de `saludo.ejs`:**
```html
<h1>Hola, <%= nombre %></h1>
```

La sintaxis `<%= ... %>` le dice a EJS: *"Aquí inserta el valor de esta variable"*.

**Concepto clave: Renderizado del lado del servidor (SSR)**

El HTML se genera **en el servidor** antes de enviarse al cliente. Esto es diferente a frameworks como React, donde el HTML se genera en el navegador.

---

### Ruta 2: `/suma/:num1/:num2` - Parámetros de Ruta (Path Params)

```javascript
app.get("/suma/:num1/:num2", (req, res) => {
  const num1 = Number(req.params.num1);
  const num2 = Number(req.params.num2);
  res.send(`La suma de ${num1} + ${num2} es ${num1 + num2}`);
});
```

**¿Qué son los parámetros de ruta?**

Los dos puntos `:` indican que esa parte de la URL es **variable**. Por ejemplo:
- `http://localhost:3000/suma/5/3` → `num1=5, num2=3`
- `http://localhost:3000/suma/10/25` → `num1=10, num2=25`

**Paso a paso:**
1. Express captura los valores de la URL
2. Los almacena en `req.params` como strings
3. Los convertimos a números con `Number()`
4. Realizamos la suma y devolvemos el resultado como texto

**Concepto clave: req.params**

`req.params` es un objeto que contiene todos los parámetros de la ruta. Si la URL es `/suma/5/3`, entonces:
```javascript
req.params = { num1: "5", num2: "3" }
```

---

### Ruta 3: `/pares` - Devolver Datos en Formato JSON

```javascript
app.get("/pares", (req, res) => {
  const pares = [];
  for (let i = 1; i <= 10; i++) {
    if (i % 2 === 0) {
      pares.push(i);
    }
  }
  res.json(pares);
});
```

**¿Qué sucede aquí?**

1. Creamos un array vacío `pares`
2. Recorremos los números del 1 al 10
3. Si el número es divisible por 2 (`i % 2 === 0`), lo añadimos al array
4. Devolvemos el array en formato JSON

**Resultado en el navegador:**
```json
[2, 4, 6, 8, 10]
```

**Concepto clave: API JSON**

Esta ruta es como una mini-API. En lugar de devolver HTML, devuelve datos en formato JSON que podrían ser consumidos por:
- Una aplicación frontend (React, Vue, etc.)
- Otra aplicación backend
- Una app móvil

**Diferencia entre `res.send()` y `res.json()`:**
- `res.send()`: Envía texto, HTML o cualquier cosa
- `res.json()`: Convierte automáticamente el dato a JSON y establece el header correcto

---

## 🏠 La Página de Inicio (public/index.html)

```html
<h1>Menú</h1>
<ul>
  <li><a href="/saludo">Saludo</a></li>
  <li><a href="/suma/5/3">Suma de 5 + 3</a></li>
  <li><a href="/pares">Pares</a></li>
</ul>
```

Esta es una página **estática** que sirve como menú de navegación para probar todas las rutas del servidor.

**¿Por qué funciona sin definir una ruta para "/"?**

Porque configuramos `express.static()` apuntando a la carpeta `public/`, y por defecto Express sirve `index.html` cuando visitas la ruta raíz.

---

## 🎯 ¿Qué es el modelo MVC?

El modelo **MVC (Modelo-Vista-Controlador)** es un patrón de arquitectura de software que separa una aplicación en tres componentes principales:

### 📦 **Modelo (Model)**

Es el cerebro de los datos. Se encarga de:

- Gestionar la lógica de negocio
- Interactuar con la base de datos
- Definir las reglas y validaciones de los datos

**Analogía**: Piensa en el modelo como el almacén de una tienda. Aquí se guarda y organiza toda la mercancía (datos), y se llevan las cuentas de lo que hay disponible.

### 🎨 **Vista (View)**

Es lo que el usuario ve. Se encarga de:

- Presentar los datos al usuario
- Generar la interfaz de usuario (HTML, CSS)
- Mostrar información de forma visual

**Analogía**: La vista es el escaparate de la tienda. Es lo que los clientes ven y con lo que interactúan visualmente, pero no contiene los productos reales.

### 🎮 **Controlador (Controller)**

Es el intermediario entre el modelo y la vista. Se encarga de:

- Recibir las peticiones del usuario
- Procesar la lógica de la aplicación
- Solicitar datos al modelo
- Enviar datos a la vista para mostrarlos

**Analogía**: El controlador es como el dependiente de la tienda. Cuando un cliente pide algo (usuario hace una petición), el dependiente va al almacén (modelo) a buscar el producto y lo muestra al cliente en el mostrador (vista).

### 🔄 Flujo de trabajo MVC

```
Usuario → Controlador → Modelo
                ↓         ↓
            Vista ← ─ ─ ─ ┘
                ↓
            Usuario
```

1. El **usuario** interactúa con la **vista** (hace clic en un botón, envía un formulario)
2. El **controlador** recibe la petición y decide qué hacer
3. El **controlador** solicita u modifica datos en el **modelo** si es necesario
4. El **modelo** procesa los datos y los devuelve
5. El **controlador** envía los datos a la **vista**
6. La **vista** presenta los datos al **usuario**

### ✅ Ventajas del MVC

- **Separación de responsabilidades**: Cada componente tiene un propósito específico
- **Mantenibilidad**: Es más fácil encontrar y corregir errores
- **Reutilización**: Los componentes pueden reutilizarse en diferentes partes de la aplicación
- **Trabajo en equipo**: Diferentes desarrolladores pueden trabajar en diferentes componentes simultáneamente

### 🔍 MVC en Este Proyecto

Aunque este proyecto es simple, ya estamos aplicando conceptos de MVC:

- **Modelo**: Aún no tenemos (no usamos base de datos), pero la lógica de calcular la suma o filtrar pares sería parte del modelo
- **Vista**: Los archivos `.ejs` y `.html` son nuestras vistas
- **Controlador**: Las funciones dentro de `app.get()` actúan como controladores

---

## 📄 ¿Qué son los archivos .ejs?

**EJS (Embedded JavaScript)** es un motor de plantillas que nos permite generar HTML de forma dinámica insertando JavaScript dentro del código HTML.

### ¿Por qué usamos EJS?

- **HTML dinámico**: Podemos insertar variables, bucles y condicionales directamente en el HTML
- **Reutilización**: Creamos plantillas que podemos usar múltiples veces con diferentes datos
- **Separación de lógica**: Mantiene la presentación (HTML) separada de la lógica del servidor
- **Sintaxis simple**: Similar a HTML, fácil de aprender

### Sintaxis básica de EJS

```ejs
<!-- Insertar variables (escapa HTML por seguridad) -->
<h1>Hola, <%= nombre %></h1>

<!-- Insertar HTML sin escapar (¡cuidado con XSS!) -->
<div><%- contenidoHTML %></div>

<!-- Ejecutar código JavaScript (no imprime nada) -->
<% if (usuario) { %>
  <p>Bienvenido de nuevo!</p>
<% } %>

<!-- Iterar sobre arrays -->
<ul>
  <% productos.forEach(producto => { %>
    <li><%= producto.nombre %> - $<%= producto.precio %></li>
  <% }) %>
</ul>
```

**Tipos de etiquetas EJS:**
- `<%= ... %>`: Imprime la variable (con escape de HTML)
- `<%- ... %>`: Imprime la variable (sin escape de HTML)
- `<% ... %>`: Ejecuta código pero no imprime nada

**Analogía**: EJS es como una plantilla de correo electrónico donde tienes un formato fijo pero puedes rellenar los espacios en blanco con información personalizada para cada destinatario.

---

## 🎓 Conceptos Clave que Aprendiste

### 1. **Node.js y npm**
Node.js te permite ejecutar JavaScript fuera del navegador. npm es el gestor de paquetes que te permite instalar librerías (como Express).

### 2. **Express Framework**
Un framework minimalista que facilita la creación de servidores web y APIs.

### 3. **Rutas (Routes)**
Las rutas definen qué hacer cuando alguien visita una URL específica. Cada ruta tiene:
- **Método HTTP** (`GET`, `POST`, `PUT`, `DELETE`)
- **Path** (la URL, ej: `/saludo`)
- **Handler** (función que se ejecuta)

### 4. **Request y Response**
- **req (request)**: Objeto que contiene información de la petición (parámetros, headers, body, etc.)
- **res (response)**: Objeto que usamos para enviar la respuesta al cliente

### 5. **Archivos Estáticos vs Dinámicos**
- **Estáticos**: No cambian, se sirven tal cual (HTML, CSS, imágenes)
- **Dinámicos**: Se generan en el servidor según datos o lógica (plantillas EJS)

### 6. **Template Engines (Motores de Plantillas)**
Herramientas como EJS que permiten generar HTML con datos dinámicos.

### 7. **JSON (JavaScript Object Notation)**
Formato estándar para intercambiar datos entre servidor y cliente.

---

## 🧪 Ejercicios Propuestos

Para practicar, intenta:

1. **Nueva ruta**: Crea una ruta `/resta/:num1/:num2` que reste dos números
2. **Nueva vista**: Crea una plantilla EJS que muestre una lista de tareas
3. **Añadir CSS**: Crea un archivo `public/styles.css` y enlázalo en tus páginas
4. **Ruta con query params**: Crea `/buscar?q=texto` usando `req.query`
5. **Array dinámico**: Modifica `/pares` para que acepte un parámetro de hasta qué número buscar

---

## 📚 Recursos Adicionales

- [Documentación de Express](https://expressjs.com/)
- [Documentación de EJS](https://ejs.co/)
- [Guía de Node.js](https://nodejs.org/docs/)

---

## 🎉 ¡Felicidades!

Has creado tu primera aplicación web con Node.js y Express. Ahora entiendes:
- Cómo funciona un servidor web
- La diferencia entre archivos estáticos y dinámicos
- Cómo usar rutas y parámetros
- Qué es el patrón MVC
- Cómo funciona EJS para generar contenido dinámico

Este es solo el comienzo. Los siguientes pasos serían:
- Añadir bases de datos (MongoDB, PostgreSQL)
- Implementar autenticación de usuarios
- Crear APIs REST completas
- Aprender sobre middleware y validación de datos

¡Sigue practicando! 💪
