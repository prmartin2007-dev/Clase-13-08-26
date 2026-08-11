# Business

> Contexto de negocio, modelo de valor y restricciones regulatorias.

---

## Contexto

Este proyecto nace como **caso práctico de un curso de vibe coding**: el
objetivo docente es construir un sistema real, con reglas de negocio reales,
donde las decisiones de arquitectura tengan consecuencias visibles.

Eso no lo convierte en un juguete. El criterio financiero de `docs/criterio/`
está escrito como si fuera a usarse de verdad, y las restricciones legales que
aparecen más abajo son las que aplicarían a un producto en producción. Se
respetan como si lo fuera.

---

## Propuesta de valor

**Para el cliente final:** un diagnóstico financiero con sus números, en
lenguaje que entiende, sin coste de entrada y sin tener que rellenar un
formulario.

**Para la asesora:** el diagnóstico inicial deja de consumirle horas. Recibe a
cada cliente con la foto financiera ya tomada, los cálculos hechos y las
señales de alerta marcadas.

El sistema **no sustituye a la asesora**: automatiza su fase mecánica. Todo lo
que requiere criterio —elegir productos concretos, fiscalidad, acompañar una
decisión difícil— sigue siendo suyo, y el producto lo dice explícitamente en
cada plan que emite.

---

## Modelo de uso previsto

El asesor despliega su propia instancia y comparte con cada cliente un enlace
único a su entrevista. El cliente conversa, recibe su plan, y el asesor lo ve
en su panel.

Monetización natural, aunque queda fuera del alcance actual: suscripción por
asesor, con límite de entrevistas por plan.

---

## Restricciones regulatorias · no negociables

Estas restricciones vienen del dominio, no de una preferencia técnica. Un
producto que las incumple no es «un producto mejorable»: es un producto que no
se puede publicar.

### No es asesoramiento financiero regulado

En España, el asesoramiento en materia de inversión es una actividad reservada
que requiere autorización de la CNMV. Este producto **no la tiene** y por tanto
ofrece orientación educativa.

Consecuencias prácticas, y todas son obligatorias:

- El descargo aparece **en todo plan emitido**, sin excepción, y también en la
  interfaz antes de empezar.
- **Nunca se nombran productos concretos.** «Un fondo indexado mundial» como
  categoría, sí. Una gestora, un fondo o un ticker, jamás.
- **Nunca se promete una rentabilidad.** Siempre horquillas y probabilidades,
  con los supuestos declarados.

### Protección de datos (RGPD)

El sistema trata datos financieros de personas identificables: ingresos,
deudas, patrimonio.

- **Consentimiento explícito** antes de la primera pregunta. Sin él, la
  entrevista no arranca.
- **Región europea** en el proveedor de base de datos.
- **Minimización**: no se pide ningún dato que el diagnóstico no necesite. Por
  eso la entrevista no desglosa gastos por categorías.
- El cliente puede **pedir la eliminación** de sus datos.

### Prudencia como criterio, no como estilo

Las reglas obligan a que todo supuesto sobre un dato incierto vaya sesgado
**contra el optimismo**: gastos e inflación al alza, ingresos y rentabilidad a
la baja. Y prohíben subir el nivel de riesgo para hacer que una meta cuadre.

Es una decisión de negocio antes que técnica: un sistema que le dice a alguien
que llegará a su meta cuando probablemente no llegue hace daño real.

---

## Riesgos del proyecto

| Riesgo | Mitigación |
|---|---|
| El modelo de lenguaje inventa una cifra en un plan | Separación estricta: el motor calcula, el modelo redacta. Ningún número se genera en el prompt. |
| El modelo rellena un dato que el cliente no dio | Prohibición explícita en el prompt y etiqueta `pendiente` obligatoria. Verificable con el guion de prueba. |
| Un cambio en las reglas no llega al motor | Los supuestos viven en un único archivo (`src/lib/motor/supuestos.ts`) y hay tests que verifican cada valor. |
| Filtración de datos financieros | El cliente nunca habla con la base de datos; sin políticas de acceso anónimo. |
| Un plan se interpreta como asesoramiento regulado | Descargo obligatorio, sin productos concretos, sin promesas. |
