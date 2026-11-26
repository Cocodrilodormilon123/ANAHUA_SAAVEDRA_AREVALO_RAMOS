# Solución de Inteligencia de Negocios End-to-End — BEMBOS S.A.C.

Proyecto académico de **Inteligencia de Negocios** que implementa una solución analítica completa para **Bembos S.A.C.**, cadena peruana de comida rápida con 40 locales en Lima Metropolitana. La solución integra el sistema transaccional **Oracle 21c**, un pipeline **ETL en SSIS**, un **Data Mart dimensional en SQL Server 2022** y **cinco dashboards gerenciales en Power BI Desktop** validados y conciliados de extremo a extremo.

**Curso:** Inteligencia de Negocios  
**Docente:** Mg. Wilder Marlo Rimarachín  
**Institución:** Universidad Peruana Unión — Escuela Profesional de Ingeniería de Sistemas  
**Ciclo:** VIII — Semestre 2026-2  
**Integrantes:** Ramos Reategui, Emily · Arévalo Delgado, Leydi · Saavedra Reategui, Ricardo · Anahua Tuso, Giovanni

---

## 1. Descripción del proyecto

Bembos operaba sobre un sistema transaccional Oracle sin una plataforma analítica centralizada, lo que generaba dependencia de consultas SQL manuales y métricas inconsistentes entre áreas. Este proyecto diseña e implementa una arquitectura BI end-to-end que automatiza la extracción, transformación y carga de la información comercial hacia un Data Mart dimensional, y la expone mediante dashboards ejecutivos para la toma de decisiones.

### Arquitectura implementada

```text
Oracle 21c (esquema BEMBOS)
        │
        ▼
SSIS — ETL_BEMBOS_VENTAS.dtsx
(carga de 8 dimensiones + HECHO_PEDIDO)
        │
        ▼
SQL Server 2022 — BEMBOS_DMART
(Modelo estrella: 10 dimensiones / 3 hechos definidos)
        │
        ▼
Power BI Desktop — PB_BEMBOS.pbix
(5 dashboards gerenciales + catálogo DAX)
```

### Alcance del ETL

- **Dimensiones cargadas en SSIS:** DIM_TIEMPO, DIM_TURNO, DIM_LOCAL, DIM_PRODUCTO, DIM_CLIENTE, DIM_EMPLEADO, DIM_PROMOCION y DIM_TIPO_COMPROBANTE.
- **Hecho cargado en SSIS:** HECHO_PEDIDO (grano: una fila por línea de producto dentro de un pedido).
- **Tablas de hechos definidas en el modelo de referencia:** HECHO_PEDIDO, HECHO_PAGO y HECHO_COMPRA. HECHO_PAGO y HECHO_COMPRA quedan fuera de la ejecución del ETL de ventas.

---

## 2. Tecnologías utilizadas

| Capa | Tecnología |
|------|------------|
| Origen transaccional | Oracle Database 21c |
| Integración / ETL | SQL Server Integration Services (SSIS) |
| Data Mart | SQL Server 2022 — base de datos `BEMBOS_DMART` |
| Explotación analítica | Power BI Desktop (modo Importación) |
| Lenguaje analítico | DAX |
| Documentación | Microsoft Word / PDF / PowerPoint |

---

## 3. Estructura del repositorio

