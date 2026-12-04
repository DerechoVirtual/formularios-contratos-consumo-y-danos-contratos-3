---
name: indice
description: "Índice de los 40 formularios de Contratos civiles y consumo — Contratos y pactos III. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Contratos civiles y consumo — Contratos y pactos III: índice de formularios

> Plugin `formularios-contratos-consumo-y-danos-contratos-3` · 40 formularios · normativa revisada el 25-11-2026.

## Qué es

Para los contratos entre particulares y con consumidores: compraventa, préstamo, permuta, obra y servicios, renta vitalicia, arras y opción de compra, reclamaciones de consumo y cláusulas abusivas, y resolución e incumplimiento de contratos. Los accidentes, seguros y daños están en `formularios-accidentes-y-responsabilidad-civil`.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-contratos-consumo-y-danos-contratos-3:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-contratos-consumo-y-danos`: Demandas y solicitudes I
- `formularios-contratos-consumo-y-danos-demandas-2`: Demandas y solicitudes II
- `formularios-contratos-consumo-y-danos-demandas-3`: Demandas y solicitudes III
- `formularios-contratos-consumo-y-danos-escritos-y-documentos`: Contestaciones y oposiciones, Escritos de trámite, Comunicaciones y cartas y Actas, estatutos y escrituras
- `formularios-contratos-consumo-y-danos-contratos-1`: Contratos y pactos I
- `formularios-contratos-consumo-y-danos-contratos-2`: Contratos y pactos II

### Contratos, pactos y cláusulas (40)

| Código | Formulario | Skill |
|---|---|---|
| CIV-0687 | Contrato de promesa bilateral de compraventa | `contrato-promesa-bilateral-compraventa-civ-0687` |
| CIV-0728 | Contrato de transacción para poner fin a un pleito ya iniciado | `contrato-transaccion-poner-fin-pleito-ya-iniciado-civ-0728` |
| CIV-0730 | Contrato de venta de un local comercial | `contrato-venta-local-comercial-civ-0730` |
| CIV-0739 | Contrato de venta a plazos de bienes muebles conforme a la Ley de Venta a Plazos | `contrato-venta-plazos-bienes-muebles-conforme-ley-civ-0739` |
| CIV-0740 | Contrato de venta a plazos de bienes muebles conforme a la Ley de Consumidores y Usuarios de 2007 | `contrato-venta-plazos-bienes-muebles-conforme-ley-civ-0740` |
| CIV-0791 | Contrato por el que se ceden créditos | `contrato-ceden-creditos-civ-0791` |
| CIV-0793 | Contrato de permuta de una vivienda por obra a edificar | `contrato-permuta-vivienda-obra-edificar-civ-0793` |
| CIV-0795 | Contrato por el que se ceden derechos | `contrato-ceden-derechos-civ-0795` |
| CIV-0799 | Contrato de venta de una vivienda urbana | `contrato-venta-vivienda-urbana-civ-0799` |
| CIV-0832 | Contrato de resolución de compraventa de vivienda adjudicada a otro, con restitución y mejora | `contrato-resolucion-compraventa-vivienda-adjudicada-civ-0832` |
| CIV-0834 | Contrato de restitución de un bien recibido de mala fe por error de entrega | `contrato-restitucion-bien-recibido-mala-fe-error-civ-0834` |
| CIV-0837 | Contrato de promesa de compraventa de inmueble con cláusula penal y pago aplazado | `contrato-promesa-compraventa-inmueble-clausula-penal-civ-0837` |
| CIV-0839 | Contrato de restitución y mejora de un bien mueble transmitido sin consentimiento | `contrato-restitucion-mejora-bien-mueble-transmitido-civ-0839` |
| CIV-0842 | Contrato de renta vitalicia con garantía y condición resolutoria | `contrato-renta-vitalicia-garantia-condicion-resolutoria-civ-0842` |
| CIV-2547 | Contrato para devolver un pago duplicado hecho por error a quien no era el acreedor | `contrato-devolver-pago-duplicado-hecho-error-quien-no-civ-2547` |
| CIV-2548 | Contrato en que se reconoce un cobro indebido sin obligación de restituir | `contrato-reconoce-cobro-indebido-sin-obligacion-civ-2548` |
| CIV-2551 | Contrato de préstamo de dinero sin intereses | `contrato-prestamo-dinero-sin-intereses-civ-2551` |
| CIV-2567 | Contrato de secuestro convencional de bienes muebles en litigio | `contrato-secuestro-convencional-bienes-muebles-litigio-civ-2567` |
| CIV-2570 | Contrato de renta vitalicia a cambio de la cesión de una finca | `contrato-renta-vitalicia-cambio-cesion-finca-civ-2570` |
| CIV-2574 | Contrato de permuta de un solar a cambio de edificación futura | `contrato-permuta-solar-cambio-edificacion-futura-civ-2574` |
| CIV-2575 | Contrato simplificado de venta de un bien ganancial | `contrato-simplificado-venta-bien-ganancial-civ-2575` |
| CIV-2577 | Contrato privado de permuta de bienes | `contrato-privado-permuta-bienes-civ-2577` |
| CIV-2579 | Contrato de promesa de compraventa con entrega de arras | `contrato-promesa-compraventa-entrega-arras-civ-2579` |
| CIV-2580 | Contrato de venta a plazos de un inmueble con condición resolutoria | `contrato-venta-plazos-inmueble-condicion-resolutoria-civ-2580` |
| CIV-2595 | Contrato vitalicio de cesión de un negocio a cambio de una renta vitalicia | `contrato-vitalicio-cesion-negocio-cambio-renta-civ-2595` |
| CIV-2596 | Contrato privado por el que el deudor cede un crédito a su acreedor para saldar la deuda | `contrato-privado-deudor-cede-credito-acreedor-saldar-civ-2596` |
| CIV-2597 | Contrato de renta vitalicia a cambio de una finca con hipoteca que garantiza el pago | `contrato-renta-vitalicia-cambio-finca-hipoteca-civ-2597` |
| CIV-2598 | Contrato de renta vitalicia a cambio de una finca con cláusula resolutoria y cláusula penal | `contrato-renta-vitalicia-cambio-finca-clausula-civ-2598` |
| CIV-2604 | Contrato privado de reconocimiento de deuda con compensación y plazos de pago | `contrato-privado-reconocimiento-deuda-compensacion-civ-2604` |
| CIV-2610 | Contrato para comprar una vivienda de protección oficial con financiación cualificada | `contrato-comprar-vivienda-proteccion-oficial-civ-2610` |
| CIV-2612 | Contrato privado de compraventa de vivienda con pago aplazado financiado mediante crédito al consumo | `contrato-privado-compraventa-vivienda-pago-aplazado-civ-2612` |
| CIV-2650 | Contrato privado de opción de compra unilateral a favor de una de las partes | `contrato-privado-opcion-compra-unilateral-favor-partes-civ-2650` |
| CIV-2652 | Contrato privado por el que el dueño de una finca concede una opción de compra | `contrato-privado-dueno-finca-concede-opcion-compra-civ-2652` |
| CIV-2654 | Contrato privado de compraventa de una finca rústica | `contrato-privado-compraventa-finca-rustica-civ-2654` |
| CIV-2655 | Contrato privado por el que el titular cede todos sus derechos sobre un bien | `contrato-privado-titular-cede-todos-derechos-sobre-bien-civ-2655` |
| CIV-2656 | Contrato privado por el que un tercero asume la deuda de otro | `contrato-privado-tercero-asume-deuda-otro-civ-2656` |
| CIV-2666 | Contrato privado de cesión de un contrato entre empresas | `contrato-privado-cesion-contrato-entre-empresas-civ-2666` |
| CIV-2670 | Contrato de renta vitalicia a título gratuito | `contrato-renta-vitalicia-titulo-gratuito-civ-2670` |
| CIV-2675 | Contrato de venta de vivienda heredada con nuda propiedad y usufructo en distintos titulares | `contrato-venta-vivienda-heredada-nuda-propiedad-civ-2675` |
| CIV-2677 | Contrato privado de compraventa de vivienda arrendada con pago aplazado y condición resolutoria | `contrato-privado-compraventa-vivienda-arrendada-pago-civ-2677` |
