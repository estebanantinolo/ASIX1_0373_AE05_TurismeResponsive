# Investigación de elementos gráficos en CRM

**Revisión:** 14 de diciembre de 2026  
**Alcance:** comparación de paneles públicos de CRM y análisis del panel de negocio de Forelane.

## 1. Estado actual de Forelane

La página de inicio de la aplicación es el **Panel de negocio**. Actualmente reúne:

- Un aviso de recordatorios de oportunidades.
- Filtros de período, comercial (para responsables), geografía, país y moneda.
- Previsión de ventas y previsión de cobros.
- Un objetivo de ventas con barra de progreso.
- Cuatro bloques seleccionables: oportunidades en curso, en cierre, vendidas y perdidas.
- Desglose de cada bloque con importe, número de oportunidades y enlaces a listados filtrados; ciertos estados separan elementos en plazo y vencidos.

La lectura es principalmente numérica y de detalle. La barra del objetivo ya representa progreso, pero no hay una serie temporal ni otros gráficos registrados en el panel. Las categorías y sus desgloses sí sirven como base para gráficos interactivos sin abandonar los filtros actuales.

## 2. Referencias de otros CRM

### HubSpot Sales

La página de informes de ventas de HubSpot presenta informes predefinidos y personalizables para previsiones, embudo, actividad y rendimiento del equipo. Las capturas siguientes son imágenes publicadas por HubSpot en esa misma página:

