# Quiz CLI

Quiz CLI es una aplicación educativa interactiva de preguntas de opción múltiple que se ejecuta en una terminal. El usuario elige una categoría, responde preguntas numeradas y recibe una puntuación, comentarios y una revisión de sus respuestas incorrectas. El banco de preguntas incluido abarca fundamentos de JavaScript, Node.js y programación general.

La aplicación separa el contenido (JSON) del flujo de ejecución y utiliza módulos ES de JavaScript y APIs integradas de Node.js. Además de ser un pequeño juego de consola, sirve como ejemplo de `async`/`await`, promesas, lectura de archivos, `readline`, clases, métodos de arreglos y manejo de errores. No es un servidor web ni expone endpoints HTTP: toda la interacción ocurre mediante entrada y salida estándar.

## Tabla de contenidos

- [Características](#características)
- [Requisitos](#requisitos)
- [Instalación](#instalación)
- [Uso](#uso)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Cómo funciona](#cómo-funciona)
- [Preguntas y categorías](#preguntas-y-categorías)
- [Arquitectura y extensibilidad](#arquitectura-y-extensibilidad)
- [Pruebas](#pruebas)
- [Tecnologías y dependencias](#tecnologías-y-dependencias)
- [Licencia](#licencia)

## Características

- Selección interactiva de categoría y cantidad de preguntas.
- Preguntas barajadas aleatoriamente mediante Fisher–Yates.
- Indicador de progreso, puntuación, explicaciones y revisión de respuestas incorrectas.
- Interfaz de terminal con colores ANSI, sin dependencias externas.
- Posibilidad de repetir el cuestionario.

## Requisitos

- Node.js **18.0.0 o superior** (requisito declarado en `package.json`).
- npm, incluido normalmente con Node.js, para ejecutar los scripts del proyecto.
- Una terminal interactiva para responder a las preguntas; se usa `process.stdin` y `process.stdout` mediante `node:readline`.

## Instalación

### Requisitos previos

- Node.js **18.0.0 o superior**.
- npm (incluido normalmente con Node.js).
- Una terminal interactiva compatible con entrada estándar y secuencias ANSI.

### Clonar y preparar

```bash
git clone https://github.com/tpoepam/test-app.git
cd test-app/test-app
```

Comprueba las versiones disponibles (Node.js 18 o posterior es obligatorio):

```bash
node --version
npm --version
```

No hay dependencias npm de terceros ni un archivo `package-lock.json` en el proyecto. La ejecución usa exclusivamente módulos incluidos con Node.js, así que no hace falta ejecutar `npm install`. No hay archivos `.env` ni variables de entorno requeridas. El único archivo de configuración/contenido es `data/questions.json`; las rutas a ese archivo se resuelven respecto a `index.js`, no al directorio desde el que se inicia el proceso.

## Uso

Desde `test-app/test-app`, inicia el programa con:

```bash
npm start
```

El comando ejecuta `node index.js`. También se puede iniciar directamente:

```bash
node index.js
```

Sigue las indicaciones de la terminal para elegir una categoría, escoger el número de preguntas disponibles, responder introduciendo el número de una opción y decidir si quieres volver a jugar. Las preguntas e indicaciones de la interfaz se muestran en inglés. Las respuestas válidas se numeran desde `1`; el programa vuelve a solicitar la entrada si se introduce una opción fuera de rango. La confirmación para repetir acepta respuestas que comiencen por `y` (por ejemplo, `y` o `yes`); cualquier otra respuesta termina la sesión.

Ejemplo del flujo interactivo (las opciones dependen de la categoría elegida):

```text
Choose a category:
  1. JavaScript Basics
  2. Node.js Fundamentals
  3. General Programming

Your choice (enter number): 1
How many questions?
  1. All questions
  2. 3 questions
  3. 5 questions

Your choice (enter number): 2
```

A continuación, el programa solicita que se pulse Enter para continuar y presenta las preguntas una por una. Introduce el número de la opción; una entrada no numérica o fuera del rango vuelve a mostrar la solicitud. Tras cada respuesta se informa si fue correcta, se muestra la respuesta correcta cuando corresponda y se presenta la explicación si existe. Al terminar, muestra la puntuación, la valoración y la revisión de errores, y pregunta si se desea jugar otra vez (`y` para sí). En la confirmación, solo una respuesta cuyo primer carácter sea `y` (sin distinguir mayúsculas) se interpreta como sí; cualquier otra respuesta termina.

No existe una API HTTP, endpoint ni modo no interactivo en la implementación actual. El programa requiere una terminal conectada y una persona que responda a los prompts.

Las categorías y cantidades disponibles actualmente son:

| Categoría | Preguntas |
| --- | ---: |
| JavaScript Basics | 5 |
| Node.js Fundamentals | 5 |
| General Programming | 5 |

La aplicación presenta todas las preguntas de la categoría por defecto y ofrece opciones de 3 o 5 preguntas cuando hay suficientes. Al finalizar muestra el resultado y las respuestas incorrectas para repaso.

## Estructura del proyecto

```text
.
├── README.md
└── test-app/
    └── test-app/
        ├── data/
        │   └── questions.json  # Categorías, preguntas, opciones, respuestas y explicaciones
        ├── src/
        │   ├── colors.js       # Utilidades de formato ANSI para la terminal
        │   ├── input.js        # Interfaz readline y prompts interactivos
        │   └── quiz.js         # Lógica de cuestionario, puntuación y resultados
        ├── index.js            # Punto de entrada y flujo principal de la aplicación
        └── package.json        # Metadatos, scripts, tipo de módulo y versión mínima de Node
```

## Cómo funciona

1. `index.js` resuelve la ruta de `data/questions.json` desde la ubicación del módulo, la lee asíncronamente y analiza el JSON, de modo que la ejecución no depende del directorio actual.
2. El flujo principal permite elegir categoría y cantidad, controla el ciclo del juego y captura errores para mostrarlos antes de terminar con estado de salida no exitoso.
3. `src/input.js` encapsula la interfaz integrada `node:readline` en helpers basados en promesas para selección, confirmación y espera de Enter.
4. `src/quiz.js` implementa la clase `Quiz`, que conserva el estado (índice, puntuación y respuestas), calcula el progreso y procesa una respuesta por pregunta. Baraja una copia de las preguntas usando Fisher–Yates.
5. Al final se calcula el porcentaje, se muestra una valoración según umbrales y se revisan las respuestas incorrectas.
6. `src/colors.js` centraliza estilos mediante secuencias ANSI; no se necesita una biblioteca externa.

### Detalles para ampliaciones

- **Contenido desacoplado:** añade preguntas y categorías en `data/questions.json` sin modificar el flujo del CLI, siempre que respeten el formato esperado.
- **Esquema:** `categories` es un objeto de categorías con `name` y `questions`. Cada pregunta requiere `question`, `options` y `answer`; `explanation` es opcional. `answer` debe ser un índice entero base cero dentro de `options`.
- **Selección:** para las modalidades de 3 o 5 preguntas, el código toma primero un prefijo (`slice`) del arreglo JSON y después baraja ese subconjunto. No selecciona aleatoriamente entre todas las preguntas. El orden de opciones se mantiene.
- **Separación de responsabilidades:** `Quiz` combina estado de negocio con interacción y presentación del terminal. Para probar o reutilizar la lógica fuera del CLI, sería conveniente separar el motor del cuestionario de los efectos de consola/entrada.
- **Validación y pruebas:** el cargador analiza el JSON pero no valida el esquema ni que las categorías/preguntas estén completas. El repositorio no incluye pruebas propias; añadir validación de datos y pruebas unitarias permitiría ampliar el banco con mayor seguridad.

## Preguntas y categorías

El archivo `test-app/test-app/data/questions.json` contiene un objeto `categories`. Cada categoría tiene un nombre y una lista de preguntas; cada pregunta contiene `question`, `options`, `answer` y, opcionalmente, `explanation`. Ejemplo de una entrada válida:

```json
{
  "categories": {
    "mi-categoria": {
      "name": "Mi categoría",
      "questions": [
        {
          "question": "¿Cuál es la respuesta correcta?",
          "options": ["Primera", "Segunda"],
          "answer": 1,
          "explanation": "La segunda opción es la correcta."
        }
      ]
    }
  }
}
```

El campo `answer` es un índice de base cero en `options` (por ejemplo, `0` identifica la primera opción). Para ampliar el cuestionario, añade categorías o preguntas siguiendo esta estructura y conserva índices de respuesta válidos. La aplicación compara ese índice con el índice de la opción seleccionada por el usuario. Al elegir una cantidad menor que el total, la aplicación toma primero esa cantidad inicial de preguntas del arreglo definido en el JSON y después las baraja; por tanto, no selecciona aleatoriamente un subconjunto de todas las preguntas. Las opciones mantienen el orden definido en el JSON.

## Configuración

No se definen variables de entorno ni archivos de configuración adicionales. La selección de categorías, preguntas y explicaciones se administra en `data/questions.json`; los comandos disponibles y el requisito de Node.js se declaran en `package.json`.

## Pruebas

El proyecto declara este script:

```bash
npm test
```

El comando invoca `node --test` desde `test-app/test-app`. El repositorio no incluye actualmente archivos de prueba, por lo que no hay casos propios documentados para validar la lógica del cuestionario.

## Tecnologías y dependencias

- JavaScript con módulos ES (`"type": "module"`).
- Node.js y sus módulos integrados: `node:fs/promises`, `node:path`, `node:url` y `node:readline`.
- No hay dependencias npm de terceros declaradas.
- Scripts npm: `start` (`node index.js`) y `test` (`node --test`).
- `package.json` declara la licencia MIT y Node.js `>=18.0.0`.

## Licencia

El `package.json` declara la licencia **MIT**.
