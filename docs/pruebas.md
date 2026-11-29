
# Plan de pruebas de GymReserve

## 1. Objetivo

Comprobar que las funcionalidades de GymReserve cumplen los requisitos establecidos y detectar errores antes de entregar el proyecto.

## 2. Tipos de pruebas

- **Pruebas funcionales:** comprobar las operaciones de consulta, reserva y cancelación.
- **Pruebas de validación:** comprobar que los datos introducidos sean correctos.
- **Pruebas de integración:** comprobar la comunicación entre la aplicación, la API y la base de datos.
- **Pruebas de permisos:** comprobar las funciones disponibles para cada tipo de usuario.
- **Pruebas de interfaz:** comprobar la visualización y el uso desde distintos dispositivos.
- **Pruebas de concurrencia:** comprobar que dos usuarios no puedan ocupar la misma última plaza.

## 3. Cuándo se realizarán

Las pruebas se realizarán durante el desarrollo de cada funcionalidad y especialmente cuando se integren los distintos componentes de la aplicación.

## 4. Casos de prueba previstos

| ID | Funcionalidad | Procedimiento | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|---|
| PR-01 | Consultar sesiones | Acceder al listado de clases disponibles | Se muestran las sesiones y plazas correctas | Pendiente de ejecución | Pendiente |
| PR-02 | Realizar reserva | Acceder como socio y reservar una sesión con plazas libres | La reserva se registra correctamente | Pendiente de ejecución | Pendiente |
| PR-03 | Control de aforo | Intentar reservar una sesión sin plazas disponibles | El sistema rechaza la reserva | Pendiente de ejecución | Pendiente |
| PR-04 | Evitar duplicados | Intentar reservar dos veces la misma sesión | El sistema evita la duplicación | Pendiente de ejecución | Pendiente |
| PR-05 | Control de permisos | Acceder a una función restringida con un usuario sin permisos | El acceso es rechazado | Pendiente de ejecución | Pendiente |
| PR-06 | Cancelación | Cancelar una reserva propia | La reserva queda cancelada y se actualizan las plazas | Pendiente de ejecución | Pendiente |

## 5. Registro de fallos

Cuando una prueba falle:
1. Se anotará el identificador de la prueba.
2. Se describirá el error y los pasos para reproducirlo.
3. Se registrará una incidencia en GitHub Issues.
4. Se corregirá el problema.
5. Se repetirá la prueba para comprobar que está solucionado.

## 6. Cierre de las pruebas

Una prueba solo se marcará como superada cuando se haya ejecutado y el resultado coincida con el esperado. Si todavía no se ha realizado, seguirá figurando como pendiente.
