# Simulador didáctico del deterioro de la marraqueta

[Abrir el simulador en GitHub Pages](https://lenzalanoca.github.io/simulador-numerico-deterioro-pan/)

Explora de forma interactiva cómo el ambiente y el almacenamiento influyen en la humedad, el endurecimiento y el crecimiento de moho en la marraqueta. El simulador combina un modelo de cinco ecuaciones diferenciales ordinarias (EDO) con métodos numéricos clásicos para mostrar no solo el resultado, sino también cómo se aproxima.

## Qué puedes explorar

- **Ambiente boliviano:** compara ciudades y ajusta altitud, presión, temperatura y humedad relativa.
- **Almacenamiento:** observa el efecto de la panera, el aire abierto o la bolsa plástica.
- **Evolución del pan:** sigue los cambios de humedad de corteza y miga, retrogradación del almidón y crecimiento fúngico.
- **Métodos numéricos:** compara Euler, Heun (RK2) y Runge–Kutta de cuarto orden (RK4) usando el mismo paso temporal.
- **Referencia y error:** contrasta las aproximaciones con una integración RK4 más fina y revisa una solución analítica de la variable de moho condicionada a la trayectoria de adaptación.
- **Aprendizaje práctico:** explora la gráfica en el tiempo, revisa las iteraciones y exporta los datos a CSV.

## Variables del modelo

El estado del sistema es `y = [a_w,c, a_w,m, S, q, M]`:

| Variable | Significado |
| --- | --- |
| `a_w,c` | Actividad de agua de la corteza |
| `a_w,m` | Actividad de agua de la miga |
| `S` | Avance de la retrogradación del almidón, relacionado con el endurecimiento |
| `q` | Estado de adaptación fisiológica de las esporas |
| `M` | Biomasa fúngica normalizada, mostrada también como porcentaje |

La presión atmosférica depende de la altitud y participa en el intercambio de humedad. La temperatura, la humedad relativa y el tipo de almacenamiento también afectan las condiciones del sistema.

## Ejecutar localmente

Abre [`index.html`](./index.html) en un navegador moderno. No requiere instalación ni compilación. La página carga Tailwind CSS y las fuentes tipográficas desde CDN, por lo que se necesita conexión a internet para conservar el estilo completo.

## Publicación con GitHub Pages

Este repositorio ya está publicado desde la rama `main` y la carpeta `/(root)`. Para publicar una copia del proyecto en otro repositorio:

1. Sube el contenido del repositorio a la rama `main`.
2. En **Settings → Pages**, elige **Deploy from a branch**.
3. Selecciona la rama `main` y la carpeta `/(root)`, y guarda.

Como el sitio es estático y `index.html` está en la raíz, no requiere un proceso de build.

## Alcance educativo

Este proyecto sirve para explorar modelos y métodos numéricos. Sus resultados son simulaciones de un modelo simplificado; no evalúan la inocuidad ni determinan si un alimento real es seguro para consumir.
