# Parcial Práctico de MC — 1ra fecha — Tema 2 (rendido el 05/10/2026)

> Foto del enunciado: `../Parcial 1- 1ra fecha 2026 - Tema 2.jpg`. Igual que en 2022, fueron **dos ejercicios**: uno con semáforos y otro con monitores.

---

# Ejercicio 1 — SEMÁFOROS

> Existen **N bandas** que deben usar la sala de ensayo de una escuela de música. La sala sólo puede ser usada **por una banda a la vez**, dando **prioridad de acuerdo con la antigüedad** de la banda (cuando la sala está libre la debe usar la banda con más años de trayectoria entre las que están esperando). Implemente una solución con **SEMÁFOROS** que considere **únicamente procesos Banda**. *Nota: la función `obtenerAntiguedad(i)` retorna la antigüedad para la banda i.*

## Cómo se reconoce

| Frase | Molde |
|---|---|
| *"por una banda a la vez"* | Recurso escaso → alguien espera a que otro libere |
| *"únicamente procesos Banda"* | **Prohíbe el coordinador** → Passing the Baton |
| *"prioridad de acuerdo con la antigüedad"* | Cola ordenada (`insertarOrdenado`) |

**Passing the Baton con prioridad.**

## Solución

```
// PRECONDICIONES: N bandas; la sala arranca libre y la cola vacía

sem mutex = 1;
sem espera[N] = ([N] 0);       // el V lo hace OTRA banda al liberar → arranca en 0
bool libre = true;
colaOrdenada fila;             // ordenada por antigüedad, mayor primero

Process Banda[id: 0..N-1] {
  int ant = obtenerAntiguedad(id);   // afuera del mutex: no toca nada compartido
  int sig;

  // --- pedir la sala ---
  P(mutex);
  if (libre) {
    libre = false;
    V(mutex);
  } else {
    fila.insertarOrdenado(id, ant);  // me encolo por antigüedad
    V(mutex);                        // suelto el mutex ANTES de dormirme
    P(espera[id]);                   // espero que me la ENTREGUEN
  }

  UsarSala();

  // --- liberar la sala ---
  P(mutex);
  if (fila.esVacia())
    libre = true;                    // nadie espera: queda libre
  else {
    fila.pop(sig);                   // la de más antigüedad
    V(espera[sig]);                  // se la entrego directo (libre sigue en false)
  }
  V(mutex);
}
```

## Lo que se corrige

1. `espera[N]` arranca en 0, uno por banda, indexado por `[id]`.
2. `V(mutex)` **antes** de `P(espera[id])`. Si no, hay deadlock.
3. **El recurso se entrega, no se libera:** si hay alguien en la fila, `libre` queda en `false`. Si no, otra banda que llega se cuela y saltea la prioridad.
4. La prioridad vive en la cola ordenada, no en el semáforo.
5. `obtenerAntiguedad` va fuera del mutex.

## Lo que hice ✅

Lo mismo, con `insertarEnColaOrdenada(cola, id, a)` y la antigüedad calculada antes del push. **Bien.**

---

# Ejercicio 2 — MONITORES

> Una aplicación de viajes compartidos junta pasajeros **de a 4** antes de salir. Existen **P pasajeros (P múltiplo de 4)**. Cada pasajero se anota en la aplicación, y **en cuanto se completan 4 anotados**, entonces forman un grupo y suben al auto para salir de viaje (el viaje dura un **tiempo fijo de 30 min**). Al terminar el viaje, los 4 pasajeros del grupo se bajan. Implemente una solución usando **MONITORES**. *Nota: maximizar la concurrencia.*

## Cómo se reconoce

| Frase | Molde |
|---|---|
| *"junta pasajeros de a 4"*, *"en cuanto se completan 4"* | **Formación de grupos = barrera por grupo** |
| *"maximizar la concurrencia"* | El `delay` del viaje va **fuera** del monitor |

> **Coordinador o barrera: la pregunta que los distingue.**
> **¿Alguien atiende o le entrega algo a otro?** Si sí (un empleado, una estación, un dato que va y vuelve), es **coordinador**. Si no, y se esperan entre ellos ("cuando se completan 4", "cuando llegan todos"), es **barrera**.
> Acá nadie atiende a nadie y no viaja ningún dato. La "aplicación" es el monitor mismo, no un proceso.

