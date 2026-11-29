
# Matriz de criterios de aceptación de GymReserve

## 1. Objetivo

Relacionar las funcionalidades principales del proyecto con condiciones que permitan comprobar si están correctamente desarrolladas.

## 2. Matriz de aceptación

| Requisito funcional | Criterio verificable | Prueba relacionada | Evidencia necesaria | Estado |
|---|---|---|---|---|
| Consultar clases | Se muestran las sesiones disponibles, horarios y plazas | PR-01 | Captura del listado y datos almacenados | Pendiente |
| Realizar reservas | Un socio puede reservar una sesión con plazas disponibles | PR-02 | Registro de la reserva | Pendiente |
| Consultar reservas | El socio puede consultar sus propias reservas | PR-02 | Captura de la consulta | Pendiente |
| Cancelar reservas | El socio puede cancelar una reserva propia | PR-06 | Registro antes y después de cancelar | Pendiente |
| Evitar duplicados | No se permite duplicar una reserva incompatible | PR-04 | Resultado de la solicitud y datos almacenados | Pendiente |
| Controlar aforo | Nunca se supera el número máximo de plazas | PR-03 | Resultado de la prueba y registros | Pendiente |
| Controlar permisos | Cada rol solo puede realizar las operaciones autorizadas | PR-05 | Capturas o respuestas de la aplicación | Pendiente |
| Gestionar sesiones | Los usuarios autorizados pueden gestionar sesiones y horarios | Prueba de gestión | Capturas y registros de los cambios | Pendiente |
| Evitar conflictos | No se asignan horarios incompatibles a una misma sala o monitor | Prueba de conflictos | Resultado de la validación | Pendiente |
| Adaptación a móviles | La interfaz se puede utilizar en pantallas pequeñas | Prueba de interfaz | Capturas de diferentes resoluciones | Pendiente |

## 3. Requisitos no incluidos en la primera versión

Los pagos y las reservas de máquinas quedan fuera del alcance inicial de GymReserve. Por tanto, no forman parte de los criterios de aceptación de esta entrega.

## 4. Revisión

Los criterios se revisarán durante las pruebas. Un requisito solo se marcará como aceptado cuando exista una prueba realizada y una evidencia que demuestre su cumplimiento.
