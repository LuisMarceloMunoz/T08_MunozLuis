# Test 8 — Diagnóstico de fuga de información y referencia física

Unidad 4, Departamento de Ingeniería en Obras Civiles, USACH.
Autor: Luis Munoz Guzman

## Contenido

| Archivo | Descripción |
|---|---|
| `datos/datos_vigas_test08.csv` | Datos de entrada entregados (12 vigas × 5 casos, sintéticos; no son simulaciones MAPDL). |
| `base/pipeline_para_auditar.py` | Script defectuoso entregado en el test (sin modificar). |
| `procesos/pipeline_corregido.py` | Pipeline corregido, pruebas automáticas y baseline Euler–Bernoulli. |
| `resultados/salida_control.txt` | Salida completa de `pipeline_corregido.py`. |
| `resultados/tabla_particion.csv` | Partición final por viga (`train` / `test`). |
| `informe/` | Fuentes LaTeX del informe (`main.tex`, `main_sections.tex`). |

## Cómo reproducir

Desde la raíz de la carpeta:

```
python procesos/pipeline_corregido.py
```

Regenera los archivos de `resultados/`. Si alguna prueba falla, el script se detiene
con un `AssertionError`.

## Versiones usadas en la salida entregada

Python 3.13.18, numpy 2.4.6, pandas 2.2.3, scikit-learn 1.6.1. 
Librerías: solo `numpy`, `pandas` y `scikit-learn`.

## Qué corrige

1. **Partición por filas → partición por `beam_id`** (`GroupShuffleSplit`, 9 vigas train / 3 vigas test).
2. **Escalador ajustado con todas las filas → ajustado solo con train** (`fit` en train, `transform` en test).
3. **`beam_id` descartado sin control → prueba automática** de grupos disjuntos.
4. **Referencia física** independiente de las etiquetas: flecha de voladizo Euler–Bernoulli,
   `delta = P L^3 / (3 E I)`, `I = b h^3 / 12`, entradas en SI (m, Pa, N), salida en mm.

## Declaración de uso de IA

Se utilizó Claude (Anthropic, claude.ai) para comprender las instrucciones del test, como apoyo en el código
y en la redacción del informe. El código fue ejecutado y sus salidas revisadas por el autor.

