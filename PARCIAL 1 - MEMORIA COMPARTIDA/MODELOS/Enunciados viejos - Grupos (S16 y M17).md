# Enunciados viejos — Grupos y barrera (S16 y M17)

> Dos ejercicios de `enunciados-viejos-memoria-compartida.pdf` con **el mismo molde**: grupos que se arman por orden de llegada y una barrera por grupo. Es lo que falló en el parcial del 5 de octubre (los viajes compartidos de a 4). Se hicieron el 22 y el 23 de noviembre para el recuperatorio.

| | M17 (monitores) | S16 (semáforos) |
|---|---|---|
| ¿Quién asigna el grupo? | Un contador en un monitor | **Un coordinador que atiende**, por orden de llegada |
| ¿Qué hacen después de juntarse? | Juegan 60 minutos | Trabajan hasta 345 unidades **y después** se juntan |
| Barrera | Al principio, una por cancha | **Al final**, una por grupo |
| Extra | — | El coordinador informa el que más unidades hizo |

---

# M17 — Canchas de paddle (monitores)

> Se debe modelar el funcionamiento de un complejo de canchas de paddle que posee **10 canchas**, donde acuden **40 personas** para jugar. Cuando una persona llega busca el número de cancha a la que debe ir y se dirige a ella. Cuando a una cancha han llegado las 4 personas, se juega el partido por 60 minutos y al terminar el mismo, se retiran. El número de cancha se asigna a los jugadores **de acuerdo al orden de llegada** (los 4 primeros a la cancha 1, los siguientes 4 a la 2 y así sucesivamente).

## Solución

```
Monitor Entrada {
  int llegados = 0;
  Procedure asignar(out int c) {
    c = llegados / 4 + 1;          // calcular ANTES de incrementar
    llegados++;
  }
}

Monitor Cancha[1..10] {
  int cant = 0;
  cond espera;
  Procedure llegar() {
    cant++;
    if (cant < 4) wait(espera);
    else signal_all(espera);
  }
}

Process Persona[id: 1..40] {
  int c;
  Entrada.asignar(c);
  Cancha[c].llegar();
  delay(60 minutos);               // juegan AFUERA del monitor
}
```

- **No hay coordinador:** nadie atiende a nadie. El orden de llegada es **aritmética** (un contador), y el monitor ya da la exclusión mutua.
- **`cond` sola con `signal_all`:** el último despierta a los 3 que esperan; no elige a quién.
- **Sin reset de `cant`:** cada cancha se usa una sola vez. Si se reusara (como en el parcial), va `else { signal_all(espera); cant = 0; }` **con llaves**.

## Lo que hubo que corregir (escrito de memoria, 22-nov)

**Bien:** la estructura completa: el contador en `Entrada`, el arreglo de monitores, `cond` sola, `signal_all` y el `delay` afuera.

| Error | Corrección |
|---|---|
| ⚠️ **`llegaron++` antes de `cancha = llegaron/4 + 1`** | Con eso la 4ª persona va a la cancha 2: **la cancha 1 queda con 3 y se traba**, y la 40ª va a la **cancha 11**. Calcular antes de incrementar |
| `else signal_all(esperar); cant = 0` sin llaves | El `cant = 0` se ejecuta siempre. Acá no rompe, pero en un caso con reset sí |
| `llegaron = 0;` | `int llegaron = 0;` |
| `Procedure asignar(out cancha: int)` | `Procedure asignar(out int cancha)`: lo otro es sintaxis de Ada |

> **Cómo detectar el off-by-one:** trazá **la primera persona y la del borde** (la 4ª y la última). Es el chequeo más rápido para cualquier cuenta con división.

---

# S16 — Empresa con coordinador y 3 grupos (semáforos)

> En una empresa hay **un coordinador y 30 empleados** que formarán **3 grupos de 10** empleados cada uno. Cada grupo trabaja en una sección diferente y debe realizar **345 unidades** de un producto. Cada empleado al llegar **se dirige al coordinador para que le indique el número de grupo** al que pertenece y una vez que conoce este dato comienza a trabajar hasta que se han terminado de hacer las 345 unidades correspondientes al grupo (**cada unidad es hecha por un único empleado**). Al terminar de hacer las 345 unidades **los 10 empleados del grupo se deben juntar para retirarse todos juntos**. El coordinador debe atender a los empleados **de acuerdo al orden de llegada** para darle el número de grupo (a los 10 primeros que lleguen se le asigna el grupo 1, a los 10 del medio el 2 y a los 10 últimos el 3). **Cuando todos los grupos terminaron** de trabajar el coordinador debe **informar el empleado que más unidades ha realizado** (si hubiese más de uno con la misma cantidad máxima debe informarlos a todos ellos). Existe una función `generar()` que simula la elaboración de una unidad de un producto.

> **Cómo se resolvió:** Lucas se trabó al plantearlo y la solución se explicó por etapas.

