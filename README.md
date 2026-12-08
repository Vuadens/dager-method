# dager-method

Una skill para Claude que te ayuda a estudiar mejor, no más horas. Junta las técnicas de estudio que enseña [Dager](https://www.youtube.com/@DotDager) con lo que dice la investigación sobre aprendizaje: recuperación activa, repaso espaciado, práctica mezclada, registro de errores y simulacros.

Sirve para cualquier carrera y cualquier materia: antes de armar nada te pregunta cómo es el examen, cuándo es y cuánto tiempo tenés.

> Proyecto independiente, no oficial. Resume ideas que Dager comparte públicamente en su canal; todo el crédito de esas ideas es suyo. Mirá sus videos, están en la lista de abajo.

## Qué hace

No hace falta nombrarla: se activa cuando le decís a Claude cosas como "tengo parcial de Física el 20", "tomame examen de la unidad 3" o "qué repaso hoy".

- **Plan de una materia.** Te hace un onboarding corto y arma un plan con sesiones diarias cortas, práctica mezclada semanal y simulacros en las dos semanas previas. Si faltan menos de dos semanas, arma un plan de urgencia día por día.
- **Sesión guiada.** Arranca haciéndote recordar lo de la sesión anterior, sigue con ejercicios y cierra con un repaso sin mirar y 3 a 5 preguntas para la próxima.
- **Te toma prueba.** Una pregunta por vez, sin darte la respuesta antes de que contestes, con preguntas que piden resolver y explicar, no solo reconocer.
- **Te destraba sin resolverte el ejercicio.** Te da la pista más chica posible. Si igual querés la solución, te la da.
- **Qué repasar hoy**, a partir de tu registro de errores y del calendario de repasos.
- **Diagnóstico** de por qué estudiás mucho y no te rinde.

Si le das permiso, guarda tu seguimiento en `~/estudio/<materia>/`: el plan, las preguntas de repaso (vuelven a los 2, 5, 10 y 17 días) y el registro de errores, para retomar en otra conversación.

## Instalación

### Claude Code

Dentro de Claude Code:

```
/plugin marketplace add Vuadens/dager-method
/plugin install dager-method@dager-method
```

Para actualizar más adelante: `/plugin marketplace update dager-method`.

También podés copiar a mano la carpeta `skills/dager-method` dentro de `~/.claude/skills/`.

### claude.ai (web o app)

1. Bajá `dager-method.skill` desde la última versión en [Releases](https://github.com/Vuadens/dager-method/releases/latest).
2. En Claude, andá a Configuración, a la sección de skills, y subí el archivo.

## Las ideas en las que se basa

1. **Recordar antes que releer.** Releer y ver videos da sensación de entender; recordar sin mirar es lo que fija.
2. **Espaciar antes que acumular.** Lo mismo repartido en varios días se retiene mucho más que en un atracón.
3. **Intentar antes de ver la solución.** Equivocarse ayuda a fijar.
4. **Mezclar temas al practicar.** En el examen nadie te dice de qué unidad es cada ejercicio.
5. **Sesiones cortas con cierre, no maratones.**
6. **El examen es repaso, no aprendizaje.**

El detalle, con las referencias científicas que cita Dager, está en [`skills/dager-method/references/metodologia.md`](skills/dager-method/references/metodologia.md).

## Videos de Dager en los que se basa

- [Cómo estudiar (pero bien)](https://www.youtube.com/watch?v=YQfRVo5UwOM)
- [Cómo recordar todo lo que leés](https://www.youtube.com/watch?v=6Xij6NcnqLc)
- [Cómo tomar apuntes (pero bien)](https://www.youtube.com/watch?v=_RD6Rqw-Sf8)
- [Cómo concentrarse (pero bien)](https://www.youtube.com/watch?v=xrZrvd--xyk)
- [Esta es la peor forma de tomar apuntes](https://www.youtube.com/watch?v=UPRxGk2Jpjo)
- [Cómo leer, pero bien](https://www.youtube.com/watch?v=F9NbEuEUUHw)
- [Usar mucha IA apaga partes de tu cerebro](https://www.youtube.com/watch?v=nIR95vS5Cnk)
- [4 ideas clave para aprender a programar](https://www.youtube.com/watch?v=NaRmvm8dq-M)

## Licencia

[MIT](LICENSE)
