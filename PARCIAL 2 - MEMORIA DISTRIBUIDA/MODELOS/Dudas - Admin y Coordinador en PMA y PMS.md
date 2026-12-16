# Dudas — ¿Cuándo hace falta un Admin?

> Preguntas que aparecieron leyendo las soluciones del parcial de Memoria Distribuida 2026.

## 1. "Por orden de llegada": ¿siempre lleva Admin?

**No. Depende de quién sea la fila:**

| Mecanismo | ¿Quién es la fila? | ¿Admin? |
|---|---|---|
| **PMA** | **El canal:** `send` no bloquea y los mensajes quedan en orden FIFO | No |
| **Ada** | **La cola de la entry**, también FIFO | No |
| **PMS** | **No hay:** `!` bloquea y `[*]` elige a cualquiera | **Sí**, la arma el Admin |

## 2. ¿Cuándo PMA sí necesita un Coordinador?

**Cuando varios servidores preguntan `empty` sobre los mismos canales.** Ejemplo: 2 empleados y prioridad para los urgentes. Llegan un urgente **U** y un normal **N**:

| Paso | Empleado 1 | Empleado 2 | Canal `urgente` |
|---|---|---|---|
| 1 | ve `not empty(urgente)` | ve `not empty(urgente)` | [U] |
| 2 | `receive urgente` → se lleva a U | `receive urgente` → … | [] |
| 3 | atiende a U | **bloqueado**, con N esperando ❌ | [] |

**Preguntar `empty` y recibir no es atómico.** Se arregla con un único lector:

```
chan urgente(int), normal(int), señal();
chan listo(int);                    // Empleado → Coordinador: "estoy libre"
chan trabajo[1..2](int);            // Coordinador → Empleado: "atendé a este"

Process Coordinador {
  int e, id;
  while (true) {
    receive listo(e);               // primero, un empleado libre
    receive señal();                // después, que haya un cliente
    if (not empty(urgente)) receive urgente(id);
    else receive normal(id);
    send trabajo[e](id);
  }
}

Process Empleado[e: 1..2] {
  int id;
  while (true) {
    send listo(e);
    receive trabajo[e](id);
    // atender a id y responderle
  }
}
```

El cliente hace `send` a su canal y **después** `send señal()`.

> **Un solo servidor** puede preguntar `empty` tranquilo. **Varios que sólo hacen `receive`**, sin prioridad ni `empty`, tampoco necesitan Coordinador: el canal reparte solo.

## 3. ¿Por qué el Admin de PMS usa `do` y no `if`?

| | `if` guardado | `do` guardado |
|---|---|---|
| Qué hace | Ejecuta **una** rama y termina | Ejecuta una rama **y vuelve a empezar** |
| Cuándo termina | Después de esa rama | Cuando **todas** las condiciones son falsas |

El Admin atiende muchas llegadas y muchos pedidos, mezclados en cualquier orden. Con un `if` suelto atiende una vez y termina.

## 4. ¿Por qué cuenta la cantidad?

**Para que el `do` termine.** Con C clientes:

```
do (cant < C); Cliente[*]?llegue(id) -> push(fila, id); cant++;
[] not empty(fila); Servidor?siguiente() -> pop(fila, id); Servidor!proximo(id);
od
```

Después del cliente número C, la primera condición es falsa. Cuando la fila se vacía, la segunda también, y el `do` sale.

**Con `for` + `if` no hace falta el contador:**

```
for i = 1 to 2*C {
  if Cliente[*]?llegue(id) -> push(fila, id);
  [] not empty(fila); Servidor?siguiente() -> pop(fila, id); Servidor!proximo(id);
  fi
}
```

Son exactamente C llegadas y C despachos, y cada vuelta hace una de las dos cosas. Es la forma que usó la cátedra en el [recuperatorio](../../Recuperatorio%202026%20-%20Resuelto.md).

## 5. El esqueleto del Admin, siempre igual

Dos guardas: una **recibe** clientes y otra **despacha** al servidor. Lo que cambia:

| El enunciado dice… | Cambio |
|---|---|
| *"todos deben terminar"* | `do` con contador, o `for 1..2*C` con `if` |
| Varios servidores | `Servidor[*]?siguiente(idS)` y `Servidor[idS]!proximo(id)` |
| Prioridad | Una cola por nivel, o una ordenada |
| El cliente manda un dato | Se encola junto con el id |

**El servidor pide; el Admin no empuja.** Si el Admin hiciera `Servidor!proximo(id)` por su cuenta, quedaría bloqueado mientras el servidor trabaja y dejaría de encolar.
