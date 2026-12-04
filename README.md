# RAW Training · CRM para una entrenadora personal autónoma

CRM *end to end* para **Marta Gil**, entrenadora personal autónoma (negocio ficticio) que vende bonos de 4, 8 y 12 sesiones.
Pensado para **un solo autónomo**: desde que alguien pregunta por Instagram hasta que presenta el IVA del trimestre y la renta del año.
Práctica de *Enterprise Resource Planning* (ESIC): diseñado, construido y publicado con ayuda de IA.

## El recorrido completo

**Interesado → clase de prueba → alta → venta del bono → factura → clases planificadas → check-in → progreso → aviso de renovación → renovación → cuentas del trimestre → resumen del año y renta**

## Qué hace

- **Hoy**: agenda del día (se pasa a Google Calendar) con *check-in*, cancelación con o sin aviso, "no vino", reprogramar y deshacer. Aviso de bonos a punto de acabarse con **Renovar ahora**. Clases de prueba de los interesados.
- **Clases automáticas**: cada cliente sigue un ciclo de 12 sesiones (acumulación, fuerza, intensificación, descarga). La carga sale de su marca y sube si completó la clase anterior. Adapta ejercicios según las lesiones anotadas en su ficha y actualiza sus marcas solo.
- **Clientes**: 24 fichas con buscador, bono como tarjeta de sellos, progreso con mini gráficas, facturas e historial.
- **Salud y RGPD**: al dar de alta a un cliente se rellena un cuestionario de aptitud física (PAR-Q, siete preguntas de sí o no) y se firma el consentimiento de protección de datos, con permiso aparte para fotos en redes. Si hay algún "sí", el CRM crea la tarea de pedir informe médico y lo avisa en cada clase hasta que se marca como recibido.
- **Embudo**: interesados y clases de prueba como protagonistas; clientes y perdidos en una franja compacta. Conversión por canal.
- **Tareas**: renovar, recuperar, seguimiento y cobrar, generadas automáticamente, con **mensajes de WhatsApp** ya redactados.
- **Cuentas**:
  - Facturas automáticas con IVA desglosado (simplificadas si el cliente no tiene NIF), cobros y PDF.
  - **Facturas rectificativas** para devoluciones y correcciones (serie R), que restan en el IVA y en los ingresos.
  - Gastos del negocio.
  - **Modelo 303** (IVA) y **modelo 130** (IRPF) de cada trimestre, beneficio "limpio" y exportación a Excel (CSV) para la gestoría.
  - **Resumen anual**: modelo 390 y estimación de la renta (modelo 100) de la actividad.
  - **Previsión de tesorería** a 3 meses: cobros pendientes, renovaciones esperadas, gastos fijos e impuestos.
- **Google Calendar y Gmail**: cada cita se añade a Google Calendar con un clic (o toda la agenda en un archivo .ics), y las facturas, recordatorios de pago y el cierre del trimestre para la gestoría se envían por Gmail ya redactados. Sin instalar nada ni dar permisos.
- **Ajustes**: datos fiscales, email de la gestoría, tarifas, regla de cancelación, avisos, IVA, IRPF y cuota de autónomos. **Copia de seguridad**: descarga todos los datos en un archivo `.json` y lo restaura en cualquier navegador; avisa si hace más de un mes de la última.

## Cómo está hecho

- Un único `index.html` (HTML + CSS + JavaScript, sin dependencias ni instalación).
- Los datos de ejemplo están en el propio código, con fechas relativas al día en que se abre, para que el CRM siempre parezca "vivo".
- Lo que se cambia se guarda en el navegador (`localStorage`). El botón *Restaurar datos de ejemplo* lo deja como al principio.
- Publicado en Vercel desde este repositorio: cada cambio que se sube a GitHub se publica solo.

> Todos los datos (clientes, NIF, facturas, gastos) son ficticios. Los cálculos fiscales son orientativos y no sustituyen a una gestoría. Para uso real, la facturación debería cumplir VeriFactu y los datos guardarse en una base de datos en la nube.
