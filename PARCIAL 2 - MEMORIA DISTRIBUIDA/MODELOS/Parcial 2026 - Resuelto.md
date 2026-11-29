# Parcial Práctico de MD — 1ra fecha — Tema 2 (12/11/2026)

> Dos ejercicios: uno de **PMS** y uno de **Ada**. Debajo de cada solución está la reescritura del 20 de noviembre y lo que hubo que corregir.

---

# Ejercicio 1 — PMS

> En una escuela hay una única cabina de votación que deben usar **P votantes**, y un **Presidente de mesa** que está a cargo. Los votantes deben votar **por orden de llegada**. Cuando le toca su turno, el Presidente le avisa al votante que puede pasar a votar. **Mientras el votante vota**, el Presidente lo anota en el padrón y prepara su comprobante (dispone de funciones `AnotarPadrón(id)` y `GenerarComprobante(id)`). Cuando el votante termina de votar, se lo informa al Presidente, quien le entrega el comprobante. Recién entonces el Presidente pasa al siguiente. Cada votante vota una sola vez. *Nota: maximizar la concurrencia; no generar demora innecesaria; todos los procesos deben terminar su ejecución.*

## Cómo se reconoce

| Frase | Molde |
|---|---|
| *"por orden de llegada"* con **PMS** | **Admin con cola** (en PMS no hay fila: la arma el Admin) |
| *"mientras el votante vota, el Presidente lo anota…"* | Las funciones van **entre** el aviso de pasar y el `termine` |
| *"todos los procesos deben terminar"* | Presidente con `for P` · Admin con contador en la guarda |

## Solución

```
Process Votante[id: 1..P] {
  texto comp;
  Admin!llegue(id);
  Presidente?pasa();
  Votar();
  Presidente!termine();
  Presidente?comprobante(comp);
}

Process Admin {
  cola fila; int idV, cant = 0;
  do cant < P; Votante[*]?llegue(idV) -> push(fila, idV); cant++;
  [] not empty(fila); Presidente?siguiente() -> pop(fila, idV);
                                               Presidente!proximo(idV);
  od                                // sale cuando llegaron los P y la fila quedó vacía
}

Process Presidente {
  int idV; texto comp;
  for i = 1 to P {
    Admin!siguiente();
    Admin?proximo(idV);
    Votante[idV]!pasa();
    AnotarPadron(idV);              // mientras el votante vota
    comp = GenerarComprobante(idV);
    Votante[idV]?termine();
    Votante[idV]!comprobante(comp);
  }
}
```

## Lo que hubo que corregir en la reescritura

**Bien:** el planteo (orden de llegada → Admin, 3 procesos), el Votante completo y el Presidente (con `Votante[idV]` corregido solo).

| Error | Corrección |
|---|---|
| **El Admin con una guarda y un `if`** | Va un **`do`** con dos guardas. Con un `if` atiende una sola vez |
| `Votante?llegue(idV)` | `Votante[*]?llegue(idV)`: hay P votantes |
| **Sin contador** | `cant < P` en la primera guarda: es lo que hace que el Admin **termine** |
| `Procedure Votante` | **`Process`**. `Procedure` es de Ada y monitores |
| `For 1 To P` | `for i = 1 to P` |
| `c` declarado al margen | `texto comp;` adentro del proceso |

---

# Ejercicio 2 — Ada

> Un castillo inflable soporta hasta **500 kg** de peso a la vez. Hay **A niños, B jóvenes y C adultos** que quieren subir. El peso es el mismo para todos los de su rango etario: **30 kg los niños, 70 kg los jóvenes y 90 kg los adultos**. Cada persona juega **una única vez durante un tiempo variable** y luego se retira. **Los niños tienen mayor prioridad** que el resto. *Nota: todas las tareas deben terminar.*

## Cómo se reconoce

**Es el ejercicio 1 de la Práctica 5** (el puente con peso) y el **puente de 50000 kg de la Práctica 3** (monitores): un recurso con capacidad por peso, donde cada uno **entra, lo usa un rato y sale**.