```text
ANAHUA_SAAVEDRA_AREVALO_RAMOS/
├── 01_DOCUMENTACION/
│   ├── INFORME_FINAL_BI_BEMBOS.docx
│   └── INFORME_FINAL_BI_BEMBOS.pdf
├── 02_PRESENTACION/
│   └── PRESENTACION_EJECUTIVA_BI_BEMBOS.pptx
├── 03_BASE_DATOS_Y_DATAMART/
│   ├── 01_ORACLE/
│   │   ├── 01_DDL_Y_CARGA_DIM_HECHOS_ORACLE.sql
│   │   └── 02_CONSULTAS_KPIS_ORACLE.sql
│   └── 02_SQL_SERVER_DATAMART/
│       ├── 01_CARGA_REFERENCIA_OPENQUERY_SQLSERVER.sql
│       ├── 02_CONSULTAS_KPIS_SQLSERVER.sql
│       ├── 03_CONSULTAS_VALIDACION_CONCILIACION.sql
│       └── BEMBOS_DMART.bak
├── 04_ETL_SSIS/
│   └── BEMBOS_BI/
│       ├── BEMBOS_BI.slnx
│       └── BEMBOS_ETL_SSIS/
│           ├── BEMBOS_ETL_SSIS.dtproj
│           ├── ETL_BEMBOS_VENTAS.dtsx
│           ├── ETL_BEMBOS_PRUEBA.dtsx
│           ├── Project.params
│           └── bin/Development/BEMBOS_ETL_SSIS.ispac
├── 05_POWER_BI/
│   ├── PB_BEMBOS.pbix
│   ├── PB_BEMBOS.Report/
│   ├── PB_BEMBOS.SemanticModel/
│   ├── ProyectoBembos.Report/
│   ├── ProyectoBembos.SemanticModel/
│   └── DAX_Y_RECURSOS/
│       ├── MEDIDAS_DAX_COMPLETAS.txt
│       ├── TEMA_CORPORATIVO_BEMBOS.json
│       └── LOGO_BEMBOS.png
├── .gitignore
└── README.md
```

### Contenido de cada carpeta

- **01_DOCUMENTACION:** informe técnico final en Word y PDF.
- **02_PRESENTACION:** presentación ejecutiva del proyecto.
- **03_BASE_DATOS_Y_DATAMART:** scripts DDL, cargas, consultas KPI de Oracle y SQL Server, consultas de validación/conciliación y respaldo `BEMBOS_DMART.bak`.
- **04_ETL_SSIS:** solución SSIS (`BEMBOS_BI.slnx`), proyectos, paquetes `.dtsx` y paquete de despliegue `.ispac`.
- **05_POWER_BI:** modelo analítico, reporte, dashboard `.pbix`, catálogo de medidas DAX y recursos visuales.

---

## 4. Modelo dimensional

El Data Mart `BEMBOS_DMART` implementa un esquema estrella para el proceso de ventas:

- **HECHO_PEDIDO:** 35,105 líneas de detalle y 10,000 pedidos únicos (periodo histórico 2021–2025).
- **Dimensiones del modelo:** DIM_TIEMPO, DIM_TURNO, DIM_LOCAL, DIM_PRODUCTO, DIM_CLIENTE, DIM_EMPLEADO, DIM_PROMOCION, DIM_MEDIO_PAGO, DIM_PROVEEDOR y DIM_TIPO_COMPROBANTE.
- **Dimensiones conectadas a HECHO_PEDIDO en Power BI:** 8 dimensiones, con relaciones 1:* de dirección única y claves `*_PK` ocultas.

---

## 5. Indicadores y resultados conciliados

Resultados del periodo histórico 2021–2025, con conciliación SQL Server vs. Power BI:

| KPI | Valor conciliado |
|-----|------------------|
| Ventas Netas | S/ 1,558,696 |
| Utilidad Total | S/ 870,747 |
| Margen bruto | 55.9% |
| Total Pedidos | 10,000 |
| Ticket Promedio | S/ 155.87 |
| Unidades vendidas | 105,862 |
| Unidades por pedido | 10.59 |
| Penetración promocional | 25.3% (2,530 pedidos) |

Los cinco KPIs priorizados del proyecto son:

1. Top 10 productos más vendidos.
2. Ticket promedio por turno.
3. Top 5 locales con más ventas.
4. Porcentaje de pedidos con promoción.
5. Top 5 empleados por ventas.

---

## 6. Dashboards gerenciales

El archivo `05_POWER_BI/PB_BEMBOS.pbix` contiene cinco vistas orientadas a distintos roles de la organización:

1. **Resumen Ejecutivo** — Gerencia General.
2. **Comercial y Ventas** — Gerencia Comercial y Jefes de Sucursal.
3. **Clientes y Marketing** — Gerencia de Marketing.
4. **Operaciones y Personal** — Gerencia de Operaciones.
5. **Finanzas y Rentabilidad** — Gerencia de Finanzas.

