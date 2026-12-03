# Quiz CLI

Aplicación interactiva de preguntas de opción múltiple para terminal, pensada para practicar conceptos de JavaScript, Node.js y programación general. El proyecto también ilustra conceptos básicos de JavaScript moderno y Node.js, como ES modules, programación asíncrona, operaciones con archivos, entrada por consola y programación orientada a objetos.

## Tabla de contenidos

- [Características](#características)
- [Requisitos](#requisitos)
- [Instalación](#instalación)
- [Uso](#uso)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Cómo funciona](#cómo-funciona)
- [Preguntas y categorías](#preguntas-y-categorías)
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
- Una terminal interactiva para responder a las preguntas.

## Instalación

La aplicación vive en `test-app/test-app/`. Si aún no tienes el repositorio, clónalo y entra en el directorio que contiene `package.json`:

```bash
git clone https://github.com/tpoepam/test-app.git
cd test-app/test-app
```

Comprueba que Node.js cumple el requisito declarado por el paquete:

```bash
node --version
npm --version
```

Se requiere Node.js **18.0.0 o superior**. No hay variables de entorno ni archivos de configuración adicionales. `package.json` no declara dependencias npm de terceros; el programa usa módulos incluidos con Node.js, así que no hace falta instalar paquetes para ejecutar la versión actual. Si se añaden dependencias en el futuro, instálalas desde este directorio con `npm install`.

## Uso

Desde `test-app/test-app`, inicia el programa con:

```bash
npm start
```

El comando ejecuta `node index.js`. También se puede iniciar directamente:

```bash
node index.js
```

Sigue las indicaciones de la terminal para elegir una categoría, escoger el número de preguntas disponibles, responder introduciendo el número de una opción y decidir si quieres volver a jugar. Las preguntas e indicaciones de la interfaz se muestran en inglés. Las respuestas válidas se numeran desde `1`; el programa vuelve a solicitar la entrada si se introduce una opción fuera de rango.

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

A continuación, el programa solicita que se pulse Enter para continuar y presenta las preguntas una por una. Al terminar, muestra la puntuación y pregunta si se desea jugar otra vez. La confirmación acepta cualquier respuesta cuyo primer carácter sea `y` (por ejemplo, `y` o `yes`); cualquier otra respuesta finaliza el programa.

Las categorías y cantidades disponibles actualmente son:

| Categoría | Preguntas |
| --- | ---: |
| JavaScript Basics | 5 |
| Node.js Fundamentals | 5 |
| General Programming | 5 |

La aplicación presenta todas las preguntas de la categoría por defecto y ofrece opciones de 3 o 5 preguntas cuando hay suficientes. Al finalizar muestra el resultado, un mensaje según el porcentaje obtenido y las respuestas incorrectas para repaso. Si se elige una cantidad menor que el total, se toman las primeras N preguntas del arreglo JSON y luego se baraja ese subconjunto; no se elige un subconjunto aleatorio de toda la categoría. Las opciones de respuesta conservan el orden definido en el archivo.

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

1. `index.js` carga `data/questions.json` con `node:fs/promises` y muestra el menú de categorías.
2. `src/input.js` gestiona los prompts de consola con el módulo integrado `node:readline`.
3. `src/quiz.js` crea una instancia de `Quiz`, baraja las preguntas, valida las respuestas seleccionadas y mantiene el progreso y la puntuación.
4. La aplicación muestra el resultado final, las respuestas erróneas y sus respuestas correctas, y pregunta si se desea jugar otra vez.
5. `src/colors.js` aplica estilos mediante secuencias ANSI. No se utiliza ninguna biblioteca de color externa.

## Preguntas y categorías

El archivo `test-app/test-app/data/questions.json` contiene un objeto `categories`. Cada categoría tiene un nombre y una lista de preguntas; cada pregunta contiene `question`, `options`, `answer` y, opcionalmente, `explanation`. El campo `answer` es un índice de base cero en `options` (por ejemplo, `0` identifica la primera opción). La entrada del usuario se presenta como una opción numerada desde 1, y `select()` la convierte al índice base cero para compararla con `answer`. Para ampliar el cuestionario, añade entradas siguiendo esta estructura y conserva índices de respuesta válidos.

Ejemplo del formato de una categoría y una pregunta:

```json
{
  "categories": {
    "sample": {
      "name": "Sample Category",
      "questions": [
        {
          "question": "Which option is correct?",
          "options": ["First", "Second"],
          "answer": 1,
          "explanation": "The second option is correct."
        }
      ]
    }
  }
}
```

La aplicación presupone que el JSON está bien formado, que las categorías tienen preguntas y que cada índice de respuesta es válido; actualmente no valida este esquema antes de iniciar el cuestionario.

## Configuración

No se definen variables de entorno ni archivos de configuración adicionales. La selección de categorías, preguntas y explicaciones se administra en `data/questions.json`; los comandos disponibles y el requisito de Node.js se declaran en `package.json`.

## Pruebas

El proyecto declara este script:

```bash
npm test
```

Ejecuta `node --test` desde `test-app/test-app`. No se encontraron archivos de pruebas en la estructura disponible, así que el repositorio no documenta actualmente casos de prueba propios.

## Detalles técnicos y extensibilidad

- **Flujo de aplicación:** `index.js` calcula la ruta a las preguntas relativa al módulo (compatible con ES modules), carga el JSON de forma asíncrona y administra la selección de categoría, el número de preguntas y el ciclo de repetición. Los errores de carga o ejecución se muestran en la terminal y hacen que el proceso termine con código de error.
- **Entrada desacoplada:** `src/input.js` adapta `node:readline` a promesas y ofrece helpers reutilizables para selección, confirmación y pausa. La selección repite la pregunta hasta recibir un número dentro del rango.
- **Lógica de dominio:** la clase `Quiz` en `src/quiz.js` mantiene estado de la ronda, respuestas, puntuación y progreso. Baraja una copia de las preguntas con Fisher–Yates, por lo que no muta el arreglo original.
- **Presentación:** `src/colors.js` implementa estilos con secuencias ANSI y no requiere una biblioteca de colores externa.
- **Puntos de extensión:** añade contenido en `data/questions.json`; modifica el flujo o las cantidades disponibles en `index.js`; cambia puntuación, orden o resultados en `src/quiz.js`; y adapta la interacción o el formato en `src/input.js` y `src/colors.js`. Para uso más robusto, una mejora importante sería validar el esquema y los datos antes de mostrar los menús.

## Tecnologías y dependencias

- JavaScript con módulos ES (`"type": "module"`).
- Node.js y sus módulos integrados: `node:fs/promises`, `node:path`, `node:url` y `node:readline`.
- No hay dependencias npm de terceros declaradas.
- Scripts npm: `start` y `test`.

## Licencia

El `package.json` declara la licencia **MIT**.
