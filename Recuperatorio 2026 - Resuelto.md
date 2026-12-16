# Recuperatorio 2026 — Fecha 2 (30/11/2026) — Resuelto

> Cuatro ejercicios cortos, uno por mecanismo: semáforos y monitores (Memoria Compartida), PMS y Ada (Memoria Distribuida).
> Las soluciones siguen las de la cátedra (`Parciales y soluciones anteriores/Posibles-soluciiones---primer-recuperatorio 2026.pdf`, no se sube al repo), con los errores de tipeo corregidos y la explicación agregada.

**Los cuatro son moldes base.** No hay prioridad, ni barreras, ni capacidad.

| Ej | Mecanismo | Molde | Lo que hay que ver |
|---|---|---|---|
| 1 | Semáforos | Cliente/servidor con **3 servidores** | Cómo **terminan** los servidores |
| 2 | Monitores | Cliente/servidor con **1 servidor** | `Editar` va **afuera** del monitor |
| 3 | PMS | **Admin con cola** | En PMS no hay fila: la arma el Admin |
| 4 | Ada | **Workers** | Las facultades llaman; el sistema no las recorre |

## Primero, las flechas

Tres de los cuatro tienen **el mismo dibujo**. Cada flecha se convierte en un semáforo, una `cond`, un mensaje o una entry:

```
Cliente  ──── "mi pedido" ─────►  Servidor
Cliente  ◄─── "tu resultado" ───  Servidor
```

| Flecha | Semáforos | Monitores | PMS | Ada |
|---|---|---|---|---|
| Llega un pedido | `push` + `V(aviso)` | `push` + `signal(esperaS)` | `Admin!solicitud(...)` | llamada a una entry |
| El servidor espera trabajo | `P(aviso)` | `wait(esperaS)` | `Admin!siguiente()` | `accept` |
| Vuelve el resultado | dato en el arreglo + `V(espera[id])` | dato en el arreglo + `signal(esperaRes)` | `Cliente[id]!resultado(r)` | parámetro `out` |

---

# Ejercicio 1 — Semáforos

> Existen **3 servidores** idénticos que resuelven pedidos de análisis de similitud de secuencias de ADN de **C clientes**. Cada cliente realiza **un único pedido** enviando las 2 secuencias, para ser atendido por cualquiera de los servidores. Los servidores atienden **de acuerdo con el orden en que se hicieron** los pedidos y devuelven el resultado. *Nota: `Analizar(sec1, sec2)` retorna un entero y su tiempo es diferente para los distintos análisis; maximizar la concurrencia; **todos los procesos deben terminar**.*

```
sem mutex = 1, mutexCant = 1, aviso = 0;
sem espera[C] = ([C] 0);
cola solicitudes;
int resultados[C], tomados = 0;

Process Cliente[id: 0..C-1] {
  text sec1 = Generar(), sec2 = Generar();
  int res;
  P(mutex);
  push(solicitudes, (id, sec1, sec2));
  V(mutex);
  V(aviso);                         // hay un pedido más
  P(espera[id]);                    // espero MI resultado
  res = resultados[id];
}

Process Servidor[s: 0..2] {
  text s1, s2; int idAux;
  P(mutexCant);
  while (tomados < C) {
    tomados++;                      // reservo un pedido
    V(mutexCant);
    P(aviso);
    P(mutex);
    pop(solicitudes, (idAux, s1, s2));
    V(mutex);
    resultados[idAux] = Analizar(s1, s2);   // afuera de los mutex
    V(espera[idAux]);
    P(mutexCant);
  }
  V(mutexCant);
}
```

- **La terminación es una bolsa de tareas.** Cada servidor **reserva** un pedido antes de esperarlo. Se reservan exactamente C, así que se hacen exactamente C `P(aviso)` y ningún servidor queda dormido esperando un pedido que no existe.
- **Por qué no alcanza con `while(true)`:** después del último pedido, los 3 quedan bloqueados en `P(aviso)`.
- **Por qué no sirve contar después de atender:** con un solo pedido pendiente, los 3 verían `tomados < C`, entrarían, y dos quedarían bloqueados.
- **Dos mutex distintos:** uno protege la cola y otro el contador.
- **`resultados[idAux]` no lleva mutex:** cada posición la escribe un solo servidor, antes del `V`, y la lee un solo cliente, después del `P`.

---

# Ejercicio 2 — Monitores

> En un sitio web para edición de archivos PDF hay **un servidor** encargado de resolver los pedidos de los **C clientes**. Cada cliente hace **un único pedido**: envía el PDF original y un texto explicando qué quiere editar, y **espera a que le envíen el PDF editado**. El servidor resuelve los pedidos **de acuerdo con el orden en que fueron realizados**. *Nota: `Editar(PDF, texto)` retorna el PDF editado.*

```
Monitor SitioWeb {
  cola pedidos;
  cond esperaRes, esperaS;
  file resultados[C];

  Procedure Pedir(in int id, in file pdf, in text sol, out file res) {
    push(pedidos, (id, pdf, sol));
    signal(esperaS);
    wait(esperaRes);
    res = resultados[id];
  }
  Procedure Siguiente(out int id, out file pdf, out text sol) {
    if (empty(pedidos)) wait(esperaS);
    pop(pedidos, (id, pdf, sol));
  }
  Procedure Resultado(in int id, in file res) {
    resultados[id] = res;
    signal(esperaRes);
  }
}

Process Cliente[id: 0..C-1] {
  text pedido = Generar(); file orig = Generar(), editado;
  SitioWeb.Pedir(id, orig, pedido, editado);
}

Process Servidor {
  text pedido; file orig, editado; int idAux;
  for i = 1 to C {
    SitioWeb.Siguiente(idAux, orig, pedido);
    editado = Editar(orig, pedido);          // AFUERA del monitor
    SitioWeb.Resultado(idAux, editado);
  }
}
```

