# dager-method

Una skill para Claude que armé para dejar de estudiar como el orto.

Estudio Ingeniería en Sistemas y hasta hace poco mi método era este. Poco y nada durante la cursada, y en las semanas antes del parcial horas y horas sentado resolviendo ejercicios y mirando clases. Terminaba quemado y el resultado no tenía nada que ver con todo lo que le había metido. Ganas no me faltaban, estaba estudiando mal.

Así que me puse a ver los videos de [Dager](https://www.youtube.com/@DotDager) sobre cómo estudiar, crucé lo que dice con la investigación que él mismo cita y lo convertí en algo que Claude pueda aplicar conmigo en cualquier materia. La fui ajustando mientras preparaba mis parciales, así que todo lo que está acá lo probé en carne propia.

Dager arranca su video de cómo estudiar avisando que, hable de lo que hable, siempre va a tener ["un chiste de pitos para hacer y un libro para recomendar"](https://www.youtube.com/watch?v=YQfRVo5UwOM&t=1s). Este README respeta la tradición.

> Esto no es de Dager ni lo hizo él. Es un proyecto mío basado en lo que cuenta en sus videos. Las ideas buenas son suyas, y si algo quedó mal explicado es culpa mía. Al final están los videos, miralos que son mejores que esto.

## Qué hace

No hace falta llamarla por el nombre. Le decís a Claude algo como "tengo parcial de Física el 20", "tomame examen de la unidad 3" o "qué repaso hoy" y se activa sola.

- **Te arma el plan de una materia.** Primero te pregunta cómo es el examen, cuándo es, qué temas entran, cuánto tiempo tenés y qué material hay. Si tenés parciales viejos se fija qué temas toman más y cómo los preguntan, y prioriza por eso y no por lo que vos sentís que sabés. Si faltan menos de dos semanas te arma un plan de emergencia día por día y te dice sin vueltas que va a rendir menos.
- **Te guía una sesión de estudio.** Arranca haciéndote acordar lo de la vez anterior, sigue con ejercicios nuevos y cierra con un repaso sin mirar y unas preguntas para la próxima. Si se te corta el día, seguís desde donde quedaste.
- **Te toma examen.** Una pregunta por vez, y no te dice la respuesta hasta que contestes. También te puede guardar preguntas para hacértelas otro día sin avisar, mezcladas con otras para que no te des cuenta.
- **Te corrige con puntaje.** Ejercicios, diagramas o respuestas, con nota parcial y el porqué de cada punto que te saca. Si le discutís una corrección la revisa contra la consigna, no contra lo que dijo antes.
- **Te destraba sin resolverte el ejercicio.** Te tira la pista más chica que te sirva. Si igual querés la solución te la da, es tu decisión.
- **Te dice qué repasar hoy** según tus errores y las preguntas que te tocan.
- **Te explica por qué estudiás un montón y no te rinde.**

Si le das permiso, lleva el seguimiento de cada materia en `~/estudio/<materia>/` con el plan, las preguntas de repaso, el registro de errores y las dudas pendientes. Así podés seguir en otra conversación sin explicarle todo de nuevo.

## Cómo instalarla

### En Claude Code

Adentro de Claude Code ponés:

```
/plugin marketplace add Vuadens/dager-method
/plugin install dager-method@dager-method
```

Para traer las actualizaciones, `/plugin marketplace update dager-method`.

Si preferís hacerlo a mano, copiá la carpeta `skills/dager-method` en `~/.claude/skills/`.

### En claude.ai (web o app)

1. Bajate `dager-method.skill` de la última versión en [Releases](https://github.com/Vuadens/dager-method/releases/latest).
2. En Claude andá a Configuración, a la parte de skills, y subilo.

### Ojo antes de usarla

Al final de [`SKILL.md`](skills/dager-method/SKILL.md) hay una sección que se llama "Preferencias de este estudiante". Son mis manías, como nada de emojis, diagramas siempre en draw.io, una carpeta por día y cosas así. Si no te sirven, borrala o cambiala por las tuyas.

## Lo que le robé a Dager

Tranqui que no lo voy a explicar en términos de glory holes como hace él con la [inyección de dependencias](https://www.youtube.com/watch?v=UPRxGk2Jpjo&t=260s), aunque reconozco que se entiende.

**Sacar las cosas de la cabeza en vez de volver a leerlas.** Releer, subrayar o volver a ver la clase te hace sentir que sabés porque reconocés todo. Pero reconocer no es poder hacerlo solo, y lo que fija es intentar acordarte sin mirar. Dager lo explica con el momento en que rebobinás un video para ver si lo entendiste y en realidad te estás preguntando ["qué dijo este pelotudo?"](https://www.youtube.com/watch?v=6Xij6NcnqLc&t=164s). Esa es la pregunta que te hace aprender. Lo de leer en serio lo resume así: ["lo que a mí más me sirve desde siempre es la lectura activa. Para pasiva ya está tu hermana"](https://www.youtube.com/watch?v=YQfRVo5UwOM&t=352s).

**Su método para leer.** Agarrás un pedazo de unos 20 minutos, lo mirás por arriba y te anotás preguntas, lo leés, cerrás todo y escribís lo que entendiste con tus palabras. Al final de la sesión te armás un cuestionario para la próxima. Podés usar flashcards o una app, ["pero si sos un paja como yo"](https://www.youtube.com/watch?v=6Xij6NcnqLc&t=525s) te hacés el cuestionario para tu yo del futuro y listo.

**El boludo de al lado.** Es su técnica para tomar apuntes. Hacés de cuenta que ["el boludo de al lado se distrajo y te está preguntando 'che, qué dijeron?'"](https://www.youtube.com/watch?v=_RD6Rqw-Sf8&t=396s) y anotás lo que le explicarías, que como dice él, por el nombre ya te imaginás que no es el más brillante de la clase. La versión casera es explicarle temas técnicos a tus gatos, que a los suyos ["les encanta"](https://www.youtube.com/watch?v=YQfRVo5UwOM&t=459s).

**No copiar la clase palabra por palabra.** Si transcribís todo lo que dice el profe ["lo único que te vas a llevar de esa clase es una tendinitis"](https://www.youtube.com/watch?v=_RD6Rqw-Sf8&t=142s). Eso es transcribir verbatim, ["o vergatín para los más golosos de la audiencia"](https://www.youtube.com/watch?v=UPRxGk2Jpjo&t=452s). Y repetir una transcripción tampoco sirve, porque ["si estás repitiendo espaciadamente una transcripción poronga, lo que vas a recordar es poronga"](https://www.youtube.com/watch?v=_RD6Rqw-Sf8&t=802s). Subrayar está bien si pensás, el problema es ["usar 15 resaltadores por libro y no entender una garcha"](https://www.youtube.com/watch?v=_RD6Rqw-Sf8&t=192s).

**Ejemplos y analogías propias.** Para entender algo nuevo lo conectás con algo que ya sabés, creando ["ejemplos o analogías, anal o guías, cualquiera de los dos"](https://www.youtube.com/watch?v=_RD6Rqw-Sf8&t=334s). También podés dibujar tu propio diagrama del tema, y si se lo mandás y ["es una garcha o no tiene suficientes formas fálicas"](https://www.youtube.com/watch?v=YQfRVo5UwOM&t=425s) te hace bullying en stream.

**Intentar antes de mirar la solución.** Hacer el ejercicio, romperlo, equivocarte. Y si un libro te queda grande, ["no es que seas tonto, es que te faltan prerrequisitos"](https://www.youtube.com/watch?v=YQfRVo5UwOM&t=186s). Aunque en el video de concentración admite que ["a lo mejor sos un poco tonto"](https://www.youtube.com/watch?v=xrZrvd--xyk&t=194s), así que hay que considerar las dos.

**Concentrarse.** Las apps están hechas para ["garcharse tu cerebro y hacerte pagar el telo"](https://www.youtube.com/watch?v=xrZrvd--xyk&t=234s), y ["no le vas a ganar a TikTok, no le vas a ganar a Instagram ni al porno"](https://www.youtube.com/watch?v=YQfRVo5UwOM&t=253s). Lo que podés hacer es armarte un búnker sensorial con el celular en otra pieza, en no molestar y ["dejate de hinchar"](https://www.youtube.com/watch?v=YQfRVo5UwOM&t=326s), porque tu cerebro es single core. Él tiene una [lucecita](https://www.youtube.com/watch?v=YQfRVo5UwOM&t=305s) que solo prende cuando estudia, para que la cabeza asocie esa luz con estudiar. Si te querés distraer que sea con timer, cinco minutos de TikTok y volvés, pero ["no te pongas un silloncito de la distracción con snacks y un cafecito"](https://www.youtube.com/watch?v=xrZrvd--xyk&t=385s). Y si te cuesta, buscate alguien que te controle, un accountability partner, o como dice él, ["hablá español, culo roto"](https://www.youtube.com/watch?v=xrZrvd--xyk&t=411s).

**La IA va después.** Primero leés la fuente vos y recién ahí usás ChatGPT o Claude para discutir lo que entendiste o pedirle ejercicios. Según Dager esa es ["la forma clave, boludo, de usar la inteligencia artificial para estudiar"](https://www.youtube.com/watch?v=nIR95vS5Cnk&t=1946s), y le parece tan bien que ["se me para la [censurado] porque me siento convalidado"](https://www.youtube.com/watch?v=nIR95vS5Cnk&t=1906s). Por eso la skill está hecha para preguntarte y corregirte, no para pensar por vos.

## Donde no le hice caso

Para Dager la repetición espaciada es ["la cerecita del postre"](https://www.youtube.com/watch?v=_RD6Rqw-Sf8&t=810s) y en general ni se gasta. Tiene sentido, él no estudia todo la semana antes del examen.

Yo sí. Y si estudiás a los atracones, repartir el estudio en el tiempo no es la cereza, es el postre entero. Es de lo más sólido que hay en la investigación sobre cómo aprendemos. Por eso en la skill va primero y tiene un calendario fijo, cada pregunta vuelve a los 2, 5, 10 y 17 días y si la pifiás arranca de nuevo.

Lo otro que agregué yo es dormir. Dager no habla de eso, pero quedarte de madrugada antes de un parcial es cambiar horas de sueño, que es cuando se fija lo que estudiaste, por horas que rinden poco. Igual él tiene una regla que me sirve para esto: ["a la cama se va a dormir"](https://www.youtube.com/watch?v=xrZrvd--xyk&t=303s), con el celular afuera.

Todo el detalle, con los papers que cita Dager, está en [`metodologia.md`](skills/dager-method/references/metodologia.md).

## Más joyitas

No entraron arriba pero era un crimen dejarlas afuera.

- ["Si me permitís ponerme freudiano por un momento, creo que mi afición con los libros tiene que ver con que subconscientemente me quiero garchar a mi vieja. Tampoco tan freudiano."](https://www.youtube.com/watch?v=YQfRVo5UwOM&t=90s)
- ["Llegamos más o menos al 50% del video, es decir, que acá es donde estadísticamente te vas."](https://www.youtube.com/watch?v=xrZrvd--xyk&t=150s)
- ["No sé si está ganando TikTok, estoy ganando yo desde YouTube o está ganando el porno, pero definitivamente sé que vos estás perdiendo."](https://www.youtube.com/watch?v=xrZrvd--xyk&t=218s)
- El celular en la mesa ["está literalmente a un botón de convertirse en moléstame y decime Marta"](https://www.youtube.com/watch?v=xrZrvd--xyk&t=262s).
- ["Si llegaste hasta esta parte del video, lo más probable es que ya tengas la mayoría de la información que tenía para dar, e idealmente mayoría de edad."](https://www.youtube.com/watch?v=YQfRVo5UwOM&t=471s)
- Sobre por qué le gusta Nicholas Carr, que agarra una tesis sencilla y la hace parecer mucho más complicada, ["entonces me representa mucho este libro, porque esa es mi mayor habilidad"](https://www.youtube.com/watch?v=nIR95vS5Cnk&t=125s).
- ["Yo no voy a aprender cómo descubrir el fuego desde cero, boludo. Ya está el fuego."](https://www.youtube.com/watch?v=nIR95vS5Cnk&t=397s)
- ["Mirá, lo resalté. Qué groso que soy, la tengo grande, eh… promedio."](https://www.youtube.com/watch?v=nIR95vS5Cnk&t=428s)
- ["A mí me chupa un huevo ser bueno escribiendo a mano. Me meto un lápiz en el [censurado] y escribo con el teclado, boludo, como Dios manda."](https://www.youtube.com/watch?v=nIR95vS5Cnk&t=734s)
- Aprender mejor no es solo para ["chuparle mejor la [censurado] al profesor"](https://www.youtube.com/watch?v=UPRxGk2Jpjo&t=2224s), es para tener tiempo para ["clavarte una paja o jugarte un LOL"](https://www.youtube.com/watch?v=UPRxGk2Jpjo&t=2224s).
- ["Mi favorita sigue siendo la pija, pero en cuanto a aplicaciones de tomar notas, OneNote."](https://www.youtube.com/watch?v=UPRxGk2Jpjo&t=3107s)
- El cierre del video de apuntes: ["Y por supuesto no hablamos de tu vieja, que es un tema muy pero muy importante."](https://www.youtube.com/watch?v=_RD6Rqw-Sf8&t=835s)

## Los videos

- [Cómo estudiar (pero bien)](https://www.youtube.com/watch?v=YQfRVo5UwOM)
- [Cómo recordar todo lo que leés](https://www.youtube.com/watch?v=6Xij6NcnqLc)
- [Cómo tomar apuntes (pero bien)](https://www.youtube.com/watch?v=_RD6Rqw-Sf8)
- [Cómo concentrarse (pero bien)](https://www.youtube.com/watch?v=xrZrvd--xyk)
- [Esta es la peor forma de tomar apuntes](https://www.youtube.com/watch?v=UPRxGk2Jpjo)
- [Cómo leer, pero bien](https://www.youtube.com/watch?v=F9NbEuEUUHw)
- [Usar mucha IA apaga partes de tu cerebro](https://www.youtube.com/watch?v=nIR95vS5Cnk)
- [4 ideas clave para aprender a programar](https://www.youtube.com/watch?v=NaRmvm8dq-M)

Las frases salen de los subtítulos automáticos de YouTube. Les corregí la ortografía y nada más, y cada una tiene el link al minuto donde la dice.

## Licencia

[MIT](LICENSE). Usala, cambiala y pasásela a quien quieras.
