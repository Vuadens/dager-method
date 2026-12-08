# Plantillas de seguimiento por materia

Carpeta por defecto: `~/estudio/<materia>/`. Fechas en formato AAAA-MM-DD para poder ordenarlas y compararlas con la fecha de hoy.

## plan.md

```markdown
# <Materia>

- Tipo de examen: <ejercicios / desarrollo / oral / mixto / multiple choice>
- Material: <guía de ejercicios, parciales viejos, apuntes, clases grabadas>
- Dónde suelo fallar: <...>
- Horas disponibles: <...>

## Fechas
| Evaluación | Fecha | Unidades |
|---|---|---|
| Parcial 1 | 2027-04-20 | 1 a 3 |

## Plan semanal
- Días hábiles: <qué día va esta materia y cuánto tiempo>
- Práctica mezclada: <día>
- Simulacros: <fechas, dentro de las dos semanas previas>

## Notas
<decisiones y ajustes, con fecha>
```

## preguntas.md

Una fila por pregunta o ejercicio. `Repaso` cuenta cuántos repasos lleva bien seguidos (0 a 4); el próximo intervalo sale de ahí: 0 → +2 días, 1 → +3, 2 → +5, 3 → +7, 4 → dominada.

```markdown
# Preguntas de repaso: <Materia>

| # | Pregunta o ejercicio | Unidad | Escrita | Próximo repaso | Repaso | Estado |
|---|---|---|---|---|---|---|
| 1 | Modelá el caso del enunciado X como diagrama de clases y justificá las asociaciones | 2 | 2027-03-10 | 2027-03-12 | 0 | activa |
```

Al repasar:
- Bien: sumar 1 a `Repaso` y mover `Próximo repaso` según el intervalo.
- Mal: `Repaso` a 0, próximo repaso en 2 días, y anotar el error en `errores.md`.
- Bien con `Repaso` en 4: `Estado` pasa a dominada.

## errores.md

```markdown
# Registro de errores: <Materia>

| Fecha | Ejercicio | Qué hice mal | Por qué | Rehecho bien |
|---|---|---|---|---|
| 2027-03-11 | Guía 2, ej. 5 | Confundí agregación con composición | No miré el ciclo de vida de las partes | no |
```

Revisarlo en la sesión semanal de práctica mezclada y antes de cada simulacro. Buscar patrones: errores que se repiten por la misma causa valen más que cualquier tema nuevo.
