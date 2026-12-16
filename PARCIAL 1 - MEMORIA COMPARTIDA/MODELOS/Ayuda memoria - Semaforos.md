# Ayuda memoria — Semáforos

> Versión de una hoja, para releer antes de escribir. El detalle está en [Moldes - Semaforos](Moldes%20-%20Semaforos.md).

## Lo básico

```
sem mutex = 1;              // exclusión mutua: arranca en 1
sem espera = 0;             // para dormir a alguien: arranca en 0
sem listo[N] = ([N] 0);     // uno por proceso, para despertar a uno en particular

P(s);   // si s > 0 resta 1 y sigue; si s == 0 se duerme
V(s);   // suma 1, o despierta a uno que estaba dormido en s
```

## La diferencia con monitores

| Monitor | Semáforos |
|---|---|
| La exclusión mutua es **automática** | La ponés **vos**: `P(mutex) … V(mutex)` alrededor de toda variable compartida |
| `signal` sin nadie esperando **se pierde** | `V` **no se pierde**: queda guardado, y el próximo `P` pasa directo |
| `wait(c)` libera el monitor solo | **Antes de dormirte, soltá el mutex:** `V(mutex); P(espera);` |
| `signal_all(c)` | **No existe:** un `V` por cada proceso, con un `for` |

## Molde 1 — Barrera de K

```
sem mutex = 1, barrera = 0;  int cant = 0;

P(mutex);
cant++;
if (cant == K)
  for i = 1 to K → V(barrera);    // el último abre para los K, incluido él
V(mutex);
P(barrera);                       // afuera del mutex
```

## Molde 2 — Grupos de a K por orden de llegada

```
sem mutex = 1;  sem barrera[G] = ([G] 0);
int llegados = 0, cant[G] = ([G] 0);

P(mutex);
g = llegados / K;                 // calcular ANTES de incrementar
llegados++;
cant[g]++;
if (cant[g] == K)
  for i = 1 to K → V(barrera[g]);
V(mutex);
P(barrera[g]);
```

**Una barrera por grupo**, porque el `V` no tiene destinatario: con una sola, se lo podría llevar alguien de otro grupo.

## Molde 3 — Coordinador (alguien atiende a otros)

```
sem mutex = 1, hayPedido = 0;  sem listo[N] = ([N] 0);  cola c;

Cliente[id]:                     Coordinador:
  P(mutex);                        P(hayPedido);        // duerme si no hay nadie
  push(c, id);                     P(mutex);
  V(mutex);                        pop(c, id);
  V(hayPedido);                    V(mutex);
  P(listo[id]);                    … atiende …
                                   V(listo[id]);        // despierta justo a ESE
```

**Si son varios y tienen que terminar**, cada servidor reserva antes de esperar:

```
P(mutexCant);
while (tomados < C) {
  tomados++;
  V(mutexCant);
  P(hayPedido);  … atiende a uno …
  P(mutexCant);
}
V(mutexCant);
```

## Molde 4 — Passing the Baton (recurso que alguien libera)

```
Pedir:                                    Liberar:
  P(mutex);                                 P(mutex);
  if (libre) { libre = false; V(mutex); }   if (empty(c)) libre = true;
  else { push(c, id); V(mutex);             else { pop(c, sig); V(espera[sig]); }
         P(espera[id]); }                   V(mutex);
```

**El recurso no se libera, se entrega:** si hay alguien esperando, `libre` sigue en `false`. Con prioridad, la cola es ordenada.

## Errores típicos

1. Tocar una variable compartida **sin `P(mutex)`**.
2. **Dormirse con el mutex tomado.**
3. Olvidar el `V(mutex)` en **alguna rama** del `if`.
4. Inicializar mal: el mutex en **1**, los de espera en **0**.
5. Usar el semáforo para guardar un dato: el dato va en una variable aparte, escrita **antes** del `V`.