![Analítica del pipeline de oportunidades en HubSpot](https://www.hubspot.com/hs-fs/hubfs/Insights_Campaign_Sales_Reports+Performance_Page/Deal_Pipeline_Analytics_en.png?width=600&name=Deal_Pipeline_Analytics_en.png)

![Previsión ponderada del pipeline en HubSpot](https://www.hubspot.com/hs-fs/hubfs/Insights_Campaign_Sales_Reports+Performance_Page/Weighted_Pipeline_Forecast_en.png?width=600&name=Weighted_Pipeline_Forecast_en.png)

**Aplicación a Forelane:** son referencias útiles para separar el resumen ejecutivo de la tendencia de ventas y para dar visibilidad a la previsión ponderada. La página menciona también seguimiento de objetivos y actividad comercial.

Fuente: [Sales Reporting & Performance Management Software, HubSpot](https://www.hubspot.com/products/sales/sales-analytics)

### Salesforce Sales Cloud

Salesforce describe el panel como una vista visual de tendencias y métricas clave. Cada componente del panel se basa en un informe, y varios componentes pueden combinarse en una página para explicar un tema común, por ejemplo, rendimiento de ventas. También destaca que el acceso a los paneles y a sus informes fuente debe controlarse.

**Aplicación a Forelane:** agrupar pocos gráficos bajo una pregunta de negocio concreta (previsión, cobros o rendimiento del equipo) y conservar los permisos/ámbitos de datos de cada usuario. Evitar un mosaico de gráficos sin relación.

Fuente: [Conozca los informes y paneles de Lightning, Salesforce Trailhead](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_reports_dashboards/lex_implementation_reports_dashboards_overview)

### Bigin by Zoho

La documentación de Bigin describe componentes de panel de tipo gráfico, KPI y medidor de objetivo. Entre los gráficos disponibles enumera columnas, barras, líneas, áreas, embudo, circular, anillo, tabla y mapa de calor. También documenta el acceso al detalle al seleccionar datos de un componente.

**Aplicación a Forelane:** escoger el tipo de gráfico según la pregunta (línea para evolución, barras para comparar categorías) y permitir pasar desde un valor agregado al listado de registros correspondiente. La documentación muestra capturas de su constructor y componentes.

Fuente: [Working with Dashboards, Bigin by Zoho](https://help.zoho.com/portal/en/kb/bigin/modules/dashboards/articles/dashboards)

## 3. Qué añadiría en Forelane

### Prioridad 1: evolución mensual de previsión y cobros

**Zona:** en el Panel de negocio, inmediatamente debajo de las cifras de previsión/objetivo y antes de los bloques de categorías. Así el usuario ve primero la situación actual y después su distribución temporal.

**Representación:** gráfico combinado o dos series claramente diferenciadas: línea para el importe ponderado previsto por mes y barras para el importe efectivamente cobrado por mes. Debe mostrar una nota breve que defina cada serie, ya que la previsión usa la fecha esperada de cierre y el cobro la fecha real de pago.

**Datos disponibles:** oportunidades, probabilidad e importe; fechas esperadas y reales de cierre, factura y pago. El widget ya calcula importes ponderados, aplica rangos de fecha y convierte monedas para mostrar totales.

**Interacción:** reutilizar filtros existentes de período, comercial, geografía, país y moneda. Al seleccionar un mes/serie, enlazar al listado de oportunidades filtrado, igual que los bloques actuales. En móvil, mantener leyenda y etiquetas legibles y permitir desplazamiento horizontal solo si no cabe una escala mensual compacta.

### Prioridad 2: comparación del equipo frente al objetivo

**Zona:** debajo de la tendencia, visible solo para responsables que ya pueden filtrar por comercial.

**Representación:** barras horizontales por comercial comparando previsión ponderada y objetivo del período. Ordenar por porcentaje de cumplimiento y mostrar el valor/porcentaje además del color. Permitir abrir el listado de cada comercial.

**Motivo:** Forelane ya tiene objetivos anuales por usuario y filtro de comercial. Esta comparación ayudaría a detectar quién necesita apoyo sin añadir otra tarjeta KPI global.

### Prioridad 3: reparto por etapa o categoría

**Zona:** junto al detalle de categorías existente, o como alternativa visual compacta a los bloques de resumen si se comprueba que mejora la lectura.

**Representación:** barras horizontales de importe y cantidad por etapa/categoría; mantener el clic para abrir los registros filtrados. Las barras son más comparables que un gráfico circular cuando hay varias etapas y valores cercanos.

**Límite importante:** con los datos actuales se puede mostrar la distribución de oportunidades según su etapa actual, pero no una conversión histórica real entre etapas. Para medir conversiones, duración entre etapas o fugas del embudo hace falta guardar un historial de cambios de etapa.

### Geografía: solo si responde una pregunta concreta

Los filtros de geografía y país ya permiten acotar el panel. Si se necesita comparar territorios, añadiría más adelante una clasificación en barras por geografía o país, basada en importe ponderado o cobrado. No priorizaría un mapa: las barras permiten leer y comparar importes con mayor precisión y no dependen de que exista una cobertura geográfica uniforme.

## 4. Propuesta de orden visual

1. Aviso de recordatorios.
2. Filtros del período y del ámbito de datos.
3. Previsión, objetivo y progreso actual.
4. Evolución mensual de previsión y cobros.
5. Comparación de comerciales (solo responsables).
6. Categorías/etapas con acceso al detalle.

Mantendría los gráficos en el panel de negocio y no los repetiría en cada ficha de cliente o contacto. En listas de oportunidades bastan indicadores breves y filtros; el análisis gráfico debe permanecer en un lugar único y fácil de encontrar.

## 5. Criterios de diseño y cautelas

- Mostrar moneda y período en títulos/ejes; dejar claro si el importe es bruto, ponderado, facturado o cobrado.
- No comunicar información solo mediante color; incluir etiquetas, leyenda y valores accesibles.
- Mantener los filtros actuales y el acceso al detalle, respetando los permisos y el alcance por equipo.
- Mostrar un estado vacío útil cuando no haya datos y evitar gráficas con escalas que exageren diferencias.
- Empezar por la evolución mensual. Es la pieza que más añade frente a los KPI y desgloses existentes; las comparativas por equipo o etapa pueden incorporarse después según uso.

## Fuentes

- [HubSpot Sales Reporting](https://www.hubspot.com/products/sales/sales-analytics)
- [Salesforce Trailhead: informes y paneles de Lightning](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_reports_dashboards/lex_implementation_reports_dashboards_overview)
- [Bigin by Zoho: Working with Dashboards](https://help.zoho.com/portal/en/kb/bigin/modules/dashboards/articles/dashboards)