| Frase | Molde |
|---|---|
| *"soporta hasta 500 kg"* | **La capacidad va en las guardas** (`when`) |
| *"juega un tiempo variable y luego se retira"* | **Entrar → `delay` → salir**: el `delay` va en el cliente, **entre dos llamadas** |
| *"los niños tienen mayor prioridad"* | `EntrarNino'count = 0` en las guardas de jóvenes y adultos |
| *"todas las tareas deben terminar"* | `for` de `2*(A+B+C)`: cada persona hace dos llamadas |

## Solución

```
Procedure CastilloInflable is

  task Castillo is
    entry EntrarNino;
    entry EntrarJoven;
    entry EntrarAdulto;
    entry Salir(peso: in integer);
  end Castillo;

  task type Nino;
  task type Joven;
  task type Adulto;
  ninos:   array (1..A) of Nino;
  jovenes: array (1..B) of Joven;
  adultos: array (1..C) of Adulto;

  task body Castillo is
    pesoActual: integer := 0;
  begin
    for i in 1 .. 2*(A+B+C) loop          -- cada persona entra y sale una vez
      select
        when (pesoActual + 30 <= 500) =>
          accept EntrarNino do pesoActual := pesoActual + 30; end EntrarNino;
      or
        when (pesoActual + 70 <= 500) and (EntrarNino'count = 0) =>
          accept EntrarJoven do pesoActual := pesoActual + 70; end EntrarJoven;
      or
        when (pesoActual + 90 <= 500) and (EntrarNino'count = 0) =>
          accept EntrarAdulto do pesoActual := pesoActual + 90; end EntrarAdulto;
      or
        accept Salir(peso: in integer) do pesoActual := pesoActual - peso; end Salir;
      end select;
    end loop;
  end Castillo;

  task body Nino is
  begin
    Castillo.EntrarNino;
    delay(random);                         -- juega, AFUERA del castillo
    Castillo.Salir(30);
  end Nino;

  task body Joven is
  begin
    Castillo.EntrarJoven;
    delay(random);
    Castillo.Salir(70);
  end Joven;

  task body Adulto is
  begin
    Castillo.EntrarAdulto;
    delay(random);
    Castillo.Salir(90);
  end Adulto;

begin
  null;
end CastilloInflable;
```

**Por qué la prioridad no traba a nadie:** si un niño espera y no entra, es porque no hay 30 kg libres, así que tampoco entraría un joven (70) ni un adulto (90).

**Por qué el `delay` va en el cliente:** si estuviera dentro del `accept`, el castillo quedaría tomado mientras esa persona juega y no entraría nadie más.

## Lo que pasó en el parcial

Lo dejó sin terminar: **no sabía dónde va el tiempo de juego**. Tenía clara la prioridad con `'count`.

## Lo que hubo que corregir en la reescritura

**Bien:** las cuatro entries, los arreglos de tareas, el `for` de `(A+B+C)*2`, la prioridad, y **los clientes con entrar → `delay` → salir** (justo lo que había fallado en el parcial).

| Error | Corrección |
|---|---|
| ⚠️ **`when (pesoTotal + 30) > 500`** | **Al revés:** la guarda dice **cuándo se puede atender** → `<= 500`. Igual con 70 y 90 |
| `pesoTotal: int;` | `pesoTotal: integer := 0;` (sin inicializar arranca con basura) |
| `pesoTotal =+ 30` | `pesoTotal := pesoTotal + 30;` |
| `or when accept Salida(...)` | Sin `when`: salir no tiene condición |
| `end do` | `end Salida;` |
| Falta | `end select;` antes de `end loop;` |
| `entry Niño()` en el cliente | **`Castillo.Nino;`**: la llamada nombra la tarea |
| Falta | `begin null; end;` del programa principal |

---

## Lo que deja este parcial

