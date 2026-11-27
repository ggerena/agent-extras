---
name: km-analyze
description: Analiza la salud de un repositorio con km, incluyendo complejidad, mantenibilidad, duplicación, puntos críticos, acoplamiento temporal y riesgo de concentración de conocimiento. Usar cuando se pida medir calidad o deuda técnica, encontrar archivos problemáticos, duplicados, puntos críticos o dependencias ocultas; no usar para revisar funcionalmente un PR ni para explicar un repositorio leyendo solo su README.
---

# Análisis de métricas de código con km

Usa la herramienta de línea de comandos `km` para analizar un repositorio en varias dimensiones.
Comprueba que esté disponible en el entorno antes de ejecutar el análisis.

## Comandos disponibles

Ejecuta los comandos desde el intérprete disponible en el entorno actual; los ejemplos funcionan
en Bash y PowerShell. Usa siempre `--format json` para obtener salida procesable por herramientas.

### Líneas de código
```bash
km loc [PATH] --format json
```
Desglose por lenguaje: archivos, líneas vacías, líneas de comentarios y líneas de código.

### Puntuación de salud del código
```bash
km score [PATH] --format json
km score [PATH] --format json --model legacy
```
Calificación global de A++ a F--. El modelo predeterminado (`cogcom`) usa cinco dimensiones:
complejidad cognitiva, duplicación, sangría, esfuerzo de Halstead y tamaño del archivo. El modelo
anterior (`--model legacy`) usa seis: índice de mantenibilidad, complejidad ciclomática,
duplicación, sangría, esfuerzo de Halstead y tamaño del archivo.

### Diferencia de puntuación (requiere Git)
```bash
km score diff [PATH] --format short --git-ref HEAD~1
```
Compara la puntuación actual de salud del código con una referencia de Git. Muestra las diferencias
por dimensión.

### Complejidad cognitiva
```bash
km cogcom [PATH] --format json --top 20
```
Método de SonarSource (2017). Mide la dificultad de entender el código y penaliza el anidamiento profundo.

### Complejidad ciclomática
```bash
km cycom [PATH] --format json --top 20
```
Complejidad por archivo y función. Los valores altos indican código difícil de probar.

### Índice de mantenibilidad
```bash
km miv [PATH] --format json --top 20
```
Variante de Verifysoft que pondera los comentarios. Los valores inferiores a 65 indican dificultad
de mantenimiento.

### Complejidad de Halstead
```bash
km hal [PATH] --format json --top 20 --sort-by effort
```
Esfuerzo, volumen y errores estimados por archivo.

### Complejidad de sangría
```bash
km indent [PATH] --format json
```
Desviación estándar de la profundidad de sangría: los valores altos sugieren código muy anidado.

### Código duplicado
```bash
km dups [PATH] --format json --report
```
Bloques duplicados en el proyecto.

### Puntos críticos (requiere Git)
```bash
km hotspots [PATH] --format json --top 20
```
Archivos que cambian con frecuencia y tienen alta complejidad: principales candidatos a refactorización.

### Distribución del conocimiento del código (requiere Git)
```bash
km knowledge [PATH] --format json --top 20
```
Riesgo por concentración del conocimiento en pocas personas para cada archivo, mediante el análisis
de `git blame`.

### Acoplamiento temporal (requiere Git)
```bash
km tc [PATH] --format json --top 20
```
Archivos que cambian juntos en los commits: posibles dependencias ocultas.

