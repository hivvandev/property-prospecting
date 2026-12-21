# Decisiones de arquitectura

[Caso de Russafa](../README.md) · [Galería](galeria.md) · [Validación](validacion.md)

Si Inés registra el encargo mientras alguien consulta [Cobertura](#por-qué-las-cifras-del-barrio-y-de-la-agencia-difieren), el resumen y las candidatas deben reflejar **el mismo momento**. Si dos sesiones confirman [la misma llamada](#dos-sesiones-una-llamada), la agenda debe guardar **una sola actividad nueva**.

## Dónde se aplican las reglas

**Max** es la edición de Property Prospecting utilizada en esta demo. Elegí un **monolito modular** para que la ficha, la agenda y Cobertura compartieran los datos y las comprobaciones de acceso.

| Capa | Función en la demo |
| --- | --- |
| Interfaz | Plantillas de Django, CSS y JavaScript para navegar por la ficha y editar borradores. |
| Servidor | La aplicación en Python 3.14 y Django 5.2 valida permisos y formularios antes de guardar. |
| Datos | PostgreSQL 17 permite leer datos del mismo momento y agrupar escrituras en una transacción. |
| Entorno | Docker Compose aísla cada instalación local. El lanzador permite retomarla o crear otra. |

El servidor comprueba la agencia y los permisos del usuario de la sesión. En [Demandas](galeria.md#para-quién-encaja), Inés ve sus seis demandas vigentes. En [Cobertura](galeria.md#dónde-conviene-llamar-primero), su perfil le permite consultar el resumen del equipo, que abarca 31 compradores.

Este caso incluye cinco extractos de la implementación y sus pruebas. La aplicación ejecutable se conserva en la edición privada.

## Una ficha abierta en dos ventanas

Inés escribe una nota en una ventana y guarda **En revisión** en la otra. La primera ventana aún indica **Pendiente de revisar**. Al enviar la nota, el servidor detecta que el estado comercial cambió desde que se abrió la ficha y que la selección enviada difiere del estado actual. Devuelve **HTTP 409** para evitar sobrescribir el cambio.

Comprobar el estado al guardar evita bloquear la ficha mientras Inés escribe. En el [ensayo de navegador](validacion.md#pruebas-en-el-navegador), la ficha mantuvo **En revisión** y la nota quedó visible en la ventana original, sin guardar. No se comprobó la recuperación del borrador tras recargar.

## Por qué las cifras del barrio y de la agencia difieren

Al incorporar el piso, [cuatro compradores ganan una opción en Russafa](../README.md#qué-cambia-al-incorporarlo). Uno ya tenía una alternativa en otro barrio. Por eso el total de la agencia mejora en tres. Un comprador puede aparecer en varios barrios y cuenta una sola vez en el resumen de la agencia.

Cuando la vista de Cobertura inicia su propia transacción, la configura en modo de solo lectura con el nivel de aislamiento **REPEATABLE READ** antes de consultar la agencia. Así, el resumen y la lista de candidatas reflejan el mismo momento. Si ya hay una transacción abierta, este fragmento conserva la configuración existente.

```python
own_transaction = transaction.get_autocommit()
with transaction.atomic():
    if own_transaction:
        # La vinculación, la revisión de criterios y la cartera deben pertenecer al mismo corte.
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
```

Con `REPEATABLE READ`, **la primera consulta de datos fija la instantánea**. El resumen y la lista de candidatas comparten esa instantánea porque se calculan dentro de la misma transacción. El extracto muestra la configuración y omite las consultas del informe.

En la [prueba con dos conexiones](validacion.md#pruebas-con-postgresql), una confirmó el encargo mientras la otra calculaba el informe. La consulta en curso mantuvo las 38 candidatas iniciales. Al volver a calcular en otra transacción quedaron 10.

Calcular el informe al abrirlo implica volver a evaluar las coincidencias en cada consulta. Para esta muestra de 600 viviendas preferí asumir ese coste. Mantener contadores precalculados exigiría identificar cuáles actualizar con cada cambio de presupuesto, requisitos, precio o disponibilidad.

## Dos sesiones, una llamada

Inés tiene abierta [la tarea de seguimiento](galeria.md#retomar-la-llamada) en dos sesiones. Desactivar el botón en una de ellas deja la otra libre para confirmar. Para evitar el duplicado, el servidor comprueba dentro de una transacción si la tarea ya tiene una actividad vinculada.

El fragmento solicita el bloqueo de la ficha y después busca y bloquea la tarea por identificador, ficha y persona asignada. La función que obtiene la ficha también bloquea la fila de la agencia y vuelve a comprobar los permisos. Su implementación queda fuera del extracto.

```python
@login_required
@require_POST
@transaction.atomic
def complete_action(request, pk, action_id):
    record = report_record(request, pk, lock=True)
    action = get_object_or_404(
        PlannedAction.objects.select_for_update(),
        pk=action_id,
        opportunity=record,
        assignee=request.user,
    )
```

La comprobación del vínculo queda fuera del extracto. Cada petición la realiza **después de obtener el bloqueo**. Si la primera acaba de registrar la llamada, la segunda reutiliza su identificador cuando la fecha es compatible. Mientras dura la transacción, otras escrituras que requieren esos bloqueos pueden tener que esperar.

| HTTP | Respuesta JSON para la misma tarea |
| --- | --- |
| **201** | El primer envío crea la actividad y la vincula a la tarea. |
| **200** | Un reintento con la misma fecha o sin fecha devuelve el identificador existente. |
| **409** | Un reintento con otra fecha válida se rechaza. Se conservan la actividad y su fecha original. |

El formulario HTML redirige al usuario tras una confirmación correcta. El HTTP 409 de la agenda protege **la fecha de una llamada ya registrada**. El de [la ficha abierta en dos ventanas](#una-ficha-abierta-en-dos-ventanas) protege **el estado comercial**.

### Qué observa la tercera conexión

En la prueba privada, dos sesiones del mismo usuario usan conexiones distintas a PostgreSQL. Una tercera conexión comprueba **qué petición está esperando y qué cambios son visibles**.

1. La primera petición crea la actividad. La prueba la detiene antes de guardar el vínculo y lanza la segunda petición con la misma fecha.
2. La tercera conexión consulta `pg_blocking_pids` y confirma que la segunda petición espera a la primera. La consulta identifica el proceso que la bloquea, aunque por sí sola no identifica la fila concreta. Durante la espera, la tercera conexión aún ve la tarea sin vínculo y cero actividades.
3. Al liberar la primera petición, [las dos respuestas JSON](../README.md#dos-sesiones-una-llamada) devuelven el mismo identificador. La prueba comprueba que la tarea apunta a esa actividad.

El extracto comprueba que las tres conexiones usan procesos distintos. La prueba falla si en diez segundos PostgreSQL no identifica al primer proceso como bloqueador del segundo.

```python
assert len({db.info.backend_pid, first_pid, waiting_pid}) == 3
deadline = monotonic() + 10
while (
    first_pid
    not in db.execute("SELECT pg_blocking_pids(%s)", (waiting_pid,)).fetchone()[0]
):
    assert monotonic() < deadline, "La segunda sesión no esperó el cierre de la primera"
```

La ficha de esta prueba empezó vacía y terminó con una sola actividad. En otro ensayo, la de Russafa ya tenía una llamada del día anterior. Al confirmar la tarea de hoy y repetir la petición, se conservaron todos los identificadores anteriores y se añadió **una actividad por la tarea confirmada**.

### Qué ocurre si falla el guardado

La prueba privada provoca una excepción después de insertar la actividad y antes de vincularla. La transacción revierte la inserción. El fragmento comprueba el resultado y el reintento posterior. La tarea queda pendiente, la ficha sigue sin actividades y la siguiente petición registra una.

```python
assert PlannedAction.objects.get(pk=action).activity_id is None
assert not record.activities.exists()
assert post(browser, "complete-action", [record.pk, action]).status_code == 201
assert record.activities.count() == 1
```

## Alcance de las pruebas

La [validación de Max](validacion.md) recoge los resultados de la edición privada. El ensayo de concurrencia utiliza dos sesiones de una cuenta. Los [dos rechazos de acceso documentados](validacion.md#pruebas-con-postgresql) corresponden a tareas de la agenda. El aislamiento entre agencias en otros escenarios requiere pruebas específicas.

[Volver al caso](../README.md) · [Ver la agenda](galeria.md#retomar-la-llamada) · [Condiciones de evaluación](../LICENSE.md)
