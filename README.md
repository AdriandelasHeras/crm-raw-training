# RAW Training · CRM de entrenamiento personal

CRM sencillo para **Marta Gil**, entrenadora personal (negocio ficticio) que vende bonos de 4, 8 y 12 sesiones.
Práctica de *Enterprise Resource Planning* (ESIC): diseñado, construido y publicado con ayuda de IA.

## Qué hace

- **Hoy**: agenda del día con *check-in* (descuenta la sesión del bono) e indicadores: clientes activos, ingresos del mes, clientes que no vuelven y bonos por renovar.
- **Clientes**: 24 fichas ficticias con buscador, bono como tarjeta de sellos, historial, contactos y **progreso** (marcas con mini gráfica).
- **Embudo**: interesados → clase de prueba → cliente / perdido, con tasa de conversión y conversión por canal.
- **Tareas**: renovaciones, recuperaciones y seguimientos generados automáticamente, con **mensajes de WhatsApp** ya redactados.

## Cómo está hecho

- Un único `index.html` (HTML + CSS + JavaScript, sin dependencias ni instalación).
- Los datos de ejemplo están en el propio código. Sus fechas son relativas al día en que se abre, para que el CRM siempre parezca "vivo".
- Lo que se cambia desde el navegador se guarda en ese navegador (`localStorage`). El botón *Restaurar datos de ejemplo* lo deja como al principio.
- Publicado en Vercel desde este repositorio: cada cambio que se sube a GitHub se publica solo.

> Todos los datos son ficticios.
