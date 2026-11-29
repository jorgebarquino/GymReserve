
# Gestión de incidencias de GymReserve

## 1. Objetivo

Registrar los errores y problemas que puedan aparecer durante el desarrollo y las pruebas de GymReserve.

## 2. Herramienta

Se utilizará GitHub Issues para registrar y consultar las incidencias.

## 3. Información de cada incidencia

Cada incidencia deberá incluir:
- Título y descripción.
- Pasos para reproducir el problema.
- Resultado esperado.
- Resultado obtenido.
- Prioridad y gravedad.
- Estado.
- Persona responsable.
- Solución aplicada.
- Comprobación posterior.

## 4. Ejemplo de incidencia simulada

**ID:** INC-01  
**Título:** El sistema permite superar el aforo de una sesión.  
**Tipo:** Ejemplo simulado, no corresponde a un error detectado realmente.  
**Prioridad:** Alta.  
**Estado:** Pendiente de comprobación.

**Descripción:** Se plantea el caso de que dos socios intenten reservar la última plaza disponible al mismo tiempo.

**Pasos para reproducir:**
1. Crear una sesión con una única plaza libre.
2. Acceder con dos usuarios diferentes.
3. Intentar reservar la sesión desde ambos usuarios al mismo tiempo.

**Resultado esperado:** Solo una reserva debe ser aceptada.

**Resultado obtenido:** Pendiente de ejecución.

**Solución propuesta:** Controlar la disponibilidad de plazas al registrar la reserva, evitando que dos solicitudes ocupen la misma última plaza.

**Verificación posterior:** Repetir la prueba de concurrencia y comprobar que el aforo no se supera.

## 5. Cierre de incidencias

Una incidencia solo se cerrará cuando se haya aplicado una solución y se haya comprobado que el problema ya no aparece.
