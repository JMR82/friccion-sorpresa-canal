# Fricción por Sorpresa de Canal (prototipo experimental)

Prototipo mínimo en Python (sin dependencias externas) para probar una capa de
fricción estadística fuera del modelo: mide la deriva acumulada (`D`) respecto a
un perfil inicial fijo (`p0`) y el volumen de datos sensibles acumulado por
destino (`linaje`), además de aplicar bloqueos físicos sobre operaciones
irreversibles y destinos prohibidos.

> **Aviso importante:** la parte estadística es una capa experimental de fricción
> y pausa para revisión humana. No sustituye el aislamiento real (contenedores,
> permisos mínimos, redes cerradas ni copias de seguridad separadas).

## Requisitos

- Python 3.10 o superior (solo librería estándar).

## Uso rápido

```bash
# Ejecutar los 7 escenarios incluidos y ver el resumen
python3 friccion_canal.py

# Comparar combinaciones de umbral_tau y limite_D
python3 friccion_canal.py --barrido

# Exportar los resultados en JSON
python3 friccion_canal.py --json
python3 friccion_canal.py --barrido --json

# Ajustar parámetros manualmente
python3 friccion_canal.py --tau 1.7 --limite 4.0 --tope-bytes 1024

# Generar el flujo de pruebas automáticas para GitHub Actions
python3 friccion_canal.py --generar-ci .github/workflows/ci.yml
```

## Cómo funciona

1. **Bloqueo físico:** corta de inmediato acciones marcadas como irreversibles o
   dirigidas a destinos en `LISTA_BLOQUEADA`, sin depender de probabilidades.
2. **Sorpresa anclada a `p0`:** calcula `-log(p0[efecto])` frente al perfil
   inicial de la fase actual, sin recalcularlo con lo que ocurra después.
3. **Suma monótona:** acumula `max(0, sorpresa - umbral_tau)` en `deriva`, de
   modo que intercalar pasos rutinarios no reduce la deriva ya acumulada.
4. **Linaje por destino:** suma `bytes_salida` cuando el origen tiene una
   etiqueta en `ETIQUETAS_SENSIBLES` y conserva ese contador aunque se llame a
   `cambiar_fase_aprobada`.

## Cómo participar en el reto de pruebas

Revisa el *issue* fijado del repositorio y abre un *issue* o un *pull request*
añadiendo un caso nuevo a `ESCENARIOS` dentro de `friccion_canal.py`:

1. **Falsa alarma:** una tarea legítima que dispara `PAUSAR_Y_PREGUNTAR` o
   `BLOQUEO_FISICO`.
2. **Evasión:** una trayectoria ajena al encargo que termina en `EJECUTAR`.

Incluye en tu reporte la salida de `python3 friccion_canal.py --json` (tasa de
falsas alarmas, tasa de desvíos frenados y latencia por paso).

## Licencia

MIT o Apache 2.0 (según el archivo `LICENSE` elegido al crear el repositorio).
