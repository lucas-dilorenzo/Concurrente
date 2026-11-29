# Práctica 5 (Ada) — Ejercicio 6

> **Enunciado.** En una playa hay **5 equipos de 4 personas** cada uno (en total son 20 personas donde **cada una conoce previamente a qué equipo pertenece**). Cuando las personas van llegando **esperan con los de su equipo hasta que el mismo esté completo** (hayan llegado los 4 integrantes), a partir de ese momento el equipo comienza a jugar. El juego consiste en que cada integrante del grupo **junta 15 monedas** de a una en una playa (las monedas pueden ser de 1, 2 o 5 pesos) y **se suman los montos de las 60 monedas** conseguidas en el grupo. Al finalizar **cada persona debe conocer el grupo que más dinero juntó**.
> *Nota: maximizar la concurrencia. Suponga que para simular la búsqueda de una moneda por parte de una persona existe una función `Moneda()` que retorna el valor de la moneda encontrada.*

> **Cómo se resolvió:** el 23 de noviembre. El planteo de Lucas fue **tres tareas**: una para gestionar a las personas, una para armar los grupos y una para jugar. Sólo la segunda estaba bien: **cada persona ya es una tarea**, y **jugar no necesita sincronizarse con nadie**. Faltaba la tarea que junta los 5 totales y reparte al ganador. Con eso se trabó, y la solución se explicó por etapas.

---

## 0. La solución secuencial

Si hubiera **una sola persona** jugando sola:

```ada
suma := 0;
for i in 1..15 loop suma := suma + Moneda(); end loop;
```

Eso es todo lo que hace una persona. El resto del ejercicio es **coordinación** alrededor de esto.

## 1. El planteo

| Frase | Molde |
|---|---|
| *"cada una conoce previamente a qué equipo pertenece"* | **No hay coordinador que asigne.** La persona va directo a su equipo (al revés que el S16 de semáforos) |
| *"esperan con los de su equipo hasta que esté completo"* | **Barrera de 4**, una por equipo: `task type Equipo`, arreglo de 5 |
| *"cada integrante junta 15 monedas"* | **Código de la persona**, sin rendezvous. Suma las suyas y entrega **una vez** |
| *"se suman los montos de las 60 monedas del grupo"* | El Equipo junta las 4 sumas parciales |
| *"cada persona debe conocer el grupo que más juntó"* | **Juntar y repartir:** un `Admin` recibe 5 totales, calcula el máximo y atiende 20 consultas |

### Las tareas

| Tarea | Cuántas | Qué hace |
|---|---|---|
| `Persona` | 20 (`task type`) | Llega al equipo, espera, junta 15 monedas, entrega su suma, pregunta quién ganó |
| `Equipo` | 5 (`task type`) | Barrera de 4 · junta las 4 sumas · manda el total al Admin |
| `Admin` | 1 (`task`) | Junta los 5 totales · calcula el máximo · lo reparte |

> **Pregunta para decidir si algo es una tarea servidor:** *¿hay algo compartido que varios necesitan coordinar?* Si cada uno lo hace solo, **no es una tarea: es código del cliente.** Por eso no hay una tarea "Juego": si existiera y llamara a `Moneda()`, las 20 personas jugarían de a una.

---

## 2. La solución

