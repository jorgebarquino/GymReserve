
# Indicadores de calidad de GymReserve

## 1. Objetivo

Definir indicadores que permitan comprobar que GymReserve cumple los requisitos previstos y funciona correctamente.

## 2. Indicadores

| Indicador | Qué se comprueba | Método | Resultado aceptable | Momento |
|---|---|---|---|---|
| Cumplimiento de requisitos | Que las funciones previstas estén implementadas | Comparación con los requisitos | Todos los requisitos esenciales comprobados | Al finalizar cada fase |
| Consulta de clases | Que aparezcan las sesiones y sus plazas disponibles | Comparar la aplicación con los datos almacenados | Información correcta y actualizada | En pruebas funcionales |
| Reservas | Que se pueda reservar una sesión disponible | Realizar una reserva de prueba | Reserva registrada correctamente | Durante la integración |
| Control de aforo | Que no se supere el número máximo de plazas | Intentar reservar cuando no quedan plazas | No se aceptan reservas por encima del aforo | En pruebas funcionales |
| Reservas duplicadas | Que un socio no pueda duplicar una reserva incompatible | Intentar repetir la misma reserva | El sistema rechaza la duplicación | En pruebas funcionales |
| Permisos | Que cada rol acceda solo a las funciones permitidas | Probar accesos con distintos roles | No se permiten acciones no autorizadas | En pruebas de seguridad |
| Conflictos de horarios | Que no se asignen sesiones incompatibles a una misma sala o monitor | Crear sesiones con horarios coincidentes | El sistema detecta el conflicto | En pruebas de gestión |
| Adaptación a móviles | Que la interfaz se visualice correctamente en pantallas pequeñas | Probar diferentes tamaños de pantalla | No hay desbordamientos ni elementos inutilizables | En pruebas de interfaz |
| Usabilidad | Que las operaciones principales sean comprensibles | Evaluación con usuarios | Los usuarios pueden completar las tareas sin dificultades importantes | En evaluación de usuarios |
| Integridad de datos | Que las reservas y sesiones se almacenen correctamente | Revisar los datos guardados | No hay registros incoherentes | En pruebas de integración |

## 3. Seguimiento de resultados

Los indicadores se revisarán durante las pruebas y se anotarán los resultados obtenidos. Los indicadores que todavía no se hayan comprobado permanecerán pendientes.

## 4. Criterio general

Se considerará que la calidad es adecuada cuando las funciones esenciales funcionen correctamente, no existan errores críticos conocidos y se respeten las reglas de reservas, aforo y permisos.