## Solución

```
// PRECONDICIONES: P pasajeros, P múltiplo de 4; autos ilimitados (el enunciado no los limita)

Monitor App {
  int cant = 0;
  cond grupo;

  Procedure anotarse() {
    cant++;
    if (cant < 4)
      wait(grupo);           // espero a completar el grupo
    else {
      signal_all(grupo);     // el 4º despierta a los otros 3
      cant = 0;              // reset para el próximo grupo
    }
  }
}

Process Pasajero[id: 1..P] {
  App.anotarse();
  delay(30 min);             // el viaje, FUERA del monitor
  // se baja
}
```

## Por qué funciona

- **Hay varios grupos viajando a la vez.** El grupo 1 suelta el monitor antes de viajar y el contador ya está en 0, así que el grupo 2 se forma mientras el 1 viaja.
- **Alcanza con `if` y no hace falta `while`.** Con `signal_all`, los 3 despertados salen de la cola de `grupo` en ese momento. Si llega un 5º antes de que vuelvan a entrar al monitor, ese 5º arranca un grupo nuevo (`cant = 1`) y no se mezcla con ellos.
- **No hace falta una barrera para bajar:** los 4 arrancan juntos y el viaje dura 30 minutos fijos para todos.
- **Si el enunciado dijera "hay A autos"**, el auto pasaría a ser un recurso escaso y habría que agregar un segundo molde: el grupo espera un auto libre.

## Lo que hice ❌

Lo planteé como **coordinador**. Sabía que no cerraba, pero no recordé el molde de grupos. El enunciado no prohíbe procesos extra, así que un coordinador puede sumar puntos si:

1. usa monitores (no semáforos),
2. espera a tener 4 y los libera juntos,
3. deja el `delay` fuera del monitor,
4. no tiene deadlock ni señales perdidas.

**Lección para el recuperatorio:** la falla fue de reconocimiento, no de contenido. Era el molde de las 10 canchas de paddle del gimnasio. Lo que hay que entrenar es la distinción **coordinador o barrera**.

---

# Soluciones de la cátedra

> Fuente: `Parciales y soluciones anteriores/PConcu-2026---Soluciones-parcial-MC1.pdf` ("Posibles soluciones…", 5-10-26). La cátedra aclara que **no son las únicas correctas**. Abajo, cada una comparada con la nuestra.

## Tema 2 · Ej. 1 — Bandas con SEMÁFOROS

**Alternativa 1: es la misma que la nuestra**, línea por línea: `libre`, `pushOrdenado(cola, (id, antiguedad))`, `V(mutex)` antes de `P(espera[id])` y, al salir, `libre = true` sólo si la cola está vacía. ✅ Lo que hiciste en el parcial coincide.

**Alternativa 2: el mutex se pasa con el testigo.** Es Passing the Baton "puro":

```
P(mutex);
if (not libre) {
  pushOrdenado(cola, (id, antiguedad));
  V(mutex);
  P(espera[id]);           // al despertar, YA TENGO el mutex (me lo pasó quien salió)
}
libre = false;
V(mutex);
Ensayar();
P(mutex);
libre = true;
if (empty(cola)) V(mutex);
else { pop(cola, aux); V(espera[aux]); }   // NO suelta el mutex: se lo pasa al que despierta
```

- La que sale **no hace `V(mutex)`** si despierta a alguien: el que despierta sigue con el mutex tomado, pone `libre = false` y lo suelta él.
- Por eso no se cuela nadie aunque `libre` quede un instante en `true`: nadie más puede entrar al mutex en ese momento.
- **Conviene la alternativa 1:** es más fácil de escribir sin errores. La 2 sirve para reconocerla si aparece.

## Tema 2 · Ej. 2 — Viajes compartidos con MONITORES

La cátedra usa **dos monitores**: uno arma los grupos y otro, uno por grupo, hace el viaje.

