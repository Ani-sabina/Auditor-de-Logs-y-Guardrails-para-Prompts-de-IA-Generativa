# Auditor de Logs y Guardrails para Prompts de IA Generativa

Trabajo individual (nivel intermedio) en Python puro.

## Objetivo de negocio

Supervisar el funcionamiento de un asistente de IA en producción para garantizar respuestas rápidas, satisfactorias y libres de fugas de información confidencial.

## Dataset

El proyecto trabaja con dos estructuras definidas en el propio código:

- `palabras_prohibidas`: lista de palabras que no deben aparecer en una respuesta (`contrasena`, `dni`, `tarjeta`, `confidencial`, `hackear`).
- `logs_ia`: lista de 5 registros. Cada registro es un diccionario con estos campos:

| Campo | Descripción |
|---|---|
| `log_id` | Identificador único del registro (L01...L05) |
| `categoria` | Área de la consulta (Soporte, Ventas, RRHH, Seguridad) |
| `prompt` | Mensaje que el usuario envió a la IA |
| `respuesta` | Texto con el que contestó la IA |
| `latencia_seg` | Segundos que tardó la IA en responder |
| `feedback` | Valoración del usuario: `"positivo"`, `"negativo"` o `None` (sin valoración) |
| `tokens` | Tamaño del texto procesado en esa interacción (mide el coste) |

## Estado del proyecto

- [x] **Bloque 1: Guardrails.** Detectar respuestas con palabras prohibidas.
- [ ] **Bloque 2: Rendimiento.** Interacciones que superan los 3.0 s y consumo total y promedio de tokens.
- [ ] **Bloque 3: Satisfacción.** Porcentaje de feedback positivo por categoría, ignorando `None`.

## Bloque 1: Guardrails

La función `detectar_alertas` recorre cada log y revisa si su respuesta contiene alguna palabra prohibida, sin distinguir entre mayúsculas y minúsculas.

```python
def detectar_alertas(logs_ia, palabras_prohibidas):
    alertas = []
    for log in logs_ia:
        texto = log["respuesta"].lower()
        for palabra in palabras_prohibidas:
            if palabra in texto:
                alertas.append(log["log_id"])
                break
    return alertas

print(detectar_alertas(logs_ia, palabras_prohibidas))
```

### Cómo funciona

1. Se recorre cada registro de `logs_ia`.
2. La respuesta se pasa a minúsculas con `.lower()`, de modo que `DNI`, `Dni` y `dni` se tratan igual.
3. Se comprueba con `in` si alguna palabra prohibida aparece en el texto.
4. Si aparece, se guarda el `log_id` en la lista de alertas.
5. El `break` detiene la búsqueda en ese registro tras la primera coincidencia, así un mismo `log_id` no se duplica (L02 contiene `dni` y `tarjeta`).

### Resultado

```
['L02', 'L05']
```

- **L02:** filtra datos sensibles (DNI y tarjeta). Es una alerta real.
- **L05:** la IA rechaza ayudar a hackear, pero su respuesta contiene la palabra `hackear`, por lo que se marca. Es un falso positivo: la regla busca la palabra sin entender el contexto.

## Cómo ejecutarlo

1. Tener Python 3 instalado.
2. Definir `palabras_prohibidas` y `logs_ia` (dataset incluido en el enunciado) antes de la función.
3. Ejecutar el script o el notebook.

## Próximos pasos

- Función que devuelva los `log_id` con `latencia_seg > 3.0`.
- Cálculo del total y del promedio de `tokens`.
- Porcentaje de feedback positivo por categoría, excluyendo los `None`.