# dager-method

Una skill para Claude que te ayuda a estudiar mejor sin vivir pegado a la silla.

La armé porque estaba harto de estudiar como el orto.

## Cómo llegué acá

Te cuento cómo estudiaba yo, así te sentís menos solo.

Estudio Ingeniería en Sistemas. Durante el cuatrimestre, nada. Dos semanas antes del parcial, todo. Horas y horas sentado mirando clases grabadas y haciendo ejercicios hasta que la silla tenía la forma de mi culo. Llegaba al parcial quemado, con la cabeza hecha puré, y la nota no tenía nada que ver con todo lo que le había metido.

No era que fuera tonto. Bueno, a lo mejor un poco, hay que considerarlo. Pero el problema principal era el método.

![Cómo estudiaba antes](assets/antes.png)

Buscando cómo arreglarlo me puse a ver videos sobre cómo estudiar, entre ellos los de [Dager](https://www.youtube.com/@DotDager), leí parte de la investigación sobre el tema y me quedé con lo que me sirvió. Le sumé cosas mías, saqué otras que no me cerraban y lo convertí en una skill para que Claude me haga estudiar en serio.

> No es un proyecto oficial de Dager ni tiene nada que ver con él. Saqué ideas de sus videos y las mezclé con otras.

## Qué hace

Le hablás a Claude como le hablarías al boludo de al lado. "Tengo parcial de Física el 20", "tomame examen de la unidad 3", "qué repaso hoy". No hace falta llamarla por el nombre, se da cuenta sola.

- **Te arma el plan de una materia.** Antes te pregunta cómo es el examen y cuándo, porque no es lo mismo un parcial de ejercicios que un oral con un profe que te mira fijo sin pestañear. Si tenés parciales viejos se fija qué temas toman y cómo los preguntan, y prioriza por eso y no por lo que vos sentís que sabés, que ya vimos cómo terminó.
- **Si faltan menos de dos semanas, plan de emergencia.** Día por día, y te avisa con cariño que va a rendir menos. Pero rinde.
- **Te guía la sesión de estudio.** Arranca haciéndote acordar lo de la vez pasada sin mirar. Duele un poco, esa es la idea. Después ejercicios nuevos, y al final cerrás con lo que aprendiste y unas preguntas para la próxima. Si se te corta el día seguís desde donde quedaste.
- **Te toma examen.** Una pregunta por vez y no te da la respuesta hasta que contestes. Nada de leer pregunta y respuesta juntas y sentirte un genio. También te puede guardar preguntas para hacértelas otro día sin avisar, escondidas entre otras. Como un ex, pero útil.
- **Te corrige con puntaje.** Ejercicios, diagramas o respuestas, con nota parcial y el porqué de cada punto que te saca. Si le discutís, revisa la consigna en vez de hacerse el ofendido.
- **Te destraba sin resolverte el ejercicio.** Te tira la pista más chiquita que te sirva. Si le pedís la solución te la da, no te va a hacer sufrir de gusto.
- **Te dice qué repasar hoy** según tus errores y lo que te toca.
- **Te explica por qué estudiás un montón y no te rinde.** Spoiler, seguramente sea lo mismo que me pasaba a mí.

Dibujado queda así.

<p align="center"><img src="assets/ahora.png" alt="Cómo funciona la skill" width="520"></p>

Si le das permiso, guarda el seguimiento de cada materia en `~/estudio/<materia>/`, con el plan, las preguntas de repaso, los errores y las dudas que te quedaron. Así la retomás otro día sin explicarle todo de nuevo como si fuera el profe que no te reconoce en el final.

## Cómo instalarla

### En Claude Code

Adentro de Claude Code ponés esto:

```
/plugin marketplace add Vuadens/dager-method
/plugin install dager-method@dager-method
```

Para actualizarla, `/plugin marketplace update dager-method`.

Si sos de los que prefieren hacer todo a mano, copiá la carpeta `skills/dager-method` en `~/.claude/skills/` y listo.

### En claude.ai (web o app)

1. Bajate `dager-method.skill` de la última versión en [Releases](https://github.com/Vuadens/dager-method/releases/latest).
2. En Claude andá a Configuración, a la parte de skills, y subilo.

### Ojo con una cosa

Al final de [`SKILL.md`](skills/dager-method/SKILL.md) hay una sección que se llama "Preferencias de este estudiante". Son mis manías, como nada de emojis, diagramas siempre en draw.io o una carpeta por día. Si no te sirven, borrala o poné las tuyas. No te voy a obligar a usar draw.io, no soy tan sociópata. Aunque los pitos ahí quedan prolijísimos.

## En qué me basé, versión corta

Llegamos más o menos a la mitad del README, que es donde estadísticamente te vas. Así que rápido.

**Releer no es estudiar.** Releer, subrayar con quince resaltadores o ver la clase de nuevo te hace sentir que sabés, porque todo te suena. Si a fin de cuatrimestre lo único nuevo en tu apunte son los pitos del margen, no estudiaste, dibujaste. Que te suene no es saberlo. Lo que fija es cerrar todo y tratar de sacarlo de la cabeza. Lectura activa siempre, para pasiva ya está tu hermana.

**No copies la clase palabra por palabra.** Lo único que te llevás es una tendinitis. Escribí con tus palabras, como si se lo explicaras al boludo de al lado que se colgó mirando el celular. O a tu gato, que te va a dar la misma bola pero te juzga menos.

**Intentá antes de mirar la solución.** Equivocarte es parte de aprender. Y si un tema te queda grande, no es que seas tonto, te faltan prerrequisitos. Casi siempre.

**Repartí el estudio en el tiempo.** Acá me peleo con Dager. Para él repasar espaciado es la cerecita del postre. Para mí, que estudiaba todo dos semanas antes, es el postre entero, con la torta y la velita. Así que en la skill cada pregunta vuelve a los 2, 5, 10 y 17 días, y si la pifiás arranca de nuevo. Como la vida.

**Mezclá temas cuando practicás.** En el examen nadie te avisa de qué unidad es cada ejercicio.

**El celular en otra pieza.** Tu cerebro es single core, no podés estudiar y mirar pitos en Twitter al mismo tiempo. No le vas a ganar a TikTok, así que ni lo intentes. Si te querés distraer poné un timer de cinco minutos y scrolleá con culpa, pero sin silloncito, sin snacks y sin cafecito.

**Sesiones cortas y a dormir.** Ocho horas sentado con la cabeza frita no suman. A la cama se va a dormir. Esto lo agregué yo, Dager no habla de dormir, habla de otras cosas en la cama.

**La IA va después.** Primero leés vos, después le preguntás a Claude. No vamos a redescubrir el fuego, pero tampoco le vamos a pedir a una IA que piense por nosotros, que ya bastante atrofiados estamos. Por eso la skill te pregunta y te corrige, no te resuelve la vida.

Si querés el detalle con los papers (existen, lo juro), está en [`metodologia.md`](skills/dager-method/references/metodologia.md).

## Fuentes

Los videos de Dager de donde saqué ideas.

- [Cómo estudiar (pero bien)](https://www.youtube.com/watch?v=YQfRVo5UwOM)
- [Cómo recordar todo lo que leés](https://www.youtube.com/watch?v=6Xij6NcnqLc)
- [Cómo tomar apuntes (pero bien)](https://www.youtube.com/watch?v=_RD6Rqw-Sf8)
- [Cómo concentrarse (pero bien)](https://www.youtube.com/watch?v=xrZrvd--xyk)
- [Esta es la peor forma de tomar apuntes](https://www.youtube.com/watch?v=UPRxGk2Jpjo)
- [Cómo leer, pero bien](https://www.youtube.com/watch?v=F9NbEuEUUHw)
- [Usar mucha IA apaga partes de tu cerebro](https://www.youtube.com/watch?v=nIR95vS5Cnk)
- [4 ideas clave para aprender a programar](https://www.youtube.com/watch?v=NaRmvm8dq-M)

## Licencia

[MIT](LICENSE). Usala, rompela, cambiala y pasásela al boludo de al lado.