```
Monitor ArmadoDeGrupo {
  int cant = 0, grupoActual = 0;
  cond pasajeros[P/4];                       // una cond por grupo

  procedure anotarse(var int miGrupo) {
    miGrupo = grupoActual;
    cant++;
    if (cant < 4) wait(pasajeros[miGrupo]);
    else { cant = 0; grupoActual++; signal_all(pasajeros[miGrupo]); }
  }
}

Monitor Viaje[0..P/4-1] {
  int cant = 0; cond pasajeros;

  procedure viajar() {
    cant++;
    if (cant < 4) wait(pasajeros);
    else { delay(30 min); signal_all(pasajeros); }   // ⚠️ el delay ADENTRO
  }
}

Process Pasajero[i: 1..P] {
  int miGrupo;
  ArmadoDeGrupo.anotarse(miGrupo);
  // subir al auto
  Viaje[miGrupo].viajar();
  // bajar del auto
}
```

**Qué cambia respecto de la nuestra:**

| | Nuestra | Cátedra |
|---|---|---|
| Armado del grupo | Un monitor, `cond` sola | Un monitor, **`cond` por grupo** + número de grupo como `var` |
| El viaje | `delay` del pasajero, **afuera** | Un monitor **por grupo**, con el `delay` **adentro** |
| Bajar juntos | No se modela (los 30 min son iguales para todos) | Segunda barrera: los 4 se bajan cuando el 4º termina el viaje |

**¿No era que el `delay` va afuera?** La regla existe para **no bloquear a otros** que necesitan el monitor. Acá `Viaje[g]` es **exclusivo de un grupo**: los otros 3 ya están en el `wait` y ningún otro grupo usa ese monitor, así que el `delay` adentro no frena a nadie. **En un monitor compartido, sigue yendo afuera.**

**¿La nuestra está bien?** Sí: es más simple y cumple el enunciado. La de la cátedra modela además que los 4 bajan **juntos**. Si en el recuperatorio pide "bajan todos juntos" o el viaje dura un tiempo **variable**, hace falta esa segunda barrera.

## Tema 1 (el otro tema) — para practicar

**Ej. 1 — Workers con SEMÁFOROS:** 10000 paquetes en una cola compartida, W workers analizan de a uno con `Clasificar(p)` (protocolo 0..15). Al final, uno informa la cantidad por protocolo y qué worker procesó más.

Es **bolsa de tareas + contadores + barrera final**, como el S16:
- `P(sem_cola)` → `while (not empty(paquetes))` → `pop` → `V(sem_cola)` → **`Clasificar` afuera** → `P(sem_cola)` al final de cada vuelta.
- **Un mutex por protocolo** (`sem_cont[16]`) para `contprot[protocolo]++`: dos workers con protocolos distintos no se esperan.
- `contworker[i]++` **sin mutex**: cada worker escribe su posición.
- **Barrera final:** contador con mutex; los primeros W−1 hacen `V(s_bar); P(s_dormir)`; **el último informa** y después despierta a los W−1. La cátedra aclara que dormirlos no es obligatorio: alcanza con que el último informe.

**Ej. 2 — Bandas con MONITORES:** la misma sala del Ej. 1 del Tema 2, con monitores. Es **Passing the Condition con prioridad**:

```
Monitor Sala {
  int usando = 0, esperando = 0;
  cond colas[N];
  Queue espera;                              // ordenada por antigüedad

  procedure pedir(int id, int antiguedad) {
    if (usando > 0) { esperando++; pushOrdenado(espera, (antiguedad, id)); wait(colas[id]); }
    else usando++;
  }
  procedure liberar() {
    if (esperando > 0) { id = popMax(espera); esperando--; signal(colas[id]); }
    else usando--;                           // usando NO baja si se la paso a otro
  }
}

Process Banda[i: 1..N] {
  Sala.pedir(i, obtenerAntiguedad(i));
  Ensayar();                                 // afuera del monitor
  Sala.liberar();
}
```

- **`cond` arreglo** porque el que libera **elige** a quién despertar (el más antiguo).
- **`if` y no `while`**: es Passing the Condition. El que despierta ya tiene la sala, porque `usando` nunca bajó.
- Es **la traducción exacta** de la versión con semáforos: `libre` ↔ `usando`, `espera[id]` ↔ `colas[id]`, `V` ↔ `signal`.