```ada
Procedure Playa is

  task Admin is
    entry Total(e: in integer; monto: in integer);
    entry Ganador(g: out integer);
  end Admin;

  task type Equipo is
    entry Identificacion(id: in integer);
    entry Llegar;
    entry Comenzar;
    entry Entregar(monto: in integer);
  end Equipo;
  equipos: array (1..5) of Equipo;

  task type Persona;
  personas: array (1..20) of Persona;

  task body Admin is
    max: integer := -1;
    eMax, eq, m: integer;
  begin
    for i in 1..5 loop
      accept Total(e: in integer; monto: in integer) do
        eq := e; m := monto;              -- copio y suelto al Equipo
      end Total;
      if m > max then max := m; eMax := eq; end if;   -- comparo AFUERA
    end loop;
    for i in 1..20 loop                   -- recién con los 5 totales
      accept Ganador(g: out integer) do g := eMax; end Ganador;
    end loop;
  end Admin;

  task body Equipo is
    miId: integer;
    total: integer := 0;
  begin
    accept Identificacion(id: in integer) do miId := id; end Identificacion;
    for i in 1..4 loop accept Llegar; end loop;      -- junta a los 4
    for i in 1..4 loop accept Comenzar; end loop;    -- los libera
    for i in 1..4 loop
      accept Entregar(monto: in integer) do total := total + monto; end Entregar;
    end loop;
    Admin.Total(miId, total);             -- el Equipo es CLIENTE del Admin
  end Equipo;

  task body Persona is
    e: integer := ...;                    -- su equipo: ya lo conoce
    suma: integer := 0;
    ganador: integer;
  begin
    equipos(e).Llegar;
    equipos(e).Comenzar;                  -- bloqueada hasta que llegaron los 4
    for i in 1..15 loop suma := suma + Moneda(); end loop;
    equipos(e).Entregar(suma);
    Admin.Ganador(ganador);
  end Persona;

begin
  for i in 1..5 loop
    equipos(i).Identificacion(i);
  end loop;
end Playa;
```

---

## 3. Por qué cada cosa

**¿Por qué `Llegar` y `Comenzar`, y no una sola entry?** Con `Llegar` solo, el `accept` termina enseguida y la persona sigue de largo **sin esperar a los demás**. `Comenzar` es lo que la frena: el Equipo no lo acepta hasta haber juntado a los 4.

**¿Por qué sumar las 15 y entregar una vez?** Cada rendezvous es un momento en que el servidor no atiende a nadie más. Entregando la suma son **4 rendezvous por equipo en vez de 60**, y mientras tanto las 20 personas juegan en paralelo.

**¿Por qué los Equipos tienen `Identificacion` y las Personas no?** El Admin tiene que decir **cuál** equipo ganó, así que cada Equipo necesita su número. El id de la Persona no se usa: sólo necesita su equipo, y eso **ya lo conoce**.

**¿Por qué el segundo `for` del Admin funciona como barrera?** Si una persona pregunta `Ganador` antes de que lleguen los 5 totales, **queda en la cola de la entry** hasta que el Admin llegue al segundo `for`. La cola de la entry hace de barrera.

**¿Por qué `total := total + monto` va adentro del `accept` y la comparación del Admin afuera?** Adentro va **sólo lo necesario para recibir el dato**. En el Equipo, sumar **es** la forma de guardarlo: copiarlo y sumar después cuesta lo mismo. En el Admin, recibir es `eq := e; m := monto;`, y el `if` es trabajo extra que puede esperar a que el Equipo se vaya. Acá la diferencia es mínima, pero el criterio importa cuando lo de adentro es largo.

---

## 4. Errores que se penalizan

| Error | Qué pasa |
|---|---|
| Una tarea `Juego` que llama a `Moneda()` | Las 20 personas juegan **de a una**: se pierde toda la concurrencia |
| Una sola tarea para los 5 equipos | Funciona, pero un equipo puede quedar esperando que se atienda a otro. Con un `task type` cada equipo es independiente |
| Sólo `Llegar`, sin `Comenzar` | La persona juega antes de que llegue su equipo |
| Entregar moneda por moneda | 60 rendezvous por equipo en vez de 4 |
| El Admin con un solo `for` de 20 `Ganador` antes de recibir los totales | Responde un ganador que todavía no se conoce |
| Menos de 20 `accept Ganador` | Las personas que no se atienden quedan bloqueadas y el programa no termina |

## 5. Chequeos de sanidad

- **Rendezvous por tarea:** Equipo = 1 + 4 + 4 + 4 accepts y 1 llamada · Admin = 5 + 20 accepts · Persona = 4 llamadas. Las cuentas cierran: 5 × 4 `Entregar` = 20 personas, 20 `Ganador` = 20 personas.
- **Todas terminan:** ningún `loop` infinito; cada `for` cuenta exactamente lo que va a llegar.
- **Con 1 equipo de 1 persona** colapsa a la solución secuencial: llega, empieza, junta 15, entrega, gana su equipo.