- **Un mecanismo, una sintaxis.** Los errores más repetidos fueron mezclas: `Procedure` en PMS, `entry` en una llamada de Ada, `=+` en vez de `:=`.
- **Cada guarda dice cuándo se puede atender.** Leela en voz alta: *"cuando entra el peso, acepto"*.
- **La operación larga va afuera**, en los cuatro mecanismos.

---

# Soluciones de la cátedra

> Fuente: `Parciales y soluciones anteriores/PConcu-2026---Soluciones-parcial-MD1.pdf` ("Posibles soluciones…", 12-11-26). La cátedra aclara que **no son las únicas correctas**. Abajo, cada una comparada con la nuestra.

## Tema 2 · Ej. 1 — Votación con PMS

**Es el mismo planteo que el nuestro:** Votante, Admin con cola y Presidente, con las funciones entre el `votar` y el `termine`. ✅

```
Process Votante[i: 1..P] {
  comprobante c;
  Admin!pedido(i);
  Presidente?votar();
  // votar
  Presidente!termine();
  Presidente?entregaComprobante(c);
}

Process Admin {
  Queue cola; int idV, enviados = 0;
  do (enviados < P); Votante[*]?pedido(idV) -> push(cola, idV);
  [] (not empty(cola)); Presidente?pedirVotante() -> idV = pop(cola);
                                                   Presidente!asignar(idV);
                                                   enviados++;
  od
}

Process Presidente {
  int idV, votaron = 0; comprobante c;
  while (votaron < P) {
    Admin!pedirVotante();
    Admin?asignar(idV);
    Votante[idV]!votar();
    anotarPadron(idV);                 // mientras el votante vota
    c = GenerarComprobante(idV);
    Votante[idV]?termine();
    Votante[idV]!entregaComprobante(c);
    votaron++;
  }
}
```

| | Nuestra | Cátedra |
|---|---|---|
| Contador del Admin | `cant` cuenta **llegadas** (sube al recibir) | `enviados` cuenta **despachados** (sube al mandar al Presidente) |
| Presidente | `for i = 1 to P` | `while (votaron < P)` con contador |

**Las dos terminan.** El `do` sale cuando todas las guardas son falsas: llegaron los P (o se despacharon los P) **y** la cola quedó vacía. La cátedra aclara que el `do` también se puede escribir como `for` o `while` con un `if` guardado adentro.

## Tema 2 · Ej. 2 — Castillo inflable con Ada

**Misma idea:** guardas con el peso, prioridad con `'count`, `for 1..2*(A+B+C)` y jugar **entre dos llamadas**. ✅ Cambian dos detalles:

```
Task Castillo IS
  entry entrar_niño;  entry salir_niño;
  entry entrar_joven; entry salir_joven;
  entry entrar_adulto; entry salir_adulto;
END Castillo;

TASK BODY Castillo IS
  carga: integer := 0;
BEGIN
  FOR i IN 1..2*(A+B+C) LOOP
    SELECT
      ACCEPT salir_niño;   carga := carga - 30;
    OR
      ACCEPT salir_joven;  carga := carga - 70;
    OR
      ACCEPT salir_adulto; carga := carga - 90;
    OR
      WHEN (carga + 30 <= 500) =>
        ACCEPT entrar_niño;  carga := carga + 30;
    OR
      WHEN ((carga + 70 <= 500) AND (entrar_niño'COUNT = 0)) =>
        ACCEPT entrar_joven; carga := carga + 70;
    OR
      WHEN ((carga + 90 <= 500) AND (entrar_niño'COUNT = 0)) =>
        ACCEPT entrar_adulto; carga := carga + 90;
    END SELECT;
  END LOOP;
END Castillo;

TASK BODY Niños IS
BEGIN
  Castillo.entrar_niño;
  -- jugar
  Castillo.salir_niño;
END Niños;
```

| | Nuestra | Cátedra |
|---|---|---|
| Salir | Una entry `Salir(peso)` | **Una entry por tipo**, sin parámetros |
| Actualizar el peso | **Adentro** del `accept ... do ... end` | **Después** del `accept`, sin `do` |

