# Director de proyecto

Una skill para Claude, en español, para sacar adelante proyectos grandes con varios hilos o agentes. Tú pones la meta y decides lo importante. Claude reparte el trabajo, conecta las piezas, las revisa y te cuenta solo lo que necesitas saber.

Gratis y abierta. Úsala, cámbiala y compártela.

*A Claude skill, written in Spanish, for running large projects with several agents while the owner only makes the decisions that matter. Free, MIT licensed.*

## Qué cambia cuando la usas

- **Pregunta menos.** Busca primero en archivos y memoria. Te guarda a ti pagar, publicar, contactar con otros y lo que no se puede deshacer.
- **Prueba antes lo que puede tirar el plan.** Busca la suposición más peligrosa y la comprueba en pequeño.
- **Cada pieza tiene un responsable** y la revisa alguien distinto de quien la hizo.
- **Lo que ya existe va primero.** Se arreglan los fallos conocidos antes de añadir, y si algo sale peor que antes, no se entrega.
- **Te habla corto.** El resultado, una decisión como mucho y lo que no está comprobado. Si preguntas cómo va, te da una nota del 1 al 1000 de cómo está ahora mismo, recién comprobada. La meta es siempre 1000: si baja, te dice qué falla y lo arregla antes de añadir nada.
- **Te avisa sin que preguntes.** Mientras hay trabajo en marcha, cada 10 minutos lo revisa y te cuenta en pocas líneas cómo va y si necesita algo de ti. Para cuando termina o cuando solo te espera a ti. Hace falta que tu Claude pueda programar avisos.

## Ejemplo

Le pides: «Quiero abrir la tienda en internet la semana que viene. Encárgate tú.» Cuando hay algo que contar, el mensaje se parece a este:

> La tienda ya funciona de principio a fin con ocho productos.
> **Necesito una decisión:** ¿abrimos el martes con esos ocho o el viernes con los doce? Yo abriría el martes.
> Falta probarla en un móvil antiguo. Lo hago mañana.

## Instalar

**En Claude (web o escritorio).** Abre [`director-de-proyecto.zip`](director-de-proyecto.zip) y descárgalo sin descomprimir. En la barra lateral entra en *Plugins*, pulsa *Add* y después *Upload plugin*. Si en tu cuenta aparece *Customize*, ve a *Customize > Skills*, pulsa *+*, *Create skill* y *Upload a skill*. Necesitas tener activada la creación de archivos en los ajustes. [Ayuda oficial](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

**En Claude Code:**

```
claude plugin marketplace add alkalo/director-de-proyecto
claude plugin install director-de-proyecto@director-de-proyecto
```

Después, pide lo que necesitas con normalidad. Si no se activa sola, di «usa director de proyecto».

## Cuándo te conviene otra

No compite con nadie. Hay trabajos muy buenos, y según lo que hagas te irá mejor uno de estos:

| Si lo que necesitas es… | Mira |
| --- | --- |
| Programar con disciplina: plan, pruebas primero y revisión de cada tarea | [Superpowers](https://github.com/obra/superpowers) |
| Llevar un proyecto de software por fases, de la idea a la entrega | [GSD Core](https://github.com/open-gsd/gsd-core) |
| No perder el hilo en una sesión larga | [Planning with Files](https://github.com/othmanadi/planning-with-files) |
| Que cada corrección de código se convierta en una regla para la siguiente | [Compound Engineering](https://github.com/EveryInc/compound-engineering-plugin) |
| Varios agentes hablando entre sí en Claude Code | [Agent teams](https://code.claude.com/docs/en/agent-teams), función experimental |

Esta encaja cuando el proyecto no es solo código, hay varias piezas a la vez y quien manda no es técnico o tiene poco tiempo. Para una tarea pequeña no hace falta ninguna.

## Qué hemos probado y qué no

Con Claude Opus 5.6, en proyectos inventados, con el criterio escrito antes de empezar y evaluadores que no sabían qué respuesta llevaba la skill.

| Dos proyectos reservados, dos veces cada uno | Sin skill | Con la penúltima versión |
| --- | --- | --- |
| Puntos conseguidos | 41 de 48 | 48 de 48 |
| Los mismos, sin contar la brevedad | 41 de 44 | 44 de 44 |
| Palabras por mensaje al dueño, de media | 171 | 100 |

La mejora clara es la brevedad. En lo demás, Claude ya lo hace bien por su cuenta y la diferencia es pequeña.

Lo que esto **no** demuestra:

- Son pocas pruebas, cortas y con un solo modelo. No se ha medido en proyectos de semanas.
- El criterio lo escribió quien escribió la skill, así que la favorece.
- La versión publicada añade unos retoques posteriores, para que al resumir no calle riesgos. Se comprobaron en otros tres proyectos, sin evaluador independiente. La norma de decir cómo va el proyecto se probó después en dos casos más, antes de fijar la nota del 1 al 1000. Ni esa nota ni la norma de elegir modelo y esfuerzo se han medido.
- No se ha medido con qué frecuencia se activa sola.
- La revisión cada 10 minutos es nueva en la 1.1.0 y todavía no se ha medido.

Si la usas y algo falla, abre una incidencia y cuenta qué esperabas y qué pasó.

## De dónde salen las ideas

El texto es propio. Varias ideas ya las explicaban otros, y merecen que se les lea:

- Encargos con objetivo, límites y forma de entrega: [cómo montó Anthropic su sistema de varios agentes](https://www.anthropic.com/engineering/multi-agent-research-system).
- Una aprobación contada por otro agente no vale: [Agent teams](https://code.claude.com/docs/en/agent-teams).
- Notas en archivos para sobrevivir a los cortes: [Planning with Files](https://github.com/othmanadi/planning-with-files).
- Que revise alguien distinto de quien lo hizo: [Superpowers](https://github.com/obra/superpowers).
- Aprender de cada vuelta: [Compound Engineering](https://github.com/EveryInc/compound-engineering-plugin).

## Licencia

[MIT](LICENSE): puedes usarla, cambiarla y compartirla, también en trabajos de pago, si conservas el aviso.
