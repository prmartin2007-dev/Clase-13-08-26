# Flujos de usuario

---

## Flujo 1 · El cliente hace su entrevista

```
Enlace único ──▶ Consentimiento ──▶ Chat (8 bloques) ──▶ Confirmación ──▶ Plan
                      │                    │                   │
                   sin aceptar        se guarda cada       correcciones
                   no arranca          dato al vuelo       → confirmado
```

### Paso a paso

**1 · Llegada.** El cliente abre un enlace con el token de su entrevista. No
hay registro ni contraseña: el enlace *es* la credencial.

**2 · Consentimiento.** Se le explica qué datos se recogen y para qué. Tiene
que aceptar activamente. Sin aceptación, la conversación no empieza. Aquí
aparece también el descargo de orientación educativa.

**3 · Entrevista.** El asistente se presenta y recorre los 8 bloques de
`docs/criterio/plantilla-entrevista.md`. Una pregunta por mensaje.

Durante toda la conversación:

- Cada dato capturado se guarda al momento, con su etiqueta y su cita.
- La barra lateral marca los bloques completados.
- Si el cliente pide consejo a mitad, el asistente lo aplaza al final.
- Si suelta un dato fuera de orden, se registra y **no se vuelve a preguntar**.
- Máximo un rebote por variable. Después: se etiqueta y se avanza.

**4 · Confirmación.** Resumen editable de todo lo capturado. El cliente corrige
lo que haga falta; cada corrección pasa el dato a `confirmado`. Al aceptar, la
ficha se cierra y se versiona.

**5 · Cálculo.** Pantalla de espera mientras el motor trabaja. Es la única
espera larga del flujo, y conviene que se note que está pasando algo.

**6 · Plan.** Las 8 secciones en lenguaje llano. Descargable.

### Caminos alternativos

| Situación | Qué pasa |
|---|---|
| El cliente abandona a mitad | Lo capturado se conserva. Si vuelve con el mismo enlace, retoma donde lo dejó. |
| El enlace ha caducado | Se le indica que pida uno nuevo a su asesora. |
| Se niega a hablar de deudas | Se insiste **una vez** explicando por qué importa. Si mantiene la negativa, `deudas: pendiente` y el sistema entra en modo suspendido: hay diagnóstico descriptivo, pero no recomendación. Y se le dice por qué. |
| Falta otra variable crítica | El plan sale **condicionado**: escenarios «si X fuera…», sin propuesta ejecutable. |
| Flujo libre cero o negativo | El plan cambia de objetivo: estabilización (R8). No se propone cartera. |
| Su meta es la renta de un negocio propio | No se convierte a patrimonio (R6). El plan dice claramente que esa meta no se consigue invirtiendo. |
| Pasa de ~12 intercambios | Se cierra capturando lo que falte como `pendiente`. |

---

## Flujo 2 · Marta revisa su cartera de clientes

```
Login ──▶ Listado de clientes ──▶ Ficha de un cliente
                                        │
                          ┌─────────────┼─────────────┐
                     Diagnóstico    Ficha cruda    Plan entregado
                     (gráficos)     (trazabilidad)
```

**1 · Acceso.** Login con correo. Solo quien esté dado de alta como asesor
entra.

**2 · Listado.** Una fila por cliente: nombre, meta, plazo, banda de
probabilidad y estado de la entrevista. Ordenable por banda, que es como se
detecta a quién hay que llamar.

**3 · Ficha del cliente.** Tres vistas:

- **Diagnóstico** — las cuatro visualizaciones. Es la vista por defecto.
- **Ficha cruda** — los 14 datos con su etiqueta y la cita literal del cliente.
  Es la trazabilidad: responde «¿de dónde sale este número?».
- **Plan** — lo que se le entregó al cliente, tal cual lo vio.

**4 · Pendientes.** Visibles en la ficha: qué falta y cómo cambiaría el plan si
se supiera.

---

## Flujo 3 · Alta de una entrevista

Marta crea un cliente, el sistema genera un enlace con token y caducidad, y
ella se lo hace llegar. Fuera de alcance ahora mismo: que el sistema envíe el
correo por su cuenta.

---

## Qué NO existe en ningún flujo

- Registro de cliente con contraseña. El token del enlace basta y evita
  guardar credenciales de gente que entra una vez.
- Edición del plan por parte de Marta. Si algo está mal, se corrige la ficha y
  se recalcula: así el plan siempre es trazable hasta sus datos.
- Recálculo automático al cambiar las reglas. Los informes emitidos guardan con
  qué versión se calcularon; rehacerlos es una acción deliberada.