## El planteo: cuatro moldes en fila

| Frase | Molde |
|---|---|
| *"se dirige al coordinador para que le indique el grupo… por orden de llegada"* | **Coordinador** (cola + `hayPedido` + `listo[id]`). Acá el coordinador **sí atiende**: no alcanza con un contador |
| *"trabaja hasta las 345… cada unidad la hace un único empleado"* | **Bolsa de tareas** por grupo: contador compartido, reservar y después generar |
| *"los 10 se deben juntar para retirarse"* | **Barrera de 10**, una por grupo |
| *"cuando todos los grupos terminaron, el coordinador informa"* | El último de cada grupo hace `V(finGrupo)`; el coordinador hace **3** `P` |

## Solución

```
sem mutex = 1, hayPedido = 0, finGrupo = 0;
sem listo[1..30] = ([30] 0);
sem mutexG[1..3] = ([3] 1), barrera[1..3] = ([3] 0);
cola c;
int grupo[1..30], cantidad[1..30];
int hechas[1..3] = ([3] 0), llegaron[1..3] = ([3] 0);

Process Empleado[id: 1..30] {
  int g, mias = 0;
  // 1. pedir grupo
  P(mutex); push(c, id); V(mutex);
  V(hayPedido);
  P(listo[id]);
  g = grupo[id];
  // 2. trabajar (bolsa de tareas)
  P(mutexG[g]);
  while (hechas[g] < 345) {
    hechas[g]++;                 // reservo una unidad
    V(mutexG[g]);
    generar();                   // la hago AFUERA del mutex
    mias++;
    P(mutexG[g]);
  }
  V(mutexG[g]);
  cantidad[id] = mias;
  // 3. barrera del grupo
  P(mutexG[g]);
  llegaron[g]++;
  if (llegaron[g] == 10) {
    for k = 1 to 10 → V(barrera[g]);
    V(finGrupo);                 // sólo el ÚLTIMO de cada grupo avisa
  }
  V(mutexG[g]);
  P(barrera[g]);
}

Process Coordinador {
  int idE, max = -1;
  for i = 0 to 29 {
    P(hayPedido);
    P(mutex); pop(c, idE); V(mutex);
    grupo[idE] = i / 10 + 1;     // 0..9 → 1 · 10..19 → 2 · 20..29 → 3
    V(listo[idE]);
  }
  for i = 1 to 3 → P(finGrupo);
  for i = 1 to 30 → if (cantidad[i] > max) max = cantidad[i];
  for i = 1 to 30 → if (cantidad[i] == max) print(i);   // todos los empatados
}
```

## Por qué cada cosa

- **`i` es el turno de atención.** La cola es FIFO, así que el turno es el orden de llegada. Arranca en 0: `i = 9` → grupo 1, `i = 10` → grupo 2. Sin off-by-one.
- **`grupo[idE]` sin mutex:** lo escribe sólo el coordinador, **antes** del `V(listo[idE])`; el empleado lo lee después de despertarse.
- **Reservar antes de `generar()`:** si se incrementara después, dos empleados podrían ver `hechas = 344` y se harían 346 unidades.
- **`generar()` afuera del mutex:** si no, el grupo trabaja de a uno.
- **Un mutex por grupo:** los grupos no comparten nada; no tienen por qué esperarse.
- **El `V` después del `while`:** el último `P(mutexG[g])` sale del `while` con el mutex tomado.
- **`cantidad[id]` sin mutex:** cada empleado escribe su propia posición.
- **Una barrera por grupo:** con una sola, los `V` de un grupo los podría consumir alguien de otro. El `V` no tiene destinatario.
- **Sólo el último avisa con `V(finGrupo)`:** si avisaran los 30, el coordinador seguiría con los primeros 3 que terminen (incluso del mismo grupo) y leería `cantidad[]` mientras otros todavía trabajan.
- **Dos pasadas al final:** la primera busca el máximo y la segunda imprime a todos los que lo alcanzaron.

## Dudas que surgieron

**¿El coordinador espera a los 30 para empezar?** No. Atiende **de a uno**: el primero que llega recibe el grupo 1 y se pone a trabajar mientras el coordinador atiende al segundo. Se asume que llegan los 30 porque lo fija el enunciado (`Empleado[id: 1..30]`).

**¿El segundo `for` del coordinador no empieza hasta que termina el primero?** Sí, y no es un problema. Si un grupo termina antes, su `V(finGrupo)` **queda guardado**: el semáforo es un contador, y cuando el coordinador haga el `P`, pasa directo. **Esa es la diferencia con monitores**, donde un `signal` sin nadie en el `wait` se pierde.

**¿Los rápidos esperan a los lentos?** Sólo al final, en la barrera, porque lo pide el enunciado. Durante el trabajo no: los rápidos sacan más unidades de la bolsa. Un empleado muy lento puede llegar con `hechas[g] = 345`, hacer 0 unidades e ir directo a la barrera.
