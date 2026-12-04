# Contenido íntegro del repositorio

No se incluyen `codigo/backend.py`, `codigo/main.py` ni `img/*.png` (se copian tal cual / se generan con el script).

## `.github/workflows/publish.yml`

`````yaml
name: Publicar sitio Quarto en GitHub Pages

on:
  push:
    branches: [main]
  workflow_dispatch:

# Permisos mínimos para desplegar en GitHub Pages con Actions
permissions:
  contents: read
  pages: write
  id-token: write

# Una sola publicación a la vez; la más reciente cancela a las pendientes
concurrency:
  group: pages
  cancel-in-progress: true

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Clonar el repositorio
        uses: actions/checkout@v7

      - name: Configurar Python
        uses: actions/setup-python@v7
        with:
          python-version: "3.12"
          cache: pip

      - name: Instalar dependencias de los diagramas
        run: pip install -r requirements.txt

      - name: Generar diagramas
        run: python scripts/generar_diagramas.py

      - name: Apuntar los enlaces al repositorio real
        run: |
          find . -type f \( -name "*.qmd" -o -name "_quarto.yml" \) -not -path "./.git/*" \
            -exec sed -i "s#TU-USUARIO/proyecto-grafos#${GITHUB_REPOSITORY}#g" {} +

      - name: Instalar Quarto
        uses: quarto-dev/quarto-actions/setup@v2

      - name: Renderizar el sitio
        run: quarto render

      - name: Subir el sitio como artefacto de Pages
        uses: actions/upload-pages-artifact@v5
        with:
          path: _site

  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - name: Desplegar en GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4

`````

## `_quarto.yml`

`````yaml
project:
  type: website
  output-dir: _site
  render:
    - index.qmd
    - teoria/*.qmd
    - implementacion/*.qmd
  resources:
    - codigo/*.py

website:
  title: "Euler y Dijkstra con Pygame"
  description: "Teoría, implementación y notas técnicas de un proyecto de grafos en Python."
  # TU-USUARIO/proyecto-grafos se reemplaza automáticamente en GitHub Actions
  # (ver .github/workflows/publish.yml). Para uso local, ver README.md.
  repo-url: https://github.com/TU-USUARIO/proyecto-grafos
  repo-branch: main
  repo-actions: [source, issue]
  search: true
  navbar:
    background: primary
    left:
      - text: "Inicio"
        href: index.qmd
      - text: "Teoría"
        menu:
          - text: "Grafos y representación"
            href: teoria/grafos.qmd
          - text: "Algoritmo de Dijkstra"
            href: teoria/dijkstra.qmd
          - text: "Caminos y circuitos eulerianos"
            href: teoria/euler.qmd
      - text: "Implementación"
        menu:
          - text: "Arquitectura (main.py y backend.py)"
            href: implementacion/arquitectura.qmd
          - text: "Notas técnicas y errores conocidos"
            href: implementacion/limitaciones.qmd
    right:
      - icon: github
        href: https://github.com/TU-USUARIO/proyecto-grafos
        aria-label: "Repositorio en GitHub"
  page-footer:
    center: "Proyecto de gráficas · Sitio generado con Quarto"

format:
  html:
    lang: es
    theme:
      light: cosmo
      dark: darkly
    css: styles.css
    toc: true
    toc-title: "En esta página"
    toc-depth: 3
    code-copy: true
    code-overflow: wrap
    fig-align: center
    smooth-scroll: true
    link-external-newwindow: true

`````

## `styles.css`

`````css
/* Estilos mínimos del sitio */

/* Las figuras generadas tienen fondo blanco: se enmarcan para que
   también se vean bien con el tema oscuro. */
figure img,
.quarto-figure img {
  background: #ffffff;
  border: 1px solid rgba(128, 128, 128, 0.35);
  border-radius: 6px;
  padding: 4px;
}

figcaption,
.figure-caption {
  font-size: 0.92rem;
}

/* Etiqueta de archivo sobre los bloques de código */
div.sourceCode {
  border-radius: 6px;
}

/* Tablas compactas */
table {
  font-size: 0.95rem;
}

/* Bloque final de cada página */
h2#relación-con-el-código {
  margin-top: 2.5rem;
}

`````

## `requirements.txt`

`````text
# Dependencias para generar los diagramas (scripts/generar_diagramas.py).
# El sitio en sí no ejecuta Python al renderizar: los bloques de código se muestran, no se ejecutan.
matplotlib>=3.8,<4

`````

## `.gitignore`

`````text
# Quarto
_site/
.quarto/
/.quarto/
*_files/

# Python
__pycache__/
*.pyc
.venv/
venv/

# Sistema
.DS_Store
Thumbs.db

`````

## `README.md`

`````markdown
# Euler y Dijkstra con Pygame · sitio Quarto

Sitio de documentación (Quarto + GitHub Pages) de un proyecto en Python que dibuja gráficas con Pygame y calcula **caminos eulerianos** (tipo Fleury) y **rutas más cortas** (Dijkstra).

`codigo/backend.py` y `codigo/main.py` se incluyen **tal cual** para consulta; el sitio nunca los modifica.

## Estructura

```
proyecto-grafos/
├── .github/workflows/publish.yml   # genera diagramas, renderiza y despliega
├── _quarto.yml                     # configuración del sitio
├── styles.css
├── requirements.txt                # solo matplotlib (para los diagramas)
├── index.qmd
├── teoria/        grafos.qmd · dijkstra.qmd · euler.qmd
├── implementacion/ arquitectura.qmd · limitaciones.qmd
├── codigo/        backend.py · main.py
├── scripts/       generar_diagramas.py · verificar_limitaciones.py
└── img/                            # diagramas generados (reproducibles)
```

## Requisitos

- Python 3.10 o superior
- [Quarto](https://quarto.org/docs/get-started/) 1.4 o superior
- Para ejecutar el juego: `pip install pygame`

## Clonar y previsualizar

```bash
git clone https://github.com/TU-USUARIO/proyecto-grafos.git
cd proyecto-grafos
python -m venv .venv && source .venv/bin/activate   # en Windows: .venv\Scripts\activate
pip install -r requirements.txt
python scripts/generar_diagramas.py                 # regenera img/ (opcional: ya viene incluida)
quarto preview                                      # abre el sitio en el navegador
```

Los enlaces «Relación con el código» usan el marcador `TU-USUARIO/proyecto-grafos`. En GitHub Actions se reemplazan solos por tu repositorio. Para verlos bien en local:

```bash
grep -rl "TU-USUARIO/proyecto-grafos" --include="*.qmd" --include="_quarto.yml" . \
  | xargs sed -i "s#TU-USUARIO/proyecto-grafos#TU_USUARIO_REAL/NOMBRE_REPO#g"
```

## Reproducibilidad

- `scripts/generar_diagramas.py` usa posiciones fijas y ninguna aleatoriedad. Importa `codigo/backend.py`, obtiene de él las rutas y recorridos, y los valida con `assert` antes de dibujar.
- `scripts/verificar_limitaciones.py` reproduce los errores descritos en la página de notas técnicas.
- Las imágenes `captura_*.png` son **marcadores «Captura pendiente»**. Sustitúyelos por capturas reales con el mismo nombre.

## Ejecutar el juego

```bash
pip install pygame
cd codigo
python main.py
```

## Despliegue

1. En GitHub: **Settings → Pages → Build and deployment → Source: GitHub Actions**.
2. Haz `push` a `main`. El workflow publica el sitio en `https://TU-USUARIO.github.io/NOMBRE_REPO/`.
3. Cada nuevo `push` a `main` vuelve a desplegar.

`````

## `index.qmd`

`````markdown
---
title: "Euler y Dijkstra con Pygame"
subtitle: "Un proyecto de teoría de gráficas, explicado desde su propio código"
description: "Documentación de un proyecto en Python que dibuja gráficas con Pygame y calcula rutas más cortas y recorridos eulerianos."
---

## ¿De qué trata el proyecto?

Este sitio documenta una aplicación de escritorio escrita en Python. Con el ratón se dibuja una gráfica sobre una ventana de 800×600 píxeles y, al terminar, el programa resuelve dos problemas clásicos de la teoría de gráficas:

1. **Camino o circuito euleriano:** recorrer todas las aristas exactamente una vez, con un algoritmo de tipo Fleury.
2. **Ruta más corta** entre dos vértices, con el algoritmo de Dijkstra. El peso de cada arista es su longitud en píxeles.

El código se divide en dos archivos con responsabilidades distintas: `main.py` contiene la interfaz con Pygame y `backend.py` contiene la gráfica y los algoritmos, sin ninguna dependencia gráfica. Cada página del sitio explica primero la **teoría** y después muestra cómo aparece en el **código real**.

