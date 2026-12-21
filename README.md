# <img src="docs/parcela.svg" alt="Parcela" width="24" height="24" align="middle"> Property Prospecting

**Property Prospecting** es una aplicación B2B de captación inmobiliaria desarrollada con **Django y PostgreSQL**.

Cruza la oferta de viviendas con la demanda sin cubrir para que las agencias puedan priorizar la captación y coordinar el seguimiento comercial.

**¿Qué vivienda conviene captar primero?**

En Russafa, [seis viviendas](docs/galeria.md#seis-viviendas-empatadas) encajan con los siete compradores sin opción local. Cuando una pareja pide al menos dos dormitorios y 60 m², **[solo cuatro mantienen las siete coincidencias](docs/capturas/empate-despues.png)**.

Demo con 600 viviendas ficticias en 12 barrios de València. La aplicación completa se evalúa en privado.

[Caso](#el-piso-del-mercado) · [Galería](docs/galeria.md) · [Arquitectura](docs/arquitectura.md) · [Validación](docs/validacion.md)

<p align="center">
  <a href="docs/capturas/inicio.png"><picture>
    <source media="(max-width: 600px)" srcset="docs/capturas/movil-inicio.png" width="360">
    <img src="docs/capturas/inicio.png" width="100%" alt="Inicio de Inés con el piso de Russafa rebajado 15.000 €. Abrir la vista de escritorio">
  </picture></a>
</p>

[Inicio en escritorio](docs/capturas/inicio.png) · [Inicio en móvil](docs/capturas/movil-inicio.png)

## El piso del mercado

En un **ensayo independiente**, Inés Soler, de Bruma Inmobiliaria, mantiene los requisitos originales. Quiere captar [otro piso junto al mercado de Russafa](docs/galeria.md#la-ficha-del-piso). El precio ha bajado de **300.000 a 285.000 €**.

La rebaja le da un motivo para llamar. Antes de preguntar si el precio incluye los muebles, [compara tres pisos de superficie similar](docs/galeria.md#cómo-se-compara-con-otros-tres-pisos-de-russafa).

Los 300.000 € ya entraban en [el presupuesto de Clara y Martín](docs/galeria.md#para-quién-encaja). En la ficha separé el **encaje con la demanda** de la **disponibilidad en cartera**. El piso cumple los requisitos de la pareja, pero a Inés aún le falta el encargo del propietario.

## Qué cambia al incorporarlo

De los diez compradores que aceptan Russafa, siete siguen sin opción en el barrio. Cuando Inés registra el encargo y confirma la disponibilidad, **cuatro de esos siete ganan una alternativa local**.

| Dato | Antes | Después |
| --- | ---: | ---: |
| Sin opción local | 7/10 | 3/10 |
| Sin opción en Bruma | 13/31 | 10/31 |
| Por captar en Russafa | 38 | 10 |

Uno de los cuatro ya tenía una opción en otro barrio. Para los otros tres, **es la primera en toda la agencia**. Las diez candidatas que quedan en Russafa encajan con al menos uno de los tres compradores que siguen sin alternativa local. El catálogo conserva las 600 viviendas.

[Comparar la cobertura antes y después](docs/galeria.md#tras-incorporar-la-vivienda) · [Por qué cuatro compradores ganan una opción](docs/validacion.md#dos-decisiones-desde-el-mismo-punto-de-partida) · [Cómo se cuenta a cada comprador](docs/arquitectura.md#por-qué-las-cifras-del-barrio-y-de-la-agencia-difieren)

*Cobertura inicial de Bruma · Vista general de todos los barrios*

<p align="center">
  <a href="docs/capturas/cobertura-resumen.png"><picture>
    <source media="(max-width: 600px)" srcset="docs/capturas/movil-cobertura.png" width="360">
    <img src="docs/capturas/cobertura-resumen.png" width="100%" alt="Antes de captar, 13 de 31 compradores sin alternativa en la agencia y 7 de 10 en Russafa. Abrir la vista de escritorio">
  </picture></a>
</p>

[Cobertura en escritorio](docs/capturas/cobertura-resumen.png) · [Cobertura en móvil](docs/capturas/movil-cobertura.png)

<details>
<summary><strong>¿Por qué el empate pasa de seis viviendas a cuatro?</strong></summary>

Clara y Martín cuentan como una sola demanda. Los pisos de 176.500 € y 177.500 € dejan de cumplir sus requisitos de dos dormitorios y 60 m² como mínimo. Ambos tienen un solo dormitorio y pasan de siete a seis coincidencias. Los otros cuatro conservan las siete.

En este ensayo, el piso del mercado sigue por captar y queda fuera del empate. Encaja con cuatro de los siete compradores sin opción en Russafa.

[Comparar las seis candidatas](docs/galeria.md#seis-viviendas-empatadas) · [Ver las cuatro que mantienen el encaje](docs/capturas/empate-despues.png)

</details>

## Dos sesiones, una llamada

Inés confirma la misma tarea de seguimiento desde dos sesiones a la vez. La agenda registra **una sola actividad nueva**. La segunda petición espera, comprueba el vínculo de la tarea y recupera el identificador que guardó la primera.

Este fragmento de la prueba privada compara las dos respuestas JSON. La primera confirma la creación (HTTP 201) y la segunda devuelve el mismo identificador para la misma fecha (HTTP 200). [Una tercera conexión a PostgreSQL](docs/arquitectura.md#qué-observa-la-tercera-conexión) permite comprobar la espera.

```python
assert (first_status, second_status) == (201, 200)
activity_id = created["activity_id"]
assert created["already_completed"] is False
assert repeated == {"activity_id": activity_id, "already_completed": True}
```

[Cómo evito duplicar la llamada](docs/arquitectura.md#dos-sesiones-una-llamada) · [Qué comprobé en PostgreSQL](docs/validacion.md#pruebas-con-postgresql) · [Ver la ficha y la agenda en móvil](docs/galeria.md#en-el-móvil)

## Evaluación

**Diseño y desarrollo** · hivvan

El caso de estudio incluye capturas, decisiones de arquitectura, cinco fragmentos de Python y resultados de pruebas. La agencia, los perfiles, los anuncios, los precios y las operaciones son ficticios.

**Contacto para una demo privada** · [Perfil de @hivvandev en GitHub](https://github.com/hivvandev)

[Condiciones de evaluación](LICENSE.md) · [Autoría y créditos](THIRD_PARTY_NOTICES.md)