- **Por qué dos procedimientos para el servidor:** así `Editar` queda **entre** los dos, afuera. Si estuviera adentro, ningún cliente podría encolarse mientras se edita.
- **Por qué alcanza con una `cond` sola para los clientes:** cada cliente hace el `push` y el `wait` en el mismo procedimiento, sin soltar el monitor en el medio. El orden de la cola y el orden de los dormidos es **el mismo**, y hay **un solo servidor** que contesta en ese orden.
- **Con varios servidores ya no alcanza:** podrían terminar en otro orden y despertar al cliente equivocado. Ahí va **`cond esperaRes[C]`** y `signal(esperaRes[id])`. El arreglo también es correcto con uno solo.
- **Por qué alcanza con `if` en `Siguiente`:** el único que saca de la cola es el servidor. Con varios va `while`.
- **No hay señal perdida:** si el servidor está editando, el `signal(esperaS)` no despierta a nadie, pero el pedido quedó en la cola y `Siguiente` la mira antes de dormirse.

---

# Ejercicio 3 — PMS

> Existe **un servidor** que resuelve pedidos de análisis de similitud de secuencias de ADN de **C clientes**. Cada cliente realiza **un único pedido** enviando las 2 secuencias. El servidor atiende **de acuerdo con el orden en que se hicieron** y devuelve el resultado. *Nota: existe `Analizar(sec1, sec2)`; **todos los procesos deben terminar**.*

```
Process Cliente[id: 0..C-1] {
  text sec1 = Generar(), sec2 = Generar(); int res;
  Admin!solicitud(id, sec1, sec2);
  Servidor?resultado(res);
}

Process Admin {
  cola pedidos; int idC; text s1, s2;
  for i = 1 to 2*C {
    if Cliente[*]?solicitud(idC, s1, s2) -> push(pedidos, (idC, s1, s2));
    [] not empty(pedidos); Servidor?siguiente() -> pop(pedidos, (idC, s1, s2));
                                                   Servidor!datos(idC, s1, s2);
    fi
  }
}

Process Servidor {
  text s1, s2; int idAux, r;
  for i = 1 to C {
    Admin!siguiente();
    Admin?datos(idAux, s1, s2);
    r = Analizar(s1, s2);
    Cliente[idAux]!resultado(r);
  }
}
```

- **Por qué hace falta el Admin:** `[*]` elige a cualquiera de los que están esperando, y el servidor está ocupado mientras analiza. El Admin recibe enseguida y guarda el orden en su cola.
- **Por qué `for 1..2*C` y sin contador:** son exactamente C llegadas y C despachos, y cada vuelta hace una de las dos cosas. Con `do` sí hace falta: `cant < C` en la guarda de la llegada.
- **El servidor pide, el Admin no empuja:** si el Admin hiciera `Servidor!datos(...)` por su cuenta, quedaría bloqueado hasta que el servidor se desocupe.
- **El resultado vuelve directo** del servidor al cliente: no pasa por el Admin.

---

# Ejercicio 4 — Ada

> En una universidad con **10 facultades** hay un sistema donde el presidente puede relevar la cantidad total de egresados en un año particular. **Cada facultad tiene su propia BD**. Cuando se elige el año, se pide a cada facultad su cantidad de egresados (**este análisis lleva mucho tiempo**); al terminar se imprime el total de la universidad. *Nota: maximizar la concurrencia; existe `ContarEgresados(año)`, que retorna la cantidad para la facultad que la llama.*

```ada
Procedure Universidad is

  task Sistema is
    entry PedirAnio(a: out integer);
    entry Egresados(e: in integer);
  end Sistema;

  task type Facultad;
  facultades: array (1..10) of Facultad;

  task body Facultad is
    anio, cant: integer;
  begin
    Sistema.PedirAnio(anio);
    cant := ContarEgresados(anio);        -- lo largo, afuera y en paralelo
    Sistema.Egresados(cant);
  end Facultad;

  task body Sistema is
    anioBuscado: integer := ...;          -- el año elegido
    total: integer := 0;
  begin
    for i in 1..20 loop                   -- 10 pedidos + 10 resultados
      select
        accept PedirAnio(a: out integer) do
          a := anioBuscado;
        end PedirAnio;
      or
        when (PedirAnio'count = 0) =>
          accept Egresados(e: in integer) do
            total := total + e;
          end Egresados;
      end select;
    end loop;
    Put_Line(integer'image(total));
  end Sistema;

begin
  null;
end Universidad;
```

- **Es el Ejercicio 7 de la Práctica 5** (el promedio con 10 Workers) con otros sustantivos.
- **Las facultades llaman.** Si el sistema las recorriera una por una para pedirles el resultado, quedaría esperando a la más lenta aunque las otras ya hubieran terminado.
- **`when (PedirAnio'count = 0)`:** primero despacha a las que todavía no arrancaron, así empiezan a contar cuanto antes. Sin esa guarda también es correcto; con ella se aprovecha mejor la concurrencia.
- **No hace falta `Identificacion`:** el total no distingue de qué facultad viene cada número.

---

# Para llevarse

1. **Dibujar las flechas antes del código.** Cada flecha es un aviso que hay que escribir. Lo que se olvida bajo presión son las conexiones, no la sintaxis.
2. **"Todos deben terminar" con varios servidores** = reservar el trabajo antes de esperarlo.
3. **La operación larga, siempre afuera:** del mutex, del monitor y del `accept`.
4. **Los ejercicios 1, 2 y 3 son el mismo problema** en tres mecanismos. Es la mejor práctica: escribir uno y traducirlo a los otros dos.