![Los dos archivos del proyecto y la información que intercambian.](img/arquitectura.png){#fig-arquitectura fig-alt="Diagrama de bloques: el usuario envía eventos a main.py, que dibuja en la ventana y llama a backend.py. El backend contiene el estado de la gráfica, Dijkstra y el algoritmo euleriano."}

## Cómo se usa

| Acción | Efecto |
|---|---|
| Clic izquierdo en un espacio vacío | Crea un vértice y lo une con el vértice actual |
| Clic izquierdo sobre un vértice | Une el vértice actual con ese vértice |
| Clic derecho sobre un vértice | Lo convierte en el vértice actual |
| `ENTER` | Termina el dibujo (mínimo 2 vértices) y abre el menú |
| `1` o `2` | Camino euleriano o ruta más corta |
| `R` / `T` | Otra ruta / otro recorrido euleriano |
| `ENTER` tras un resultado | Empieza una gráfica nueva |

![Marcador de posición: sustituir por una captura real del modo dibujo.](img/captura_dibujo.png){#fig-captura-dibujo fig-alt="Recuadro gris con la leyenda Captura pendiente."}

::: {.callout-note}
## Cómo se genera este sitio
Todos los diagramas de gráficas salen de `scripts/generar_diagramas.py`, que usa tu `backend.py` sin modificarlo y valida los resultados antes de dibujarlos. Los recuadros que dicen «Captura pendiente» son marcadores de posición, no capturas reales.
:::

## La estructura de datos central

Toda la gráfica vive en tres estructuras globales de `backend.py`. Entenderlas basta para seguir el resto del sitio:

```{.python filename="codigo/backend.py · líneas 5–10"}
# Diccionario de vértices: {id: (x, y)}
vertices = {}
# Lista de aristas: [(u, v), (u2, v2), ...]
edges = []
# Diccionario de grados de cada vértice: {id: grado}
degrees = {}
```

## Mapa del sitio

- **Teoría:** [grafos y representación](teoria/grafos.qmd), [algoritmo de Dijkstra](teoria/dijkstra.qmd) y [caminos y circuitos eulerianos](teoria/euler.qmd).
- **Implementación:** [arquitectura de `main.py` y `backend.py`](implementacion/arquitectura.qmd) y [notas técnicas y errores conocidos](implementacion/limitaciones.qmd).

::: {.callout-tip}
## Cómo leerlo
Si vienes de la teoría, empieza por *Grafos y representación*. Si solo te interesa el código, ve directo a *Arquitectura*.
:::

## Relación con el código

- Estado de la gráfica: [`backend.py`, líneas 5–10](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/backend.py#L5-L10).
- Reinicio del estado: [`default_settings` en `backend.py`](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/backend.py#L12-L24) y [`default_settings` en `main.py`](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/main.py#L139-L184).
- Bucle principal de la interfaz: [`main.py`, líneas 252–642](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/main.py#L252-L642).

`````

## `teoria/grafos.qmd`

`````markdown
---
title: "Grafos y su representación"
subtitle: "Definiciones, grado, conexidad y cómo las guarda el proyecto"
description: "Conceptos básicos de teoría de gráficas y la representación elegida en backend.py."
---

## Definiciones básicas

Una **gráfica no dirigida** es un par $G = (V, E)$: un conjunto finito de vértices $V$ y un conjunto de aristas $E$, donde cada arista es un par no ordenado $\{u, v\}$. El **grado** $d(v)$ es el número de aristas que inciden en $v$. La gráfica es **conexa** si entre cualesquiera dos vértices existe un camino.

Un resultado básico es el **lema del apretón de manos**:

$$\sum_{v \in V} d(v) = 2\,|E|$$

Cada arista suma uno al grado de sus dos extremos. De aquí se sigue que el número de vértices de grado impar siempre es par, hecho que será clave en la página sobre [caminos eulerianos](euler.qmd).

En el proyecto los vértices son enteros (1, 2, 3…) con coordenadas de pantalla y las aristas son pares `(u, v)`. Como la gráfica no es dirigida, `(1, 2)` y `(2, 1)` son la misma arista.

## Tres formas de representarla

- **Lista de aristas:** una lista de pares. Es la más simple y la que usa el proyecto.
- **Matriz de adyacencia:** una matriz $V \times V$ con 1 en la posición $(i, j)$ si existe la arista.
- **Lista de adyacencia:** para cada vértice, la lista de sus vecinos.

![Una misma gráfica como dibujo, como lista de aristas (la del proyecto) y como matriz de adyacencia.](../img/grafo_representaciones.png){#fig-representaciones fig-alt="A la izquierda, una gráfica de cinco vértices con los vértices 3 y 4 de grado impar. A la derecha, su matriz de adyacencia simétrica de 5 por 5."}

La lista de aristas encaja bien con la interfaz, porque cada clic agrega una arista al final. Su costo es que averiguar los vecinos de un vértice obliga a recorrer **todas** las aristas, como se ve en la tabla del final.

## Pesos: distancia euclidiana

Dijkstra necesita pesos. El proyecto usa la longitud del segmento dibujado, en píxeles:

$$w(u, v) = \sqrt{(x_u - x_v)^2 + (y_u - y_v)^2}$$

El resultado se redondea a dos decimales. Como una raíz cuadrada nunca es negativa, **todos los pesos son no negativos**, la condición que exige Dijkstra.

```{.python filename="codigo/backend.py · add_edge y calculate_edges_weight (extractos)"}
def add_edge(edge):
    if edge in edges:
        return
    redge = (edge[1],edge[0]) # Checa si la misma arista no existe ya pero invertida
    if redge in edges:
        return
    edges.append(edge)

# dentro de calculate_edges_weight, por cada arista (v1, v2):
distance = round(math.sqrt((vertices[v1][0]-vertices[v2][0])**2 + (vertices[v1][1]-vertices[v2][1])**2),2)
```

::: {.callout-tip}
## Evitar aristas duplicadas
`add_edge` descarta `(v, u)` si ya existe `(u, v)`. Sin esa revisión el grado de los vértices se contaría doble y fallaría la prueba de paridad del algoritmo euleriano.
:::

::: {.callout-warning}
## Bucles
`add_edge` no rechaza bucles: `add_edge((1, 1))` se acepta. La interfaz sí lo evita, porque `main.py` ignora el clic cuando el vértice clicado es el vértice actual.
:::

## Complejidades

| Representación | Espacio | ¿Existe la arista $(u,v)$? | Vecinos de $v$ |
|---|---|---|---|
| Lista de aristas (la del proyecto) | $O(E)$ | $O(E)$ | $O(E)$ |
| Matriz de adyacencia | $O(V^2)$ | $O(1)$ | $O(V)$ |
| Lista de adyacencia | $O(V+E)$ | $O(d(u))$ | $O(d(v))$ |

: Complejidades según la representación. En el proyecto, `add_edge`, `get_adyacent_edges`, `degree` y `calculate_edges_weight` cuestan $O(E)$, y `add_vertex` cuesta $O(1)$. {#tbl-grafos}

## Relación con el código

- Almacenamiento: [`vertices`, `edges` y `degrees`](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/backend.py#L5-L10).
- Alta de vértices y aristas: [`add_vertex`](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/backend.py#L26-L38) y [`add_edge`](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/backend.py#L40-L59).
- Pesos euclidianos: [`calculate_edges_weight`](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/backend.py#L61-L89).
- Vecinos y grado: [`get_adyacent_edges`](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/backend.py#L103-L123) y [`degree`](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/backend.py#L391-L412).
- Creación desde la interfaz: [clic izquierdo en `main.py`](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/main.py#L473-L576).

`````

## `teoria/dijkstra.qmd`

`````markdown
---
title: "Algoritmo de Dijkstra"
subtitle: "Rutas más cortas con etiquetas temporales y permanentes"
description: "Teoría del algoritmo de Dijkstra, un ejemplo paso a paso y su implementación en backend.py."
---

## El problema

Dada una gráfica con pesos $w(e) \ge 0$ y un vértice origen $s$, se busca la distancia mínima de $s$ a los demás vértices y un camino que la logre. En el proyecto, $s$ y el destino $t$ se eligen con dos clics o al azar con la tecla `R`.

## La idea: etiquetas temporales y permanentes

Cada vértice recibe una etiqueta con la mejor distancia conocida desde $s$. Las etiquetas son **temporales** mientras puedan mejorar y se vuelven **permanentes** cuando ya son definitivas.

1. Fijar $d(s) = 0$ como permanente.
2. Para el vértice $u$ recién fijado y cada vecino $v$ no permanente, calcular $d(u) + w(u,v)$. Si mejora la etiqueta temporal de $v$, actualizarla y recordar a $u$ como **predecesor** de $v$.
3. Entre todas las etiquetas temporales, volver permanente la menor.
4. Repetir desde el paso 2 hasta fijar todos los vértices.

La ruta hacia $t$ se reconstruye al revés: se parte de $t$ y se sigue la cadena de predecesores hasta llegar a $s$.

**¿Por qué funciona?** Cuando un vértice se vuelve permanente, su etiqueta es la mínima entre todas las temporales. Cualquier otro camino hacia él tendría que pasar por un vértice temporal, cuya etiqueta ya es mayor o igual, y como los pesos no son negativos no puede volverse más barato después.

![Cuatro momentos del algoritmo sobre una gráfica de siete vértices. Los números bajo cada vértice son sus etiquetas.](../img/dijkstra_pasos.png){#fig-dijkstra-pasos fig-alt="Cuatro paneles con la evolución de las etiquetas de Dijkstra: vértices permanentes en azul, temporales en naranja y no alcanzados con infinito."}

En el tercer panel ocurre una **relajación**: al fijarse el vértice 5, la etiqueta temporal del 7 baja de 816.6 (camino por el 4) a 807.7 (camino por el 5).

![Resultado final: la ruta más corta de 1 a 7 en azul grueso, con los pesos de las aristas.](../img/dijkstra_ruta.png){#fig-dijkstra-ruta fig-alt="La gráfica con la ruta 1, 3, 5, 7 resaltada y la longitud total de 807.7 píxeles."}

::: {.callout-warning}
## Dijkstra requiere pesos no negativos
Con una arista negativa, un vértice ya fijado podría mejorar después y el algoritmo no lo revisaría. Aquí no hay problema, pues los pesos son distancias euclidianas.
:::

## La implementación del proyecto

El núcleo está en `dijkstra_algorithm`. Los diccionarios `temporal_values` y `permanent_values` son las dos clases de etiquetas, y `previous_node` guarda los predecesores:

```{.python filename="codigo/backend.py · dijkstra_algorithm (extracto, sin print ni comentarios)"}
    while len(permanent_values) < len(vertices):
        adyacent = get_adyacent_edges(start)
        new_temp_values = closest_vertices(start, adyacent,weights_dic, permanent_values)
        for vertex_data in new_temp_values:
            vertex = vertex_data[0]
            vertex_weight = vertex_data[1]
            if vertex in permanent_values:
                continue
            if vertex in temporal_values:
                if temporal_values[vertex]> vertex_weight:
                    temporal_values[vertex] = vertex_weight
                    previous_node[vertex] = start
            else:
                temporal_values[vertex] = vertex_weight
                previous_node[vertex] = start
        closest = closest_from_temporal(temporal_values)
        permanent_values[closest[0]] = closest[1]
        del temporal_values[closest[0]]
        start = closest[0]
```

::: {.callout-note}
## Dos detalles
El bucle termina cuando **todos** los vértices son permanentes, no cuando se fija el destino. Y la ruta se devuelve como lista de aristas `(vértice, predecesor)`, del destino al origen.
:::

## Complejidades

| Variante | Complejidad |
|---|---|
| Arreglo o lista para buscar el mínimo | $O(V^2)$ |
| Montículo binario | $O((V+E)\log V)$ |
| Montículo de Fibonacci | $O(E + V\log V)$ |
| **Este proyecto** (estimación) | $O(V\cdot E + V^2\log V)$ |

: Dijkstra en teoría y en el proyecto. En el código hay $V-1$ iteraciones; cada una recorre todas las aristas en `get_adyacent_edges` ($O(E)$) y ordena las etiquetas temporales en `closest_from_temporal` ($O(V\log V)$). {#tbl-dijkstra}

## Relación con el código

- Pesos de las aristas: [`calculate_edges_weight`](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/backend.py#L61-L89).
- Vecinos de un vértice: [`get_adyacent_edges`](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/backend.py#L103-L123).
- Etiquetas temporales de los vecinos: [`closest_vertices`](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/backend.py#L125-L170).
- Elegir el mínimo temporal: [`closest_from_temporal`](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/backend.py#L172-L195).
- Algoritmo completo: [`dijkstra_algorithm`](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/backend.py#L197-L321); bucle principal en la [línea 228](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/backend.py#L228) y reconstrucción de la ruta desde la [línea 303](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/backend.py#L303).
- Uso desde la interfaz: [tecla `R` y selección con clics en `main.py`](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/main.py#L384-L440).

`````

## `teoria/euler.qmd`

`````markdown
---
title: "Caminos y circuitos eulerianos"
subtitle: "El teorema de Euler y el algoritmo de tipo Fleury del proyecto"
description: "Cuándo una gráfica admite un recorrido que usa cada arista una sola vez y cómo lo construye backend.py."
---

## De Königsberg a la teoría de gráficas

En 1736 Euler estudió si era posible cruzar los siete puentes de Königsberg exactamente una vez cada uno. Su respuesta negativa es considerada el origen de la teoría de gráficas. Hoy se formula así: un **camino euleriano** recorre cada arista exactamente una vez; si además termina donde empezó, es un **circuito euleriano**.

## El teorema

Sea $G$ una gráfica **conexa**.

- $G$ tiene un **circuito** euleriano si y solo si **todos** sus vértices tienen grado par.
- $G$ tiene un **camino** euleriano no cerrado si y solo si tiene **exactamente dos** vértices de grado impar. El camino empieza en uno de ellos y termina en el otro.
- En cualquier otro caso no hay recorrido euleriano. Por el lema del apretón de manos, el número de vértices impares siempre es par (0, 2, 4…), así que el caso «no euleriano» significa cuatro o más.

![Las tres posibilidades. Los vértices rosas son los de grado impar.](../img/euler_clasificacion.png){#fig-euler-clasificacion fig-alt="Tres gráficas: el corbatín con todos los grados pares, el sobre con dos vértices impares y K4 con cuatro vértices impares."}

Los títulos de la figura son la respuesta real de `is_eulerian` sobre cada gráfica.

## Cómo construir el recorrido: Fleury

Fleury avanza arista por arista con una regla de prudencia: **no cruzar un puente de la gráfica restante, salvo que no haya otra opción**. Un puente es una arista cuya eliminación desconecta lo que queda por recorrer; cruzarlo dejaría aristas sin visitar al otro lado.

El proyecto implementa la idea en `eulerian_circut`. Empieza en el primer vértice de la primera arista (circuito) o en un vértice impar (camino) y, en cada paso, prueba cada arista adyacente: si al quitarla la gráfica sigue conexa, o si es la única que sale del vértice actual, la recorre.

```{.python filename="codigo/backend.py · eulerian_circut (extracto, sin print ni comentarios)"}
            new_edges = copy.deepcopy(temporal_edges)
            new_edges.remove(edge)
            connected = is_connected(new_edges, temporal_vertices)
            deg = degree(start_vertex, temporal_edges)
            if connected or deg ==1 :
                if deg == 1:
                    temporal_vertices.pop(start_vertex)
                temporal_edges.remove(edge)
                deleted.append(edge)
```

![Los recorridos que devuelve el backend. Los números indican el orden; en verde el inicio y en rojo el final del camino.](../img/euler_recorridos.png){#fig-euler-recorridos fig-alt="A la izquierda un circuito euleriano numerado del 1 al 6 sobre el corbatín. A la derecha un camino euleriano numerado del 1 al 8 sobre el sobre, de 3 a 4."}

::: {.callout-warning}
## `is_eulerian` revisa solo la paridad
La función cuenta grados pares e impares, pero no comprueba que la gráfica sea conexa. Dos triángulos separados pasan la prueba y el algoritmo devuelve una lista vacía. La interfaz no lo sufre, porque cada vértice nuevo se une al vértice actual. Los detalles están en las [notas técnicas](../implementacion/limitaciones.qmd).
:::

::: {.callout-tip}
## Qué puedes comprobar
Un recorrido válido usa todas las aristas una vez y cada arista empieza donde terminó la anterior. `scripts/generar_diagramas.py` verifica estas propiedades con `assert` antes de dibujar la figura.
:::

## Complejidades

| Tarea | Complejidad |
|---|---|
| Comprobar la paridad de los grados (`is_eulerian`) | $O(V+E)$ |
| Hierholzer, el algoritmo lineal clásico | $O(E)$ |
| Fleury con conexidad en $O(E)$ | $O(E^2)$ |
| **Este proyecto**, `eulerian_circut` (estimación) | $O(V\cdot E^2)$ |

: Complejidades de los algoritmos eulerianos. En el proyecto cada paso copia la lista de aristas y ejecuta `is_connected`, que cuesta $O(V\cdot E)$ por usar listas de aristas. Se prueban a lo sumo dos aristas candidatas por paso, y hay $E$ pasos. {#tbl-euler}

## Relación con el código

- Clasificación 1, 2 o 0: [`is_eulerian`](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/backend.py#L326-L363).
- Conexidad: [`is_connected`](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/backend.py#L414-L459) y su recorrido recursivo [`trayectoria`](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/backend.py#L462-L498).
- Grado dentro de la gráfica restante: [`degree`](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/backend.py#L391-L412).
- Algoritmo de tipo Fleury: [`eulerian_circut`](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/backend.py#L521-L615), con la decisión «conexa o grado 1» en la [línea 593](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/backend.py#L593).
- Función de conveniencia: [`find_eulerian_path`](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/backend.py#L618-L636).
- Animación en pantalla: [`dibujar_camino_euleriano`](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/main.py#L214-L248).

`````

## `implementacion/arquitectura.qmd`

`````markdown
---
title: "Arquitectura: main.py y backend.py"
subtitle: "Cómo se reparten el trabajo la interfaz y los algoritmos"
description: "Estado global, modos de la interfaz, detección de clics y flujo del bucle principal."
---

## Dos archivos, dos responsabilidades

`backend.py` no sabe nada de Pygame: guarda la gráfica (`vertices`, `edges`, `degrees`) y expone funciones como `add_vertex`, `add_edge`, `dijkstra_algorithm` o `find_eulerian_path`. `main.py` se ocupa de todo lo visual y de las entradas del usuario, y llama al backend cuando hace falta. Esta separación permite probar los algoritmos sin abrir ninguna ventana, justo lo que hace `scripts/generar_diagramas.py`.

Hay una consecuencia importante: la gráfica existe **dos veces**. `main.py` guarda en su propio diccionario `vertices` las posiciones para dibujar y detectar clics, mientras que el backend guarda las mismas posiciones para calcular pesos. Ambos se reinician juntos con `default_settings()` y `backend.default_settings()`.

## Banderas de modo

La interfaz no usa una variable de estado única, sino varias banderas booleanas:

| Bandera | Cuando es verdadera |
|---|---|
| `drawing` | El usuario dibuja la gráfica |
| `menu` | Se muestra el menú de opciones 1 y 2 |
| `pesos` | Se esperan los dos vértices para Dijkstra |
| `euleriano` | Se pidió el recorrido euleriano (teclas `1` o `T`) |
| `no_euleriana` | La gráfica tiene más de 2 vértices impares |
| `reiniciar` | Ya se mostró un resultado y se puede repetir |

![Transiciones entre modos y teclas que las provocan.](../img/maquina_estados.png){#fig-estados fig-alt="Diagrama de estados: dibujo, menú, euleriano, no euleriana, pesos y reiniciar, con las teclas ENTER, 1, 2, R y T como transiciones."}

::: {.callout-note}
## Una máquina de estados implícita
Las banderas no se excluyen entre sí por construcción: es el orden de los `if` y los `continue` del bucle lo que impide combinaciones raras. Al ampliar el programa conviene reemplazarlas por un único valor de estado.
:::

## Detección de clics

Un vértice es un círculo de radio `RADIUS = 10`, pero el clic se acepta hasta el doble de esa distancia, lo que facilita apuntar. `inside_vertex` compara el cuadrado de la distancia, así que evita la raíz cuadrada:

```{.python filename="codigo/main.py · inside_vertex (extracto)"}
    for i in vertices:
        circle_center = vertices[i]
        c_x = circle_center[0]
        c_y = circle_center[1]
        if ((x-c_x)**2 + (y-c_y)**2)<=(RADIUS*2)**2:
            return {"id":i,"coords":circle_center}
    return None
```

![Marcador de posición: sustituir por una captura real del modo de ruta más corta.](../img/captura_dijkstra.png){#fig-captura-dijkstra fig-alt="Recuadro gris con la leyenda Captura pendiente."}

## El bucle principal

Cada cuadro hace tres cosas, en este orden:

1. **Eventos:** se procesan teclado y ratón, y se cambian las banderas.
2. **Cálculo:** al elegir una opción, se llama al backend y se guardan sus resultados. Para Dijkstra, las aristas de la ruta van a `route_lines`.
3. **Dibujo:** se limpia la pantalla y se pintan instrucciones, vértices, aristas y rutas.

::: {.callout-tip}
## Consejo de implementación
Pygame vuelve a dibujar todo en cada cuadro, así que lo que no está en una de las listas de dibujo desaparece en el siguiente. Cualquier elemento permanente debe guardarse en una lista como `drawn_lines` o `route_lines`.
:::

::: {.callout-warning}
## La animación bloquea la ventana
`dibujar_camino_euleriano` pinta una arista por segundo con `pygame.time.delay(1000)`. Durante ese tiempo no se procesan clics ni teclas. `pygame.event.pump()` evita que el sistema marque la ventana como colgada, pero no la hace interactiva.
:::

![Marcador de posición: sustituir por una captura real del recorrido euleriano.](../img/captura_euler.png){#fig-captura-euler fig-alt="Recuadro gris con la leyenda Captura pendiente."}

## Relación con el código

- Estado global y banderas: [`main.py`, líneas 93–135](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/main.py#L93-L135).
- Reinicio: [`default_settings`](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/main.py#L139-L184) y [`inside_vertex`](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/main.py#L187-L212).
- Teclado: [`ENTER`](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/main.py#L263), [`T`](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/main.py#L289), [`1`](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/main.py#L354), [`2`](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/main.py#L378) y [`R`](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/main.py#L384).
- Ratón: [clic derecho](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/main.py#L448) y [clic izquierdo](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/main.py#L473).
- Dibujo de la escena: [`main.py`, desde la línea 580](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/main.py#L580-L642).

`````

## `implementacion/limitaciones.qmd`

`````markdown
---
title: "Notas técnicas y errores conocidos"
subtitle: "Comportamientos del código que conviene conocer (sin modificarlo)"
description: "Casos límite verificados de backend.py y observaciones sobre main.py."
---

Estas notas documentan el código **tal como está**. Los resultados de `backend.py` se obtuvieron ejecutándolo con `scripts/verificar_limitaciones.py`; las observaciones sobre `main.py` salen de leer el código, porque ese archivo necesita una ventana de Pygame.

## ¿Se pueden provocar desde la interfaz?

En general no. `main.py` conecta cada vértice nuevo con el vértice actual, así que la gráfica dibujada **siempre es conexa**. Además, el modo de ruta no permite elegir dos veces el mismo vértice y la selección aleatoria usa `random.sample`, que no repite. Los casos siguientes aparecen al llamar al backend directamente, por ejemplo desde pruebas, o si la interfaz cambia.

## Dijkstra con una gráfica disconexa

El bucle principal de `dijkstra_algorithm` espera volver permanentes **todos** los vértices. Si alguno es inalcanzable, la lista de etiquetas temporales se vacía antes de tiempo y `closest_from_temporal` falla al leer `values[0]`.

![Con dos componentes, el algoritmo falla aunque el destino pertenezca a la componente del origen.](../img/grafo_disconexo.png){#fig-disconexo fig-alt="Gráfica con las componentes 1-2 y 3-4 y las dos llamadas a Dijkstra que terminan en IndexError."}

```{.python filename="Reproducción con la API del proyecto"}
import backend

backend.add_vertex(1, (0, 0));     backend.add_vertex(2, (10, 0))
backend.add_vertex(3, (100, 100)); backend.add_vertex(4, (110, 100))
backend.add_edge((1, 2));          backend.add_edge((3, 4))

backend.dijkstra_algorithm(1, 3)   # IndexError: list index out of range
```

::: {.callout-warning}
## El error real es `IndexError`, no `KeyError`
Se esperaba un `KeyError` al reconstruir la ruta con `previous_node[latest]`, pero con un destino inalcanzable el programa nunca llega ahí: se detiene antes, con `IndexError`. El `KeyError` solo aparece cuando **origen y destino son el mismo vértice**, porque el origen no tiene predecesor.
:::

## Resultados verificados

| Caso | Resultado |
|---|---|
| Dijkstra, destino inalcanzable | `IndexError` |
| Dijkstra, destino alcanzable pero hay otra componente | `IndexError` |
| Dijkstra con origen igual a destino | `KeyError: 1` |
| Dijkstra con un vértice aislado | `IndexError` |
| Dos triángulos disjuntos: `is_eulerian()` | Devuelve 1 y el recorrido es `[]` |
| `add_edge((1, 1))` | Acepta el bucle |
| `is_connected` con una cadena de 1500 vértices | `RecursionError` |

: Salida de `scripts/verificar_limitaciones.py` con Python 3.13. {#tbl-limitaciones}

## Observaciones sobre `main.py`

- **El recorrido euleriano no persiste.** `dibujar_camino_euleriano` pinta sobre la pantalla, pero la lista `eulerian_lines`, que el bucle sí dibuja, nunca recibe aristas. Al terminar la animación, el siguiente `screen.fill(WHITE)` borraría el recorrido.
- **`break` en lugar de `continue`.** Al conectar con un vértice existente, el `break` abandona los demás eventos del cuadro.
- **Muchos `print` de depuración.** Cada paso de Dijkstra y de Fleury imprime listas completas, lo que ralentiza gráficas grandes.

::: {.callout-tip}
## Cómo endurecerlo sin tocar el algoritmo
Cuando se desee corregirlo, bastaría validar al inicio de `dijkstra_algorithm` que `start != end` y que ambos vértices estén en la misma componente, y exigir conexidad en `is_eulerian`. Esto es solo una sugerencia: el código del sitio no se modificó.
:::

## Relación con el código

- Falla por lista vacía: [`closest_from_temporal`, línea 195](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/backend.py#L195) y el bucle de [`dijkstra_algorithm`](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/backend.py#L228).
- `KeyError` en la reconstrucción: [`previous_node[latest]`, línea 303](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/backend.py#L303).
- Solo paridad: [`is_eulerian`](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/backend.py#L326-L363); recursión en [`trayectoria`](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/backend.py#L462-L498).
- Lista sin uso: [`eulerian_lines` declarada](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/main.py#L100) y [dibujada](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/main.py#L639-L640).
- `break` en el clic izquierdo: [línea 541 de `main.py`](https://github.com/TU-USUARIO/proyecto-grafos/blob/main/codigo/main.py#L541).

`````

## `scripts/generar_diagramas.py`

`````python
#!/usr/bin/env python3
"""
Genera todos los diagramas del sitio en la carpeta ``img/``.

Uso (desde la raíz del repositorio):

    pip install -r requirements.txt
    python scripts/generar_diagramas.py

Reproducibilidad
----------------
* Las posiciones de todos los vértices están fijadas en este archivo.
* No se usa aleatoriedad (se fija ``random.seed`` por si algún día se agrega).
* Los resultados de Dijkstra y de Euler NO se dibujan "a mano": se obtienen
  ejecutando ``codigo/backend.py`` (sin modificarlo) y se validan con
  comprobaciones independientes (``assert``). Si el backend cambia y deja de
  cumplir lo que el sitio explica, el script falla en lugar de dibujar algo falso.
* Las capturas de pantalla NO se inventan: se generan marcadores de posición
  con la leyenda "Captura pendiente".
"""

import contextlib
import importlib.util
import io
import random
import sys
from pathlib import Path

import matplotlib

matplotlib.use("Agg")  # sin ventana: funciona en servidores y en CI
import matplotlib.pyplot as plt
from matplotlib.patches import FancyBboxPatch, Patch, Rectangle

SEED = 42
random.seed(SEED)

RAIZ = Path(__file__).resolve().parent.parent
IMG = RAIZ / "img"
IMG.mkdir(exist_ok=True)

# --- Paleta (distinguible también para daltonismo) ---------------------------
AZUL = "#2a6fdb"
AZUL_CLARO = "#dbe7fb"
ROJO = "#d1495b"
VERDE = "#2e8b57"
NARANJA = "#e08a1e"
NARANJA_CLARO = "#f8dcb0"
GRIS = "#6b7280"
GRIS_CLARO = "#eef0f3"
NEGRO = "#1f2430"
BLANCO = "#ffffff"

plt.rcParams.update(
    {
        "font.family": "DejaVu Sans",
        "font.size": 11,
        "axes.titleweight": "bold",
        "axes.titlesize": 12,
        "savefig.dpi": 160,
        "savefig.facecolor": BLANCO,
    }
)

METADATOS = {"Software": "scripts/generar_diagramas.py"}  # sin versión de matplotlib


# =============================================================================
# Backend real del proyecto (se importa tal cual, sin modificarlo)
# =============================================================================
def cargar_backend():
    ruta = RAIZ / "codigo" / "backend.py"
    spec = importlib.util.spec_from_file_location("backend_proyecto", ruta)
    modulo = importlib.util.module_from_spec(spec)
    spec.loader.exec_module(modulo)
    return modulo


B = cargar_backend()


def silencio(funcion, *args, **kwargs):
    """Ejecuta una función del backend ocultando sus ``print`` de depuración."""
    with contextlib.redirect_stdout(io.StringIO()):
        return funcion(*args, **kwargs)


def cargar_grafo(vertices, aristas):
    """Carga un grafo en el backend usando su misma API pública."""
    silencio(B.default_settings)
    for vid, coords in vertices.items():
        silencio(B.add_vertex, vid, coords)
    for arista in aristas:
        silencio(B.add_edge, arista)


def guardar(fig, nombre, dpi=None):
    ruta = IMG / nombre
    fig.savefig(ruta, dpi=dpi, metadata=METADATOS, bbox_inches="tight", pad_inches=0.15)
    plt.close(fig)
    print(f"  ✔ {ruta.relative_to(RAIZ)}")


# =============================================================================
# Utilidades de dibujo (coordenadas de pantalla de Pygame: y crece hacia abajo)
# =============================================================================
def lienzo(ax, pos, margen=55):
    xs = [p[0] for p in pos.values()]
    ys = [p[1] for p in pos.values()]
    ax.set_xlim(min(xs) - margen, max(xs) + margen)
    ax.set_ylim(max(ys) + margen, min(ys) - margen)  # eje y invertido, como en Pygame
    ax.set_aspect("equal", adjustable="box")
    ax.axis("off")


def dibujar_arista(ax, p, q, color=GRIS, ancho=2.0, z=1, estilo="-"):
    ax.plot(
        [p[0], q[0]], [p[1], q[1]],
        color=color, lw=ancho, zorder=z, linestyle=estilo, solid_capstyle="round",
    )


def dibujar_nodo(ax, p, etiqueta, relleno=AZUL_CLARO, borde=NEGRO, texto=NEGRO,
                 tam=620, ancho_borde=1.8):
    ax.scatter([p[0]], [p[1]], s=tam, c=relleno, edgecolors=borde,
               linewidths=ancho_borde, zorder=3)
    ax.text(p[0], p[1], str(etiqueta), ha="center", va="center", fontsize=11,
            fontweight="bold", color=texto, zorder=4)


def etiqueta_en_arista(ax, p, q, texto, t=0.5, color=NEGRO, tam=9, dy=0):
    x = p[0] + (q[0] - p[0]) * t
    y = p[1] + (q[1] - p[1]) * t + dy
    ax.text(x, y, texto, ha="center", va="center", fontsize=tam, color=color, zorder=2.5,
            bbox=dict(boxstyle="round,pad=0.15", fc=BLANCO, ec="none", alpha=0.95))


def etiqueta_grado(ax, p, pos, grado, distancia=34):
    """Escribe g=<grado> junto al vértice, alejándola del centro del grafo."""
    cx = sum(q[0] for q in pos.values()) / len(pos)
    cy = sum(q[1] for q in pos.values()) / len(pos)
    dx, dy = p[0] - cx, p[1] - cy
    largo = (dx ** 2 + dy ** 2) ** 0.5
    if largo < 1:  # vértice justo en el centro: la etiqueta va arriba
        dx, dy, largo = 0.0, -1.0, 1.0
    ax.text(p[0] + dx / largo * distancia, p[1] + dy / largo * distancia, f"g={grado}",
            fontsize=9, color=GRIS, ha="center", va="center")


def otro_extremo(arista, vertice):
    return arista[1] if arista[0] == vertice else arista[0]


# =============================================================================
# Grafos de ejemplo (posiciones fijas)
# =============================================================================
# "Sobre": 5 vértices, 8 aristas, exactamente 2 vértices de grado impar (3 y 4)
POS_SOBRE = {1: (80, 210), 2: (290, 210), 3: (290, 400), 4: (80, 400), 5: (185, 95)}
ARISTAS_SOBRE = [(1, 2), (2, 3), (3, 4), (4, 1), (1, 3), (2, 4), (1, 5), (2, 5)]

# "Corbatín": dos triángulos que comparten el vértice 3 (todos los grados pares)
POS_CORBATIN = {1: (60, 70), 2: (60, 290), 3: (210, 180), 4: (360, 70), 5: (360, 290)}
ARISTAS_CORBATIN = [(1, 2), (2, 3), (3, 1), (3, 4), (4, 5), (5, 3)]

# K4: los cuatro vértices con grado 3 (cuatro vértices impares)
POS_K4 = {1: (70, 70), 2: (290, 70), 3: (290, 290), 4: (70, 290)}
ARISTAS_K4 = [(1, 2), (1, 3), (1, 4), (2, 3), (2, 4), (3, 4)]

# Grafo ponderado para Dijkstra (pesos = distancia euclidiana, como en el proyecto)
POS_DIJKSTRA = {
    1: (70, 300), 2: (210, 120), 3: (220, 470), 4: (400, 300),
    5: (480, 520), 6: (560, 110), 7: (740, 340),
}
ARISTAS_DIJKSTRA = [
    (1, 2), (1, 3), (2, 4), (3, 4), (3, 5), (4, 5),
    (4, 6), (2, 6), (5, 7), (6, 7), (4, 7),
]
INICIO_DIJKSTRA, FIN_DIJKSTRA = 1, 7


# =============================================================================
# 1) Representaciones de un grafo
# =============================================================================
def generar_representaciones():
    cargar_grafo(POS_SOBRE, ARISTAS_SOBRE)
    n = len(POS_SOBRE)
    matriz = [[0] * n for _ in range(n)]
    grados = {v: 0 for v in POS_SOBRE}
    for u, v in B.edges:
        matriz[u - 1][v - 1] = matriz[v - 1][u - 1] = 1
        grados[u] += 1
        grados[v] += 1
    # Lema del apretón de manos: suma de grados = 2|E|
    assert sum(grados.values()) == 2 * len(B.edges)

    fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(11, 5.2), gridspec_kw={"width_ratios": [1.15, 1]})

    for u, v in B.edges:
        dibujar_arista(ax1, POS_SOBRE[u], POS_SOBRE[v])
    for v, p in POS_SOBRE.items():
        impar = grados[v] % 2 == 1
        dibujar_nodo(ax1, p, v, relleno="#f7c9d0" if impar else AZUL_CLARO)
        etiqueta_grado(ax1, p, POS_SOBRE, grados[v])
    lienzo(ax1, POS_SOBRE)
    ax1.set_title("Grafo no dirigido (rosa = grado impar)")
    ax1.text(0.5, -0.04, f"edges = {B.edges}", transform=ax1.transAxes, ha="center",
             va="top", fontsize=8.5, family="monospace", color=NEGRO, wrap=True)

    ax2.matshow(matriz, cmap="Blues", vmin=0, vmax=1.7)
    for i in range(n):
        for j in range(n):
            ax2.text(j, i, matriz[i][j], ha="center", va="center", fontsize=12,
                     color=BLANCO if matriz[i][j] else GRIS)
    ax2.set_xticks(range(n), [str(v) for v in range(1, n + 1)])
    ax2.set_yticks(range(n), [str(v) for v in range(1, n + 1)])
    ax2.xaxis.set_ticks_position("top")
    ax2.set_title("Matriz de adyacencia (simétrica)", pad=26)
    ax2.tick_params(length=0)
    for lado in ax2.spines.values():
        lado.set_visible(False)

    fig.tight_layout()
    guardar(fig, "grafo_representaciones.png")


# =============================================================================
# 2) Dijkstra: traza independiente + comprobación contra el backend
# =============================================================================
def pesos_del_backend():
    cargar_grafo(POS_DIJKSTRA, ARISTAS_DIJKSTRA)
    return silencio(B.calculate_edges_weight)


def traza_dijkstra(inicio, vertices, aristas, pesos):
    """Réplica paso a paso del algoritmo para poder dibujar cada estado."""
    perm, temp, prev = {inicio: 0.0}, {}, {}
    actual = inicio
    estados = []
    while True:
        # Relajación de las aristas del vértice recién fijado
        for arista in aristas:
            if actual not in arista:
                continue
            w = otro_extremo(arista, actual)
            if w in perm:
                continue
            candidato = perm[actual] + pesos[arista]
            if w not in temp or candidato < temp[w]:
                temp[w] = candidato
                prev[w] = actual
        estados.append({"actual": actual, "perm": dict(perm), "temp": dict(temp), "prev": dict(prev)})
        if len(perm) == len(vertices):
            break
        actual = min(temp, key=temp.get)  # mismo criterio que closest_from_temporal
        perm[actual] = temp.pop(actual)
    return estados


def ruta_desde_prev(prev, inicio, fin):
    camino, v = [], fin
    while v != inicio:
        camino.append(frozenset((v, prev[v])))
        v = prev[v]
    return camino


def generar_dijkstra():
    pesos = pesos_del_backend()
    estados = traza_dijkstra(INICIO_DIJKSTRA, POS_DIJKSTRA, ARISTAS_DIJKSTRA, pesos)

    # --- Comprobación: la traza coincide con el backend real -----------------
    ruta_backend = silencio(B.dijkstra_algorithm, INICIO_DIJKSTRA, FIN_DIJKSTRA)
    final = estados[-1]
    assert {frozenset(a) for a in ruta_backend} == set(ruta_desde_prev(final["prev"], INICIO_DIJKSTRA, FIN_DIJKSTRA)), \
        "La traza de Dijkstra no coincide con backend.dijkstra_algorithm"

    # Estados a mostrar: inicio, 1.er paso, primera mejora de etiqueta temporal, final
    mejora = next(
        (i for i in range(1, len(estados))
         if any(estados[i]["temp"].get(w, float("inf")) < estados[i - 1]["temp"].get(w, float("inf"))
                for w in estados[i - 1]["temp"])),
        2,
    )
    indices = sorted({0, 1, mejora, len(estados) - 1})[:4]
    while len(indices) < 4:  # por si el grafo tuviera pocos pasos
        indices.append(indices[-1])

    fig, ejes = plt.subplots(2, 2, figsize=(11.5, 8.4))
    for ax, i in zip(ejes.flat, indices):
        e = estados[i]
        # Aristas del árbol de predecesores (tentativas = naranja, definitivas = azul)
        for w, u in e["prev"].items():
            definitiva = w in e["perm"]
            dibujar_arista(ax, POS_DIJKSTRA[u], POS_DIJKSTRA[w],
                           color=AZUL if definitiva else NARANJA,
                           ancho=3.4 if definitiva else 2.4,
                           estilo="-" if definitiva else (0, (4, 3)), z=2)
        for a, b in ARISTAS_DIJKSTRA:
            dibujar_arista(ax, POS_DIJKSTRA[a], POS_DIJKSTRA[b], color="#c9ced6", ancho=1.2, z=1)
        for v, p in POS_DIJKSTRA.items():
            if v in e["perm"]:
                dibujar_nodo(ax, p, v, relleno=AZUL, texto=BLANCO, tam=520,
                             borde=ROJO if v == e["actual"] else NEGRO,
                             ancho_borde=3.2 if v == e["actual"] else 1.6)
                ax.text(p[0], p[1] + 46, f"{e['perm'][v]:.1f}", ha="center", fontsize=9.5,
                        fontweight="bold", color=AZUL)
            elif v in e["temp"]:
                dibujar_nodo(ax, p, v, relleno=NARANJA_CLARO, tam=520)
                ax.text(p[0], p[1] + 46, f"{e['temp'][v]:.1f}", ha="center", fontsize=9.5,
                        style="italic", color="#a35f00")
            else:
                dibujar_nodo(ax, p, v, relleno=BLANCO, borde=GRIS, texto=GRIS, tam=520)
                ax.text(p[0], p[1] + 46, "∞", ha="center", fontsize=10, color=GRIS)
        lienzo(ax, POS_DIJKSTRA, margen=70)
        if i == 0:
            titulo = f"Inicio: se fija el vértice {INICIO_DIJKSTRA} (d = 0)"
        elif i == len(estados) - 1:
            titulo = "Final: todos los vértices son permanentes"
        else:
            titulo = f"Se fija el vértice {e['actual']} y se relajan sus vecinos"
        ax.set_title(titulo, fontsize=11)

    leyenda = [
        Patch(fc=AZUL, ec=NEGRO, label="Permanente (valor definitivo)"),
        Patch(fc=NARANJA_CLARO, ec=NEGRO, label="Temporal (mejor valor hasta ahora)"),
        Patch(fc=BLANCO, ec=GRIS, label="Aún no alcanzado (∞)"),
        Patch(fc=BLANCO, ec=ROJO, label="Vértice recién fijado"),
    ]
    fig.legend(handles=leyenda, loc="lower center", ncol=4, frameon=False, fontsize=10)
    fig.tight_layout(rect=(0, 0.045, 1, 1))
    guardar(fig, "dijkstra_pasos.png")

    # --- Ruta final con pesos de aristas -------------------------------------
    fig, ax = plt.subplots(figsize=(9.5, 6.4))
    en_ruta = {frozenset(a) for a in ruta_backend}
    for arista in ARISTAS_DIJKSTRA:
        p, q = POS_DIJKSTRA[arista[0]], POS_DIJKSTRA[arista[1]]
        usada = frozenset(arista) in en_ruta
        dibujar_arista(ax, p, q, color=AZUL if usada else "#b8bec9", ancho=5 if usada else 1.8)
        etiqueta_en_arista(ax, p, q, f"{pesos[arista]:.1f}", color=AZUL if usada else GRIS,
                           tam=9.5 if usada else 8.5)
    for v, p in POS_DIJKSTRA.items():
        if v == INICIO_DIJKSTRA:
            dibujar_nodo(ax, p, v, relleno=VERDE, texto=BLANCO, borde=NEGRO)
        elif v == FIN_DIJKSTRA:
            dibujar_nodo(ax, p, v, relleno=ROJO, texto=BLANCO, borde=NEGRO)
        else:
            dibujar_nodo(ax, p, v)
    lienzo(ax, POS_DIJKSTRA, margen=70)
    total = final["perm"][FIN_DIJKSTRA]
    ax.set_title(f"Ruta más corta {INICIO_DIJKSTRA} → {FIN_DIJKSTRA}: longitud {total:.1f} px")
    ax.text(0.5, -0.01, f"ruta = {ruta_backend}   (lista de aristas, de destino a origen)",
            transform=ax.transAxes, ha="center", va="top", fontsize=9, family="monospace")
    guardar(fig, "dijkstra_ruta.png")


# =============================================================================
# 3) Euler: clasificación y recorridos
# =============================================================================
NOMBRE_CLASE = {1: "circuito euleriano", 2: "camino euleriano", 0: "no euleriano"}


def clasificar(vertices, aristas):
    cargar_grafo(vertices, aristas)
    tipo, impares = silencio(B.is_eulerian)
    return tipo, impares, dict(B.degrees)


def generar_euler_clasificacion():
    casos = [
        ("Corbatín", POS_CORBATIN, ARISTAS_CORBATIN, 1),
        ("Sobre", POS_SOBRE, ARISTAS_SOBRE, 2),
        ("K4", POS_K4, ARISTAS_K4, 0),
    ]
    fig, ejes = plt.subplots(1, 3, figsize=(12.5, 4.6))
    for ax, (nombre, pos, aristas, esperado) in zip(ejes, casos):
        tipo, impares, grados = clasificar(pos, aristas)
        assert tipo == esperado, f"{nombre}: el backend devolvió {tipo}, se esperaba {esperado}"
        for u, v in aristas:
            dibujar_arista(ax, pos[u], pos[v])
        for v, p in pos.items():
            es_impar = grados[v] % 2 == 1
            dibujar_nodo(ax, p, v, relleno="#f7c9d0" if es_impar else AZUL_CLARO, tam=540)
            etiqueta_grado(ax, p, pos, grados[v])
        lienzo(ax, pos)
        n_impares = sum(g % 2 for g in grados.values())
        detalle = "todos los grados pares" if n_impares == 0 else f"{n_impares} grados impares"
        ax.set_title(f"{nombre}\n{NOMBRE_CLASE[tipo]} · {detalle}", fontsize=11)
    fig.tight_layout()
    guardar(fig, "euler_clasificacion.png")


def orientar(camino, inicio):
    """Convierte la lista de aristas del backend en pasos dirigidos y valida el recorrido."""
    actual, pasos = inicio, []
    for arista in camino:
        assert actual in arista, f"El recorrido no es continuo en {arista} (vértice actual {actual})"
        siguiente = otro_extremo(arista, actual)
        pasos.append((actual, siguiente))
        actual = siguiente
    return pasos, actual


def dibujar_recorrido(ax, pos, aristas, titulo):
    tipo, impares, _ = clasificar(pos, aristas)
    camino = silencio(B.find_eulerian_path, tipo, impares)
    inicio = B.edges[0][0] if tipo == 1 else impares[0]
    pasos, fin = orientar(camino, inicio)

    # Validaciones independientes del algoritmo
    assert len(camino) == len(aristas), "El recorrido no usa todas las aristas"
    assert len({frozenset(a) for a in camino}) == len(aristas), "Se repitió alguna arista"
    if tipo == 1:
        assert fin == inicio, "Un circuito debe terminar donde empezó"
    else:
        assert {inicio, fin} == set(impares), "Un camino debe unir los dos vértices impares"

    for u, v in aristas:
        dibujar_arista(ax, pos[u], pos[v], color="#d5d9e0", ancho=1.6)
    for k, (u, v) in enumerate(pasos, start=1):
        ax.annotate(
            "", xy=pos[v], xytext=pos[u],
            arrowprops=dict(arrowstyle="-|>", color=AZUL, lw=2.4, shrinkA=15, shrinkB=15,
                            mutation_scale=16),
            zorder=2,
        )
        p, q = pos[u], pos[v]
        t = 0.30 + 0.05 * (k % 3)  # desfase leve para que no se encimen en el cruce de diagonales
        ax.text(p[0] + (q[0] - p[0]) * t, p[1] + (q[1] - p[1]) * t, str(k), ha="center",
                va="center", fontsize=9, fontweight="bold", color=NEGRO, zorder=5,
                bbox=dict(boxstyle="circle,pad=0.22", fc=BLANCO, ec=AZUL, lw=1.4))
    for v, p in pos.items():
        if v == inicio:
            dibujar_nodo(ax, p, v, relleno=VERDE, texto=BLANCO, tam=540)
        elif tipo == 2 and v == fin:
            dibujar_nodo(ax, p, v, relleno=ROJO, texto=BLANCO, tam=540)
        else:
            dibujar_nodo(ax, p, v, tam=540)
    lienzo(ax, pos)
    ax.set_title(f"{titulo}\n" + " → ".join(str(x) for x in [inicio] + [b for _, b in pasos]),
                 fontsize=10.5)


def generar_euler_recorridos():
    fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(12, 5.4))
    dibujar_recorrido(ax1, POS_CORBATIN, ARISTAS_CORBATIN, "Circuito euleriano (Corbatín)")
    dibujar_recorrido(ax2, POS_SOBRE, ARISTAS_SOBRE, "Camino euleriano (Sobre)")
    fig.tight_layout()
    guardar(fig, "euler_recorridos.png")


# =============================================================================
# 4) Arquitectura y máquina de estados de main.py
# =============================================================================
def caja(ax, cx, cy, ancho, alto, texto, relleno, borde=NEGRO, fs=10.5, negrita_primera=True):
    ax.add_patch(FancyBboxPatch((cx - ancho / 2, cy - alto / 2), ancho, alto,
                                boxstyle="round,pad=0.02,rounding_size=0.18",
                                fc=relleno, ec=borde, lw=1.6, zorder=2))
    lineas = texto.split("\n")
    n = len(lineas)
    for i, linea in enumerate(lineas):
        y = cy + (n - 1) / 2 * 0.34 - i * 0.34
        ax.text(cx, y, linea, ha="center", va="center", fontsize=fs, zorder=3,
                fontweight="bold" if (i == 0 and negrita_primera) else "normal", color=NEGRO)
    return {"cx": cx, "cy": cy, "w": ancho, "h": alto}


def punto_borde(c, hacia):
    """Punto del borde de la caja ``c`` en dirección al punto ``hacia``."""
    dx, dy = hacia[0] - c["cx"], hacia[1] - c["cy"]
    if dx == 0 and dy == 0:
        return c["cx"], c["cy"]
    escala = min((c["w"] / 2) / abs(dx) if dx else float("inf"),
                 (c["h"] / 2) / abs(dy) if dy else float("inf"))
    return c["cx"] + dx * escala, c["cy"] + dy * escala


def flecha_xy(ax, p, q, texto="", pos_texto=None, color=NEGRO, fs=9, estilo="-", ancho=1.8):
    """Flecha entre dos puntos explícitos, con etiqueta opcional en ``pos_texto``."""
    ax.annotate("", xy=q, xytext=p,
                arrowprops=dict(arrowstyle="-|>", color=color, lw=ancho, shrinkA=0, shrinkB=0,
                                linestyle=estilo, mutation_scale=15), zorder=1)
    if texto:
        x, y = pos_texto if pos_texto else ((p[0] + q[0]) / 2, (p[1] + q[1]) / 2)
        ax.text(x, y, texto, ha="center", va="center", fontsize=fs, color=color, zorder=4,
                bbox=dict(boxstyle="round,pad=0.18", fc=BLANCO, ec="none", alpha=0.95))


def flecha_paralela(ax, a, b, desplaza, **kwargs):
    """Flecha de la caja ``a`` a la caja ``b`` desplazada en perpendicular (para ida y vuelta)."""
    ini = punto_borde(a, (b["cx"], b["cy"]))
    fin = punto_borde(b, (a["cx"], a["cy"]))
    dx, dy = fin[0] - ini[0], fin[1] - ini[1]
    largo = (dx ** 2 + dy ** 2) ** 0.5
    nx, ny = -dy / largo * desplaza, dx / largo * desplaza
    flecha_xy(ax, (ini[0] + nx, ini[1] + ny), (fin[0] + nx, fin[1] + ny), **kwargs)


def generar_arquitectura():
    fig, ax = plt.subplots(figsize=(10, 5.9))
    ax.set_xlim(0, 11)
    ax.set_ylim(0, 6.2)
    ax.axis("off")

    usuario = caja(ax, 3.2, 5.5, 2.8, 0.9, "Usuario\nratón y teclado", GRIS_CLARO)
    main = caja(ax, 3.2, 3.1, 3.6, 2.2, "main.py\nBucle de Pygame\neventos → estado → render", AZUL_CLARO)
    pantalla = caja(ax, 3.2, 0.7, 3.6, 0.9, "Ventana 800×600\nvértices, aristas, rutas", GRIS_CLARO)

    ax.add_patch(Rectangle((7.4, 0.35), 3.3, 5.5, fc="#e6f3ec", ec=VERDE, lw=1.6, zorder=0))
    ax.text(9.05, 5.55, "backend.py", ha="center", fontsize=11, fontweight="bold", color=NEGRO)
    caja(ax, 9.05, 4.5, 2.9, 0.9, "Estado del grafo\nvertices · edges · degrees", BLANCO, fs=9.2)
    caja(ax, 9.05, 3.1, 2.9, 0.9, "Dijkstra\ndijkstra_algorithm", BLANCO, fs=9.2)
    caja(ax, 9.05, 1.7, 2.9, 0.9, "Euler (tipo Fleury)\nis_eulerian · eulerian_circut", BLANCO, fs=8.6)

    flecha_xy(ax, (3.2, 5.05), (3.2, 4.2), "eventos", (4.05, 4.62))
    flecha_xy(ax, (3.2, 2.0), (3.2, 1.15), "dibuja", (3.95, 1.58))
    flecha_xy(ax, (5.0, 3.85), (7.6, 4.5), "add_vertex\nadd_edge", (6.3, 4.62), color=VERDE)
    flecha_xy(ax, (5.0, 3.1), (7.6, 3.1), "ruta más corta", (6.3, 3.4), color=VERDE)
    flecha_xy(ax, (5.0, 2.35), (7.6, 1.7), "camino\neuleriano", (6.3, 1.55), color=VERDE)
    ax.set_title("Arquitectura: main.py (interfaz) y backend.py (grafo y algoritmos)")
    guardar(fig, "arquitectura.png")


def generar_estados():
    fig, ax = plt.subplots(figsize=(12.5, 6.4))
    ax.set_xlim(0, 15)
    ax.set_ylim(0, 8)
    ax.axis("off")

    D = caja(ax, 1.7, 4.0, 2.4, 1.0, "Dibujo\ndrawing", AZUL_CLARO)
    M = caja(ax, 6.0, 4.0, 2.4, 1.0, "Menú\nmenu", AZUL_CLARO)
    N = caja(ax, 6.0, 7.0, 3.0, 1.0, "No euleriana\nno_euleriana", "#f7c9d0")
    E = caja(ax, 10.0, 6.0, 2.6, 1.0, "Euleriano\neuleriano", AZUL_CLARO)
    P = caja(ax, 10.0, 2.0, 2.6, 1.0, "Pesos\npesos", AZUL_CLARO)
    R = caja(ax, 13.3, 4.0, 2.4, 1.0, "Reiniciar\nreiniciar", NARANJA_CLARO)

    # Transiciones principales
    flecha_xy(ax, (2.9, 4.0), (4.8, 4.0), "ENTER\n(≥ 2 vértices)", (3.85, 4.62))
    flecha_xy(ax, (6.6, 4.5), (8.7, 5.65), "1\n(euleriana)", (8.15, 4.8))
    flecha_xy(ax, (6.0, 4.5), (6.0, 6.5), "1\n(> 2 impares)", (4.95, 5.5))
    flecha_xy(ax, (6.0, 3.5), (8.7, 2.35), "2", (7.0, 2.65))
    # "No euleriana" -> Dibujo (con codo)
    ax.plot([4.5, 1.7], [7.0, 7.0], color=NEGRO, lw=1.8, zorder=1)
    flecha_xy(ax, (1.7, 7.0), (1.7, 4.5))
    ax.text(3.1, 7.32, "ENTER", ha="center", fontsize=9, color=NEGRO)

    # Hacia "Reiniciar" (negro) y regreso (gris), en paralelo
    flecha_paralela(ax, E, R, 0.17, texto="fin de la\nanimación", pos_texto=(12.7, 5.65))
    flecha_paralela(ax, R, E, 0.17, texto="T", pos_texto=(10.95, 4.55), color=GRIS)
    flecha_paralela(ax, P, R, -0.17, texto="2 clics\no R", pos_texto=(12.75, 2.4))
    flecha_paralela(ax, R, P, -0.17, texto="R", pos_texto=(10.95, 3.45), color=GRIS)

    # Reiniciar -> Dibujo (ENTER), por debajo de todo
    ax.plot([13.3, 13.3, 1.7], [3.5, 0.7, 0.7], color=GRIS, lw=1.7, linestyle=(0, (5, 4)), zorder=0)
    flecha_xy(ax, (1.7, 0.7), (1.7, 3.5), color=GRIS, estilo=(0, (5, 4)), ancho=1.7)
    ax.text(7.5, 0.7, "ENTER (reinicia la gráfica)", ha="center", va="center", fontsize=9,
            color=GRIS, bbox=dict(boxstyle="round,pad=0.2", fc=BLANCO, ec="none"))
    ax.set_title("Modos de main.py (banderas booleanas) y teclas que los cambian")
    guardar(fig, "maquina_estados.png")


# =============================================================================
# 5) Grafo disconexo (para la página de limitaciones)
# =============================================================================
def resultado_de(funcion):
    try:
        silencio(funcion)
        return "sin error"
    except Exception as exc:  # se documenta el tipo de excepción real
        return type(exc).__name__


def generar_disconexo():
    pos = {1: (60, 170), 2: (200, 70), 3: (340, 200), 4: (480, 100)}
    aristas = [(1, 2), (3, 4)]
    cargar_grafo(pos, aristas)
    r13 = resultado_de(lambda: B.dijkstra_algorithm(1, 3))
    cargar_grafo(pos, aristas)
    r12 = resultado_de(lambda: B.dijkstra_algorithm(1, 2))

    fig, ax = plt.subplots(figsize=(9, 4.4))
    for u, v in aristas:
        dibujar_arista(ax, pos[u], pos[v], color=GRIS, ancho=2.6)
    ax.plot([200, 340], [70, 200], color=ROJO, lw=2, linestyle=(0, (4, 4)), zorder=1)
    ax.text(270, 125, "sin arista", color=ROJO, fontsize=9.5, ha="center", va="center",
            bbox=dict(boxstyle="round,pad=0.2", fc=BLANCO, ec="none"))
    for v, p in pos.items():
        dibujar_nodo(ax, p, v)
    lienzo(ax, pos, margen=60)
    ax.set_title("Grafo disconexo: componentes {1, 2} y {3, 4}")
    ax.text(0.5, -0.02,
            f"dijkstra_algorithm(1, 3) → {r13}\ndijkstra_algorithm(1, 2) → {r12}   (¡aunque 2 sí es alcanzable!)",
            transform=ax.transAxes, ha="center", va="top", fontsize=9.5, family="monospace")
    guardar(fig, "grafo_disconexo.png")


# =============================================================================
# 6) Marcadores de posición para capturas de pantalla (NO son capturas reales)
# =============================================================================
def marcador(nombre, descripcion):
    fig = plt.figure(figsize=(8, 6))
    ax = fig.add_axes((0, 0, 1, 1))
    ax.set_xlim(0, 800)
    ax.set_ylim(600, 0)
    ax.axis("off")
    ax.add_patch(Rectangle((6, 6), 788, 588, fc=GRIS_CLARO, ec=GRIS, lw=2, ls=(0, (6, 4))))
    ax.text(400, 270, "Captura pendiente", ha="center", va="center", fontsize=26,
            fontweight="bold", color=GRIS)
    ax.text(400, 330, descripcion, ha="center", va="center", fontsize=13, color=GRIS)
    ax.text(400, 372, "Sustituir por una captura real de la ventana de main.py (800×600)",
            ha="center", va="center", fontsize=10, color=GRIS, style="italic")
    fig.savefig(IMG / nombre, dpi=100, metadata=METADATOS)
    plt.close(fig)
    print(f"  ✔ img/{nombre}")


def generar_marcadores():
    marcador("captura_dibujo.png", "Modo dibujo: vértices rojos y aristas negras")
    marcador("captura_dijkstra.png", "Modo pesos: ruta más corta en azul oscuro")
    marcador("captura_euler.png", "Modo euleriano: aristas pintadas una por una")


# =============================================================================
def main():
    print(f"Generando diagramas en {IMG.relative_to(RAIZ)}/ ...")
    generar_representaciones()
    generar_dijkstra()
    generar_euler_clasificacion()
    generar_euler_recorridos()
    generar_arquitectura()
    generar_estados()
    generar_disconexo()
    generar_marcadores()
    print("Listo.")


if __name__ == "__main__":
    sys.exit(main())

`````

## `scripts/verificar_limitaciones.py`

`````python
#!/usr/bin/env python3
"""
Reproduce, SIN modificar el backend, los comportamientos descritos en
``implementacion/limitaciones.qmd``.

Uso (desde la raíz del repositorio):

    python scripts/verificar_limitaciones.py

Cada caso imprime el resultado real obtenido al llamar a ``codigo/backend.py``.
El script siempre termina con código 0: su objetivo es documentar, no fallar.
"""

import contextlib
import importlib.util
import io
import sys
from pathlib import Path

RAIZ = Path(__file__).resolve().parent.parent
spec = importlib.util.spec_from_file_location("backend_proyecto", RAIZ / "codigo" / "backend.py")
B = importlib.util.module_from_spec(spec)
spec.loader.exec_module(B)


def silencio(funcion, *args):
    """Oculta los ``print`` de depuración del backend."""
    with contextlib.redirect_stdout(io.StringIO()):
        return funcion(*args)


def cargar(vertices, aristas):
    silencio(B.default_settings)
    for vid, coords in vertices.items():
        silencio(B.add_vertex, vid, coords)
    for arista in aristas:
        silencio(B.add_edge, arista)


def intentar(titulo, funcion):
    try:
        resultado = funcion()
        print(f"{titulo}\n    -> sin error: {resultado}")
    except Exception as exc:
        print(f"{titulo}\n    -> {type(exc).__name__}: {exc}")


def main():
    # Grafo disconexo: componentes {1, 2} y {3, 4}
    disconexo = ({1: (0, 0), 2: (10, 0), 3: (100, 100), 4: (110, 100)}, [(1, 2), (3, 4)])
    # Grafo conexo sencillo: 1 - 2 - 3
    conexo = ({1: (0, 0), 2: (10, 0), 3: (10, 10)}, [(1, 2), (2, 3)])

    print("== Dijkstra ==")
    cargar(*conexo)
    intentar("[control] conexo, dijkstra_algorithm(1, 3)", lambda: silencio(B.dijkstra_algorithm, 1, 3))
    cargar(*disconexo)
    intentar("[1] disconexo, destino inalcanzable: dijkstra_algorithm(1, 3)",
             lambda: silencio(B.dijkstra_algorithm, 1, 3))
    cargar(*disconexo)
    intentar("[2] disconexo, destino alcanzable: dijkstra_algorithm(1, 2)",
             lambda: silencio(B.dijkstra_algorithm, 1, 2))
    cargar(*conexo)
    intentar("[3] origen == destino: dijkstra_algorithm(1, 1)", lambda: silencio(B.dijkstra_algorithm, 1, 1))
    cargar({1: (0, 0), 2: (10, 0), 3: (50, 50)}, [(1, 2)])
    intentar("[4] vértice aislado como destino: dijkstra_algorithm(1, 3)",
             lambda: silencio(B.dijkstra_algorithm, 1, 3))

    print("\n== Euler ==")
    triangulos = (
        {1: (0, 0), 2: (10, 0), 3: (5, 8), 4: (100, 0), 5: (110, 0), 6: (105, 8)},
        [(1, 2), (2, 3), (3, 1), (4, 5), (5, 6), (6, 4)],
    )
    cargar(*triangulos)
    tipo, impares = silencio(B.is_eulerian)
    camino = silencio(B.find_eulerian_path, tipo, impares)
    print(f"[5] dos triángulos disjuntos: is_eulerian() -> {tipo}; "
          f"find_eulerian_path() recorre {len(camino)} de {len(B.edges)} aristas: {camino}")

    print("\n== Aristas ==")
    cargar({1: (0, 0)}, [(1, 1)])
    print(f"[6] add_edge((1, 1)) acepta un bucle: edges = {B.edges}")

    print("\n== Recursión ==")
    n = 1500
    cadena = ({i: (i, 0) for i in range(1, n + 1)}, [(i, i + 1) for i in range(1, n)])
    cargar(*cadena)
    intentar(f"[7] is_connected sobre una cadena de {n} vértices (límite de recursión: "
             f"{sys.getrecursionlimit()})", lambda: silencio(B.is_connected, B.edges, B.vertices))
    return 0


if __name__ == "__main__":
    sys.exit(main())

`````