El catálogo completo de medidas DAX se encuentra en `05_POWER_BI/DAX_Y_RECURSOS/MEDIDAS_DAX_COMPLETAS.txt`.

---

## 7. Cómo reproducir la solución

### Requisitos

- Oracle Database 21c con el esquema `BEMBOS`.
- SQL Server 2022 con SSMS.
- Visual Studio con la extensión SQL Server Integration Services Projects.
- Power BI Desktop.

### Pasos generales

1. **Restaurar el Data Mart:** restaurar `03_BASE_DATOS_Y_DATAMART/02_SQL_SERVER_DATAMART/BEMBOS_DMART.bak` como base de datos `BEMBOS_DMART` en SQL Server.
2. **Preparar el origen Oracle:** ejecutar los scripts de `03_BASE_DATOS_Y_DATAMART/01_ORACLE/` según corresponda (DDL, carga y consultas KPI).
3. **Configurar la conectividad:** crear/ajustar el servidor vinculado `ORACLE_BEMBOS` para las consultas `OPENQUERY` y actualizar los connection managers del proyecto SSIS:
   - `CM_ORACLE_BEMBOS`
   - `CM_SQLSERVER_BEMBOS_DMART`
4. **Abrir la solución SSIS:** `04_ETL_SSIS/BEMBOS_BI/BEMBOS_BI.slnx` y revisar los paquetes `ETL_BEMBOS_VENTAS.dtsx` y `ETL_BEMBOS_PRUEBA.dtsx`.
5. **Ejecutar el ETL:** correr `ETL_BEMBOS_VENTAS.dtsx` para cargar dimensiones y `HECHO_PEDIDO`.
6. **Validar y conciliar:** ejecutar `03_CONSULTAS_VALIDACION_CONCILIACION.sql` en SQL Server y contrastar los resultados con los KPIs de Power BI.
7. **Abrir el dashboard:** abrir `05_POWER_BI/PB_BEMBOS.pbix`, actualizar la conexión al Data Mart y refrescar el modelo.

> Las cadenas de conexión incluidas en los archivos del proyecto apuntan a instancias locales de ejemplo. Deben adaptarse al entorno de cada equipo antes de ejecutar el ETL.

---

## 8. Validación y conciliación

La validación se realizó ejecutando el script de auditoría sobre `BEMBOS_DMART` y contrastando los resultados contra las tarjetas, tablas y gráficos de Power BI sin filtros activos. Se aplicaron las siguientes tolerancias:

- Diferencia igual a **0** en conteos de registros y pedidos.
- Diferencia menor o igual a **S/ 1.00** por redondeo decimal en importes monetarios.
- Diferencia menor o igual a **0.05 puntos porcentuales** en ratios.

El resultado documentado es **0% de desviación** entre SQL Server y Power BI para los indicadores consolidados.

---

## 9. Seguridad y datos

- No se incluyen contraseñas en texto plano.
- Los connection managers de SSIS conservan credenciales cifradas por el entorno de origen; deben reconfigurarse localmente para ejecutar los paquetes.
- El archivo `.gitignore` excluye configuraciones locales de Visual Studio/SSIS, cachés de Power BI, temporales de Office y archivos de secretos.
- Los datos utilizados corresponden al caso de estudio académico del proyecto.

---

## 10. Entregables

- Informe técnico final (DOCX/PDF).
- Presentación ejecutiva (PPTX).
- Scripts Oracle y SQL Server.
- Respaldo del Data Mart (`BEMBOS_DMART.bak`).
- Solución SSIS y paquetes ETL.
- Dashboard Power BI (`.pbix`), modelo semántico y catálogo DAX.

---

## 11. Repositorio

<https://github.com/Cocodrilodormilon123/ANAHUA_SAAVEDRA_AREVALO_RAMOS.git>

**Proyecto académico — Universidad Peruana Unión · Inteligencia de Negocios · 2026**
