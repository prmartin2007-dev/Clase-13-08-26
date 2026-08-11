# Roadmap

> Fases de construcción, en orden. Cada una termina con un criterio de
> aceptación verificable **sin leer código**: se comprueba usando la
> aplicación o mirando la base de datos.
>
> **No se empieza una fase sin haber pasado el criterio de la anterior.**

---

## Estado actual

| Pieza | Estado |
|---|---|
| Criterio financiero (R1–R10) | ✅ Heredado de las sesiones anteriores |
| Motor de cálculo (TypeScript) | ✅ Portado y verificado · 95 tests |
| Motor original (Python) | ✅ Conservado como oráculo |
| Esquema de base de datos | ✅ Escrito, sin aplicar |
| Documentación del proyecto | ✅ Completa |
| Aplicación | ⬜ Por construir |

---

## Fase 1 · Esqueleto

Montar el proyecto alrededor del motor que ya existe.

- Andamiaje de Next.js 16 + TypeScript + Tailwind, con pnpm.
- Vitest configurado.
- Variables de entorno a partir de `.env.example`.

⚠️ Lee «Trampas conocidas del stack» en `docs/architecture.md` **antes** de
empezar: `create-next-app` no funciona en esta carpeta tal cual, y pnpm 11
falla el install por los scripts de build.

**Hecho cuando:** `pnpm dev` abre la aplicación y `pnpm test` da **95 tests en
verde**.

---

## Fase 2 · Base de datos

- Proyecto de Supabase en **región europea**.
- Aplicar `supabase/migrations/0001_esquema_inicial.sql`.
- Clientes de Supabase: uno público y uno de servidor.

**Cómo aplicar el esquema — a mano, no por MCP.** El agente debe indicar al
usuario:

1. Abrir el proyecto en supabase.com → **SQL Editor**.
2. Copiar el contenido de `supabase/migrations/0001_esquema_inicial.sql`
   (desde el repositorio, para tener siempre la versión correcta).
3. Pegarlo y ejecutarlo ahí.

**No** propongas configurar el MCP de Supabase para esto, aunque lo tengas
disponible. Es más frágil que copiar y pegar: los comandos de instalación
cambian según el sistema operativo de cada alumno, y para ejecutar una
migración una sola vez no compensa el riesgo de que alguien se quede atascado
en la terminal. El MCP sigue siendo bienvenido más adelante, para tareas que sí
lo justifiquen (inspeccionar logs, generar tipos TypeScript) — decisión del
usuario, según el protocolo de MCPs de `CLAUDE.md`.

**Hecho cuando:** las tablas se ven en Supabase, con RLS activado en todas, y
la aplicación conecta sin errores.

---

## Fase 3 · La entrevista que habla

Chat funcional siguiendo `docs/criterio/plantilla-entrevista.md`, todavía sin
capturar datos.

- Ruta de servidor contra la API de Anthropic.
- Prompt de sistema con la plantilla: 8 bloques, una pregunta por mensaje, un
  rebote por variable, tono sin juicios.
- Cada mensaje se guarda en `mensajes`.

**Hecho cuando:** se puede mantener la conversación entera, las preguntas van
en orden y de una en una, y al recargar la página los mensajes siguen ahí.

---

## Fase 4 · La entrevista que escucha

**La fase decisiva del proyecto.** Aquí la conversación se vuelve datos.

- Herramienta `guardar_dato` con JSON Schema, las claves como enum.
- Reglas de etiquetado en el prompt.
- Estado de la ficha en el contexto de cada turno (captura al vuelo, un rebote
  por variable).
- Barra de progreso de los 8 bloques.

**Hecho cuando:** al conversar, los datos aparecen en la tabla `fichas` con la
etiqueta correcta. Se verifica con `material-clase/GUION-CLIENTE-PRUEBA.md`,
incluidas sus tres variantes.

El criterio real de esta fase: **la variante 1 del guion tiene que salir como
`estimado`.** Si sale `confirmado`, la fase no está terminada por mucho que el
chat funcione.

---

## Fase 5 · Confirmación y cierre

- Pantalla de resumen editable en lenguaje llano.
- Correcciones → `confirmado`.
- Cierre y versionado de la ficha.
- Consentimiento previo y descargo visible.

**Hecho cuando:** se llega al final, se corrige un dato, y en la base de datos
aparece cambiado y como `confirmado`. Y no se puede empezar sin consentir.

---

## Fase 6 · Diagnóstico

Conectar el motor, que ya está hecho.

- Clasificar la meta: patrimonio / renta de cartera / renta de negocio / mixta
  (§3 de `instrucciones-motor.md`). **Las de negocio no se convierten.**
- Determinar el modo del informe.
- Ejecutar el motor y guardar en `analisis` con versión de motor y reglas.

**Hecho cuando:** una ficha completa produce un análisis con probabilidad y
banda, y una ficha con negativa sobre deudas queda en modo suspendido sin
recomendación.

---

## Fase 7 · El plan en cristiano

- Redacción por el modelo de las 8 secciones fijas, **a partir del JSON del
  motor**. Ni un número generado por el modelo.
- Guardar en `planes` con su descargo.
- Página del plan para el cliente.

**Hecho cuando:** el plan se lee sin saber finanzas, y toda cifra que aparece
está también en `analisis`.

---

## Fase 8 · El panel de Marta

- Auth y tabla `asesores`.
- Listado ordenable por banda de probabilidad.
- Ficha de cliente con las tres vistas y las cuatro visualizaciones.

**Hecho cuando:** Marta identifica en menos de 30 segundos qué cliente tiene la
meta en riesgo.

---

## Fase 9 · Publicación

Despliegue en Vercel, variables de entorno en el servidor, `/security-review`,
y repaso de que no queda ninguna clave de servicio con prefijo público.

---

## Fuera del roadmap

Están en `mejoras/backlog.md`: envío de correos, exportar el plan a PDF,
recálculo masivo al cambiar reglas, multi-asesor con permisos.
