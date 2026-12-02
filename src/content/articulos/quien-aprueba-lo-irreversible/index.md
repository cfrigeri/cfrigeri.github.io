---
titulo: "¿Quién aprueba lo irreversible? El rol del Human-in-the-Loop en sistemas agénticos"
resumen: "Cuándo un agente de IA debe frenar y pedir aprobación humana, cómo diseñar ese punto de control sin matar la automatización, y ejemplos reales en software, finanzas, soporte y seguridad."
fecha: 2026-12-03
etiquetas: ["ia-agentica", "gobernanza", "human-in-the-loop", "arquitectura"]
borrador: false
---

Los sistemas de IA dejaron de ser asistentes que conversan.

Hoy hay agentes que ejecutan código, operan sobre bases de datos y disparan transacciones reales.

Esto abre una pregunta de diseño que no se puede dejar para después: **¿dónde termina la autonomía del modelo y dónde empieza la responsabilidad humana?**

El patrón *Human-in-the-Loop* (HITL) responde a esa pregunta. No se trata de "supervisar a la IA" en general. Se trata de poner puntos de control deliberados, en la arquitectura, justo antes de que una acción tenga un impacto que no se puede deshacer.

## Qué es Human-in-the-Loop

En un sistema agéntico, HITL es un patrón en el que el flujo automatizado **se detiene de forma determinística** y exige que una persona valide, corrija o apruebe antes de seguir.

Determinística quiere decir que la pausa no depende de que el modelo "decida" pedir permiso. Está en el código del flujo.

Para entender su alcance conviene compararlo con los otros dos modelos de control:

![Diagrama de flujo](patrones.jpg "Arquitectura principal del sistema")

| Modelo de control | Cómo opera | Nivel de autonomía |
|---|---|---|
| **Human-in-the-Loop (HITL)** | El agente propone la acción, prepara el contexto y espera aprobación explícita para ejecutarla. | **Bajo / controlado:** ningún cambio crítico ocurre sin firma humana. |
| **Human-on-the-Loop (HOTL)** | El agente ejecuta solo, mientras una persona monitorea tableros en tiempo real y puede interrumpirlo (*kill-switch*). | **Medio / supervisado:** se interviene por excepción o anomalía. |
| **Human-out-of-the-Loop (HOOTL)** | El agente opera de punta a punta sin intervención humana, dentro de límites predefinidos. | **Alto / total:** solo para tareas de bajo riesgo o totalmente reversibles. |

Un mismo sistema puede usar los tres. La pregunta no es cuál elegir, sino **qué acción va en cada uno**.

## El error más común: pedir permiso para todo

La implementación ingenua de HITL es pedir confirmación en cada paso.

El resultado es predecible. El operador empieza a apretar "Aceptar" sin leer. Eso se llama **fatiga de aprobación**, y es peor que no tener control: da una sensación de seguridad que no existe.

Además, se pierde todo el valor de automatizar.

Un buen diseño se apoya en tres criterios.

### 1. La frontera de la irreversibilidad

El criterio para frenar no es qué tan compleja es la tarea. Es **cuánto cuesta deshacerla**.

Leer registros o redactar un borrador es reversible.
Ejecutar un `DROP TABLE`, transferir fondos o mandar un correo masivo a clientes, no.

### 2. El radio de impacto (*blast radius*)

Cuanto mayor es el daño posible de un error, ya sea operativo, financiero o reputacional, más estricto tiene que ser el umbral de aprobación.

Un reembolso de bajo monto y el bloqueo de una subred completa no pueden pasar por el mismo filtro.

### 3. Contexto accionable en el punto de decisión

Un buen punto de control no pregunta "¿Desea continuar? [S/N]".

Muestra:

- el *diff* exacto o los parámetros que se van a enviar,
- el impacto estimado,
- el nivel de confianza del agente.

Con eso, la persona decide en segundos y con fundamento. Sin eso, aprueba a ciegas.

## Ejemplos concretos

En entornos productivos, HITL aparece donde el margen de error es mínimo.

**Desarrollo de software y DevOps.** Un agente analiza un incidente en producción, escribe el parche, corre las pruebas en un entorno aislado y abre un *pull request*. El *merge* y el despliegue quedan bloqueados hasta que un ingeniero revisa el código y aprueba el pipeline.

**Servicios financieros y tesorería.** Un flujo automatizado concilia facturas, detecta vencimientos y arma lotes de pagos. Valida saldos y límites por su cuenta, pero exige la firma electrónica de un apoderado antes de impactar el movimiento contable definitivo.

**Soporte al cliente.** Ante un reclamo complejo, el agente consulta el historial, calcula la compensación según la política vigente y redacta la respuesta. Si el monto supera un umbral, el caso pasa a un supervisor con el borrador listo para aprobar con un clic.

**Seguridad (SOC).** Ante tráfico anómalo, el agente puede aislar solo un contenedor de pruebas, porque es reversible. Pero pide autorización explícita a un analista antes de revocar credenciales críticas o bloquear subredes en producción.

Fijate el patrón: en todos los casos el agente hace el 90% del trabajo. La persona solo interviene en el último paso, el que no tiene vuelta atrás.

Es la misma lógica de la doble firma que desarrollé en [Gobernar agentes de IA como un banco](/articulos/gobernar-agentes-como-un-banco): escalar solo lo que supera un umbral de riesgo.

## Para cerrar

Delegar la ejecución en la IA no es delegar la responsabilidad.

El valor de un sistema agéntico bien diseñado está en combinar la velocidad de análisis de la máquina con el criterio humano, justo en el umbral de lo irreversible.
