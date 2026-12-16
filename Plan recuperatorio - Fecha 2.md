# Plan del recuperatorio — Fecha 2 (lunes 30 de noviembre)

> **Cerrado.** La Fecha 2 ya pasó y la materia se retoma en 2027. Los ejercicios que tomaron están en [Recuperatorio 2026 - Resuelto](Recuperatorio%202026%20-%20Resuelto.md).

> Armado el 19 de noviembre. Supone que se recuperan **los dos temas**: Memoria Compartida (semáforos y monitores) y Memoria Distribuida (PMA/PMS y Ada).
> **Si al final hay que recuperar uno solo, los días del otro tema pasan al que queda.**

## Antes de empezar: confirmar con la cátedra
- **¿Se pueden rendir los dos temas el mismo día?** ¿En el mismo horario, o uno después del otro?
- **¿Cuánto tiempo hay?** Con 4 ejercicios (2 de cada tema), el tiempo es lo que más aprieta.

## Lo que falló en los dos parciales

| Parcial | Ejercicio | Qué falló |
|---|---|---|
| Memoria Compartida (5-oct) | Monitores: viajes compartidos de a 4 | **No reconoció el molde de grupos/barrera**: lo planteó como coordinador |
| Memoria Distribuida (12-nov) | Ada: castillo inflable con peso y prioridad | **Entrar → usar → salir:** no sabía dónde va el `delay`. Era el **ejercicio 1 de la Práctica 5** (el puente con peso), que ya estaba hecho |

> **El patrón se repite:** en los dos casos el molde ya se había visto y **no se reconoció bajo otros sustantivos**. Por eso cada día arranca con el planteo de 2 minutos.

## Cómo es cada día (≈ 1 h 30)

1. **2 minutos de planteo, sin código:** procesos, mecanismo y **un molde por frase**.
2. **Un ejercicio completo**, en papel y con cronómetro (40 minutos).
3. **Un planteo extra** de otro ejercicio (5 minutos).
4. **Mandás las fotos** y lo corrijo.

Los ejercicios de Memoria Compartida son de `PARCIAL 1 - MEMORIA COMPARTIDA/enunciados-viejos-memoria-compartida.pdf` (**S** = semáforos, **M** = monitores). Los de Memoria Distribuida son de `PRACTICA/Enunciado Practica 5 Rendezvous ADA.pdf` y `PRACTICA/Practica Repaso MD.pdf`.

## Calendario

| Día | Tema | Ejercicio completo | Planteo extra | Qué entrena |
|---|---|---|---|---|
| **Jue 19** | MD | **Reescribir el parcial del 12** (castillo y votación) sin mirar la solución | — | Entrar, `delay` afuera, salir · Admin con cola en PMS |
| **Vie 20** | MC | **M17** (10 canchas de paddle, monitores) | S16 | **Grupos y barrera**: lo que falló el 5 de octubre |
| **Sáb 21** | MD | **Ada 6** (playa: equipos de 4) | Ada 1 (puente con peso) | Grupos en Ada · recurso con capacidad |
| **Dom 22** | MC | **S2** (micro con vendedor, semáforos) | M18 | **Coordinador** con semáforos |
| **Lun 23** | MD | **Repaso MD: los 3 de pasaje de mensajes** (uno completo, dos en planteo) | — | PMA con M3/M4 · PMS con orden de llegada |
| **Mar 24** | MC | **M10** (mirador, prioridad para mayores de 60) | S9 | **Prioridad** con monitores · PtB |
| **Mié 25** | MD | **Ada 4** (médico de guardia: timeout y prioridad) | Repaso MD: un Ada | `select ... or delay` · `'count` |
| **Jue 26** | MC | **Simulacro MC**: S18 + M23, 2 horas, cronometrado | — | Un ejercicio de cada mecanismo, como el parcial |
| **Vie 27** | MD | **Simulacro MD**: un PM + un Ada que no hayas visto, 2 horas | — | Lo mismo para distribuida |
| **Sáb 28** | Los dos | **Corrección de los simulacros** y repaso de las hojas: `Moldes - Semaforos/Monitores`, `Ayuda memoria - Parcial MD`, `Hoja de sintaxis` | — | Errores frecuentes y sintaxis |
| **Dom 29** | — | **Descanso.** A lo sumo, hojear las ayudas memoria. La noche antes no se estudia | — | — |
| **Lun 30** | | **Fecha 2** | | |

> **Ajuste del 22 de noviembre:** el viernes 20 y el sábado 21 no se pudo avanzar. Se recupera así: **domingo 22**, M17 + Ada 6; **lunes 23**, S2 + los 3 de pasaje de mensajes del Repaso MD. Desde el martes 24, el calendario sigue igual. El parcial del 12 reescrito quedó en `PARCIAL 2 - MEMORIA DISTRIBUIDA/MODELOS/Parcial 2026 - Resuelto.md`.

**Si un día no da el tiempo:** se saltea el planteo extra, nunca el ejercicio completo. Los simulacros (jueves 26 y viernes 27) no se saltean.

## Las reglas que más se olvidaron

- **La operación larga va afuera:** en monitores, entre `Entrar()` y `Salir()`; en Ada, **entre dos llamadas a entries**; en PM, después de recibir la respuesta. **Nunca adentro del `accept` ni del procedimiento del monitor.**
- **"Se juntan de a K" o "cuando llegan todos" es barrera, no coordinador.** La pregunta: *¿alguien atiende o le entrega algo a otro?*
- **¿Quién es la fila?** En PMA, el canal; en Ada, la cola del entry; en PMS no hay, así que **la arma un Admin**.
- **Seguí cada id con el dedo** desde quien lo manda hasta quien lo usa para responder.
