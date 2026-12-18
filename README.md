# Planificador de rutas turísticas en C

Proyecto grupal de Matemáticas Discretas — Ingeniería Civil Informática, Universidad de Concepción.

## Problema y solución

Modelar un mapa turístico como un grafo ponderado y generar instrucciones de desplazamiento entre puntos de interés. El programa de consola transforma segmentos geométricos en vértices y aristas, calcula caminos mínimos con Dijkstra y agrupa trayectos consecutivos por calle.

## Implementación

1. Lee calles, extremos en el plano y puntos turísticos desde un archivo.
2. Obtiene intersecciones entre segmentos y agrega extremos y puntos de interés.
3. Ordena los puntos a lo largo de cada calle, elimina duplicados dentro de una tolerancia numérica y conecta nodos consecutivos.
4. Usa listas de adyacencia y distancias euclidianas como pesos no negativos.
5. Reconstruye cada camino mediante un arreglo de predecesores. Marca las atracciones intermedias que encuentra al recorrerlo.

El siguiente destino es el primer punto aún no visitado, según el orden del archivo. Dijkstra minimiza cada tramo, **no** el recorrido turístico global. Con V vértices y E aristas, cada ejecución de Dijkstra cuesta O(V² + E), ya que selecciona el siguiente vértice mediante un recorrido lineal.

## Ejecutar

Requiere GCC y la biblioteca matemática de C.

```bash
gcc -Wall -Wextra -std=c11 mapa.c -o mapa -lm
./mapa
```

En Windows con MinGW, puede compilarse con salida `mapa.exe` y ejecutarse con `.\mapa.exe`. Cuando se solicite el archivo, escribir `input.txt`, `input2.txt` o `input3.txt`. Para salir, responder `n`.

Formato de entrada:

```text
4
Los_Carrera 0 50 1200 50 X
Freire 0 200 1200 200 X
Janequeo 650 0 650 800 Y
Tucapel 900 0 900 800 Y
2
Museo Los_Carrera 300
Plaza Freire 900
```

Los campos son nombre, extremos (x1, y1, x2, y2), eje de referencia X/Y; luego nombre del punto, calle y posición. Los nombres no deben contener espacios.

## Archivos y validación

- [mapa.c](mapa.c): implementación oficial por consola.
- [Informe académico](InformeDiscreta.pdf): contexto y desarrollo.
- [Versión gráfica experimental](Version%20gr%C3%A1fica/README2.md): alternativa Win32/GDI, no es el entregable principal.
- `input.txt`, `input2.txt`, `input3.txt`: ejemplos incluidos.

La revisión del código publicado compiló `mapa.c` con GCC y ejecutó los tres ejemplos: los tres finalizaron informando todos los puntos visitados. No es una prueba exhaustiva de entradas inválidas ni de optimalidad global. El ejecutable incluido es histórico; se recomienda compilar desde el código.

## Equipo

Rodrigo Domínguez Larenas, Ariel Fernández Fuentealba y Felipe Grandón Contreras. Docente: Lilian Angélica Salinas Ayala.

[Portafolio de Felipe](https://fel-os19.github.io/routes.html)
