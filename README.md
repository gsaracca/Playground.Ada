# Playground.Ada

Colección de ejemplos y experimentos en el lenguaje de programación **Ada**, orientados a explorar las capacidades de concurrencia nativa del lenguaje mediante el modelo de **tareas (tasks)** y la comunicación por **rendezvous**.

---

## Contenido

### `Test_Task.adb` — Rendezvous con bucle selectivo

**Procedimiento principal:** `Show_Rendezvous_Loop`

Este archivo demuestra el uso de tareas concurrentes en Ada, específicamente el mecanismo de **rendezvous** con una estructura `select` en bucle. Es un ejemplo canónico de sincronización productor-consumidor donde el hilo principal controla el estado de una tarea secundaria.

#### Estructura del programa

```
Show_Rendezvous_Loop
├── task T
│   ├── entry Reset
│   └── entry Increment
└── Cuerpo principal (main)
```

#### Tarea `T`

| Elemento | Descripción |
|---|---|
| **Variable interna** | `Cnt : Integer := 0` — contador privado de la tarea |
| **Entry `Reset`** | Pone `Cnt` en `0` e imprime `"Reset"` |
| **Entry `Increment`** | Incrementa `Cnt` en 1 e imprime el valor actual |
| **Terminación** | Cláusula `terminate` — la tarea finaliza cuando el cuerpo principal termina y no hay llamadas pendientes |

La tarea ejecuta un **bucle `select` infinito** con tres alternativas:

```ada
loop
   select
      accept Reset do ... end Reset;
   or
      accept Increment do ... end Increment;
   or
      terminate;
   end select;
end loop;
```

Esto permite que la tarea acepte cualquiera de las dos entradas de forma no determinista, o que se autodestruya limpiamente cuando el programa principal concluye.

#### Flujo de ejecución del cuerpo principal

1. Imprime `"In Main"`.
2. Llama a `T.Increment` **4 veces** → contador llega a `4`.
3. Llama a `T.Reset` → contador vuelve a `0`.
4. Llama a `T.Increment` **4 veces** → contador llega de nuevo a `4`.
5. El cuerpo principal termina; la tarea `T` acepta la alternativa `terminate` y finaliza.

#### Salida esperada

```
In Main
In T's loop ( 1)
In T's loop ( 2)
In T's loop ( 3)
In T's loop ( 4)
Reset
In T's loop ( 1)
In T's loop ( 2)
In T's loop ( 3)
In T's loop ( 4)
```

> **Nota:** el orden exacto de las líneas de salida puede variar ligeramente entre ejecuciones por la naturaleza concurrente del programa, aunque en la práctica el rendezvous garantiza sincronización punto a punto.

---

## Conceptos Ada ilustrados

| Concepto | Descripción |
|---|---|
| **Task** | Unidad de concurrencia nativa de Ada; equivalente a un hilo con interfaz bien definida |
| **Entry** | Punto de sincronización que el cuerpo principal puede llamar y la tarea puede aceptar |
| **Rendezvous** | Encuentro bloqueante entre llamador y tarea; ambos esperan hasta que el otro esté listo |
| **`select` / `accept`** | Selección no determinista entre múltiples entradas disponibles |
| **`terminate`** | Alternativa especial que permite la terminación cooperativa de la tarea |

---

## Compilación y ejecución

Requiere un compilador Ada compatible con **Ada 95** o superior (e.g., [GNAT](https://www.adacore.com/gnat-community)).

```bash
# Compilar
gnatmake Test_Task.adb

# Ejecutar
./show_rendezvous_loop
```

O usando `gprbuild` con un proyecto `.gpr`:

```bash
gprbuild -P proyecto.gpr
```

---

## Referencias

- [Ada Reference Manual — Tasks and Synchronization](https://www.adaic.org/resources/add_content/standards/12rm/html/RM-9.html)
- [AdaCore Learn — Introduction to Ada: Tasks](https://learn.adacore.com/courses/intro-to-ada/chapters/tasking.html)
