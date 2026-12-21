# Cómo se comprobó el caso de Russafa

[Caso de Russafa](../README.md) · [Galería](galeria.md) · [Arquitectura](arquitectura.md)

**Property Prospecting · Max · València**

Estos resultados proceden de la **ejecución local de la edición privada** del 21 de diciembre de 2026. La demo de Max reunía 600 viviendas ficticias en 12 barrios de València. El entorno utilizaba Python 3.14.10, Django 5.2.20 y PostgreSQL 17.12.

## Dos decisiones desde el mismo punto de partida

Cada ensayo empezó en una instalación nueva con la misma muestra. Contrasté los totales y la lista de candidatas de la interfaz con un recuento por comprador. Ambos cálculos utilizan las reglas de compatibilidad de Max. La comparación comprueba **cómo se agrupan y presentan los resultados**. Evaluar las reglas por separado requeriría una referencia independiente.

**1. Concretar los mínimos de Clara y Martín.** La pareja pidió al menos dos dormitorios y 60 m². De las [seis viviendas empatadas](galeria.md#seis-viviendas-empatadas), cuatro mantuvieron las siete coincidencias y dos bajaron a seis. El piso del mercado seguía por captar. Se mantuvieron las 38 candidatas y los siete compradores sin opción en Russafa.

**2. Incorporar el piso del mercado por 285.000 €.** Con los requisitos originales, Inés registró el encargo y confirmó la disponibilidad. Los compradores sin opción en Russafa [pasaron de 7 a 3 sobre 10](galeria.md#tras-incorporar-la-vivienda). En toda la agencia pasaron de 13 a 10 sobre 31. Quedaron 10 de las 38 candidatas. Al reiniciar la misma instalación se conservaron los recuentos y la lista.

**¿Por qué quedan diez candidatas?** De las 38 candidatas iniciales, el piso del mercado entra en cartera. Otras 27 viviendas salen de la lista porque solo encajaban con compradores que ya tienen una alternativa en Russafa. Quedan **10 candidatas** (38 − 1 − 27). Las capturas muestran los totales y las primeras fichas. Para identificar esas 27 viviendas comparé las listas completas de la edición privada.

**¿Por qué ganan una opción cuatro compradores si el piso encajaba con siete?** El recuento de la demo identificó a siete compradores compatibles entre los diez que aceptaban Russafa. Tres ya tenían una opción en el barrio. **Solo cuatro** estaban también entre los siete que carecían de alternativa local. Las capturas muestran los totales. El desglose procede del recuento por comprador.

## Resultados de la edición privada

| Pruebas | Resultado registrado |
| --- | --- |
| pytest | Aplicación y base de datos. 172 casos recogidos, 172 aprobados, 0 fallidos y 0 omitidos. |
| unittest | Lanzador local. 23 pruebas ejecutadas con resultado global `OK`. |

Los recorridos de navegador se registraron por separado. El informe no incluye una medición de cobertura de código.

## Pruebas con PostgreSQL

- **[Lectura de Cobertura](arquitectura.md#por-qué-las-cifras-del-barrio-y-de-la-agencia-difieren).** Otra conexión confirmó el encargo durante la consulta. El informe conservó el resumen y la lista iniciales. La siguiente transacción reflejó ambos cambios.
- **[Confirmación simultánea](arquitectura.md#qué-observa-la-tercera-conexión).** Una tercera conexión observó la espera entre dos sesiones del mismo usuario. Ambas recibieron el mismo identificador y la tarea quedó vinculada a una actividad nueva.
- **[Fallo y reintento](arquitectura.md#qué-ocurre-si-falla-el-guardado).** Tras la excepción, la tarea seguía pendiente y la ficha sin la actividad nueva. El reintento añadió una actividad.
- **Acceso a la agenda.** Un compañero intentó completar una tarea ajena. La persona asignada lo intentó tras perder el acceso a la agencia. El servidor rechazó ambas peticiones. La tarea siguió pendiente y no se creó ninguna actividad.

## Pruebas en el navegador

Playwright 1.61.1 recorrió Max en Chromium 149.0.7827.55 a **1440 × 900** y **390 × 844** píxeles. Se comprobaron la navegación, el [conflicto al editar una ficha](arquitectura.md#una-ficha-abierta-en-dos-ventanas), el registro de la llamada y la persistencia tras reiniciar.

**Incidencia abierta.** En la primera ejecución del recorrido de captación a 390 px, Chromium notificó la cancelación de un script. El grupo completo de navegación y captación pasó en ambos tamaños al repetirlo en instalaciones nuevas con las mismas pruebas. La causa sigue sin determinarse.

## Cómo interpretar la evidencia

Las capturas muestran estados concretos de la demo. La revisión del portfolio comprueba los documentos, las imágenes y sus enlaces. Para reproducir las pruebas de la aplicación se necesita la edición privada, que incluye el programa, la muestra y las pruebas ejecutables.

El móvil se emuló en el navegador. Quedan por evaluar el uso en dispositivos físicos, el rendimiento con carteras mayores y la utilidad del orden de captación con equipos reales. Las coincidencias miden compatibilidad con los criterios registrados. El ensayo termina antes de cualquier reserva o venta.

[Solicitar una evaluación](../README.md#evaluación) · [Decisiones de arquitectura](arquitectura.md) · [Volver al resultado](../README.md#qué-cambia-al-incorporarlo)