- **El `accept` pelado y la suma después:** el cliente queda libre apenas lo aceptan, y el castillo actualiza `carga` sin hacerlo esperar. Es la regla de "adentro sólo lo necesario": acá **no hace falta ningún dato del cliente**, así que el `accept` no necesita cuerpo.
- **Nuestra `Salir(peso)` también vale:** la cátedra la da como alternativa. Ahí la resta sí va adentro del `do`, porque usa el parámetro.
- **El `delay` del juego:** la cátedra lo deja como comentario (`-- jugar`). Nosotros escribimos `delay(random)`; las dos formas se aceptan.

## Tema 1 (el otro tema) — para practicar

**Ej. 1 — Correo con PMA:** una ventanilla, N clientes de tres tipos (certificado > encomienda > carta), orden de llegada dentro de cada tipo. Es **prioridad con canales**: un canal por tipo + un canal `señal` para no hacer busy waiting.

```
Process Cliente[i: 1..N] {
  string envio = GenerarEnvio(), comp;
  if (EsCertificado()) send pedidoCert(i, envio);
  else if (EsEncomienda()) send pedidoEnc(i, envio);
  else send pedidoCarta(i, envio);
  send señal();                              // DESPUÉS del pedido
  receive comprobante[i](comp);
}

Process Empleado {
  int idC; string envio, comp;
  while (true) {
    receive señal();                         // duerme hasta que haya alguien
    if (not empty(pedidoCert)) -> receive pedidoCert(idC, envio);
    [] (empty(pedidoCert)) and (not empty(pedidoEnc)) -> receive pedidoEnc(idC, envio);
    [] (empty(pedidoCert)) and (empty(pedidoEnc)) and (not empty(pedidoCarta))
                                             -> receive pedidoCarta(idC, envio);
    fi
    comp = Procesar(envio);
    send comprobante[idC](comp);
  }
}
```

- **El `send señal()` va después del pedido:** cuando el empleado se despierta, el pedido ya está en algún canal.
- **Cada guarda repite los `empty` de los tipos más prioritarios.** El `if` guardado elige al azar entre las verdaderas, así que la prioridad tiene que estar escrita en las condiciones. Con un `if` común anidado no hace falta repetirlas.
- Es el ejercicio 3 del Repaso MD con un nivel menos de prioridad.

**Ej. 2 — Grabado de autopartes con Ada:** un operario atiende infinitamente; el cliente espera a lo sumo 10 minutos; si en 3 minutos no llega nadie, el operario limpia. Es **timeout de los dos lados**:

```
TASK BODY Cliente IS
  docu: DocumentaciónAuto := MiDocumentaciónAuto();
  comp: Comprobante;
BEGIN
  SELECT
    Operario.grabar(docu, comp);
  OR DELAY (10*60);
    NULL;                                    -- se retira
  END SELECT;
END Cliente;

TASK BODY Operario IS
BEGIN
  LOOP
    SELECT
      ACCEPT grabar(d: IN DocumentaciónAuto; c: OUT Comprobante) DO
        c := Grabar(d);
      END grabar;
    OR DELAY (3*60);
      LimpiarLocal();
    END SELECT;
  END LOOP;
END Operario;
```

- **El cliente** pone el timeout con `select` + `or delay` alrededor de **la llamada**.
- **El operario** pone el timeout con `or delay` como alternativa del `accept`: si en 3 minutos nadie llamó, limpia y vuelve al `loop`.
- **`Grabar` va adentro del `accept`** porque el comprobante tiene que volver en el mismo rendezvous (`c: OUT`). Es la excepción a "adentro lo mínimo": el resultado **es** la respuesta.
- El operario no termina (`LOOP` infinito, lo pide el enunciado); los clientes sí.
- En el PDF dice `END lavar;`, un error de tipeo de la cátedra: va `END grabar;`.