### Radio de impacto de un cambio (requiere Git)
```bash
km impact [PATH] --since-ref origin/main --until-ref HEAD --format json
km impact [PATH] --pr 123 --format json
```
Muestra qué partes del sistema podrían verse afectadas por un cambio, además de los archivos que edita. Entre otras cosas, informa:
- **Proyectos y archivos alcanzados:** proyectos del repositorio que dependen de los cambiados y archivos que usan lo que cambió. Señala los que llaman a lo cambiado y a los que ninguna prueba llega según su análisis, que solo cubre algunos lenguajes. También lista lo que el cambio borra y otros archivos todavía usan.
- **Dispersión:** cuán repartido está el cambio.
- **Archivos que suelen cambiar junto con los del diff y faltan en él:** lo calcula con el historial.
- **Documentos posiblemente desactualizados:** documentos que describen o nombran lo cambiado, o que suelen cambiar con ello, y no se actualizaron.

Usa como `--since-ref` la rama base remota actualizada (`git fetch` antes). Con solo `--since-ref` mide hasta el directorio de trabajo, incluidos los cambios sin commit y los archivos sin seguimiento; para medir solo la rama, agrega `--until-ref HEAD`. Con `--pr` necesita `gh` instalado y autenticado.

### Documentación (`stale` requiere Git)
```bash
km docs refs [PATH] --format json
km docs stale [PATH] --format json
km docs links [PATH] --format json
km docs context [PATH] --format json
```
- `refs`: referencias locales en documentos Markdown que no llevan a ningún lado, como enlaces e imágenes a archivos o títulos que no existen. Una ruta escrita entre comillas invertidas cuenta como rota solo si existió alguna vez en el historial. No revisa URL externas.
- `stale`: documentos que quedaron atrás del código que describen, porque los archivos que cubren o nombran cambiaron después. Solo cuenta lo que tiene commit.
- `links`: los enlaces entre documentos como red: enlaces rotos, notas a las que ninguna otra enlaza (sin contar puntos de entrada como `README`) y notas más enlazadas.
- `context`: estima, a partir de los archivos que detecta, el contexto que leen los agentes (`AGENTS.md`, `CLAUDE.md`, reglas y skills), con sus tokens aproximados, cuántas líneas piden algo, líneas repetidas entre archivos y referencias rotas. No llama a ningún modelo ni lee los archivos ignorados por Git, como suele ser `.claude/`.

## Flujo de análisis

1. Empieza con `km score` para obtener la calificación global de salud.
2. Ejecuta `km loc` para conocer el tamaño del proyecto y el desglose por lenguaje.
3. Usa `km cogcom`, `km cycom` y `km miv` para encontrar los archivos más complejos o difíciles de mantener.
4. Ejecuta `km hotspots` para localizar archivos de alto riesgo que cambian con frecuencia.
5. Revisa `km dups` para detectar oportunidades de reducir duplicación.
6. Opcionalmente, ejecuta `km knowledge` y `km tc` para analizar riesgos del equipo y la arquitectura.
7. Usa `km score diff --git-ref HEAD~N` para seguir las variaciones de puntuación en el tiempo.
8. Si analizas una rama o un PR, ejecuta también `km impact` contra la base remota (`--until-ref HEAD` o `--pr`). Informa qué archivos llaman a lo cambiado sin que km detecte pruebas que los alcancen, qué archivos usan algo que el cambio borra, qué archivos suelen cambiar junto con los del diff y faltan en él, y qué documentos podrían estar desactualizados.
9. Si el repositorio tiene documentación o archivos de contexto para agentes, ejecuta `km docs refs` y, si hay Git, `km docs stale`. Informa las referencias rotas y los documentos posiblemente desactualizados. Usa `km docs context` cuando se pregunte cuánto contexto cargan los agentes.

## Formato de entrega

Prepara un informe estructurado con:

- **Panorama general:** tamaño del proyecto, lenguajes y calificación global.
- **Salud del código:** puntuación desglosada por dimensión.
- **Puntos críticos de complejidad:** archivos con mayor complejidad.
- **Mantenibilidad:** archivos más difíciles de mantener.
- **Hallazgos principales:** patrones y riesgos destacados.
- **Recomendaciones:** sugerencias priorizadas y aplicables.

Cita nombres concretos de archivos y valores de las métricas. Sé breve sin omitir información pertinente.
