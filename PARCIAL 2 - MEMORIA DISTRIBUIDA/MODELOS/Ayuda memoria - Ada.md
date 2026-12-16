# Ayuda memoria — Ada

> Versión de una hoja, para releer antes de escribir. El detalle está en [Moldes - Ada](Moldes%20-%20Ada.md) y en la [Hoja de sintaxis](Hoja%20de%20sintaxis.md).

## Estructura

```ada
Procedure Ejercicio is
  task Servidor is                          -- sólo las entries
    entry Pedir(dato: in integer; res: out integer);
  end Servidor;

  task type Cliente is                      -- "task type" = para un arreglo
    entry Identificacion(id: in integer);
  end Cliente;
  clientes: array (1..N) of Cliente;

  task body Servidor is ... end Servidor;
  task body Cliente is ... end Cliente;
begin
  for i in 1..N loop
    clientes(i).Identificacion(i);          -- una tarea no sabe su id
  end loop;
end Ejercicio;
```

Si nadie necesita su id, no hay `Identificacion` y el programa principal es `begin null; end;`.

## El encuentro (rendezvous)

```ada
Servidor.Pedir(5, r);                       -- el CLIENTE llama

accept Pedir(dato: in integer; res: out integer) do     -- el SERVIDOR acepta
  res := dato * 2;
end Pedir;
```

- **El que llama espera hasta que termina el `accept`.** Con `in` manda y con `out` recibe, en el mismo encuentro.
- **La fila la arma Ada sola:** cada entry tiene su cola FIFO. No hace falta Admin.
- **Adentro del `accept`, lo mínimo.**

## `select` del servidor

```ada
loop
  select
    when (condicion) =>
      accept A do ... end A;
  or
    when (otra) and (A'count = 0) =>        -- prioridad para A
      accept B do ... end B;
  or
    accept C;                               -- sin when: siempre se puede
  end select;
end loop;
```

- **El `when` dice cuándo se PUEDE atender**, no cuándo se bloquea.
- **No puede usar los parámetros de la entry:** todavía no se aceptó a nadie. Por eso va una entry por tipo.

## `select` del cliente

```ada
select                              select
  Servidor.Pedir(...);                Servidor.Pedir(...);
or delay 600.0;                     else
  null;   -- esperé 10 min            null;   -- no me atendió YA
end select;                         end select;
```

## Moldes

**Entrar → usar → salir:** la operación larga va entre dos llamadas.
```ada
Recurso.Entrar;
delay(tiempo);
Recurso.Salir;
```

**Barrera de K:** dos entries. La segunda es la que frena.
```ada
for i in 1..K loop accept Llegue; end loop;      -- servidor
for i in 1..K loop accept Seguir; end loop;

Barrera.Llegue;                                  -- cliente
Barrera.Seguir;
```

**Workers:** los Workers llaman, para pedir y para entregar.
```ada
for i in 1..2*N loop
  select
    accept Pedir(d: out integer) do d := dato; end Pedir;
  or
    when (Pedir'count = 0) =>
      accept Entregar(r: in integer) do total := total + r; end Entregar;
  end select;
end loop;
```

**Terminación:** un `for` con la cantidad exacta de llamadas, o `or terminate;` como última opción del `select`.

## Lo que más se mezcla

| Ada | **No** es |
|---|---|
| `x := x + 1;` | `x =+ 1`, `x++` |
| `x: integer := 0;` | `int x = 0;` |
| `if c then ... end if;` | llaves `{ }` |
| `for i in 1..N loop ... end loop;` | `for i = 1 to N` |
| `Servidor.Pedir(x);` | `entry Pedir(x)` en la llamada |
| `end select;` · `end Pedir;` | olvidarlos |
