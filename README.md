# TraceFlow-Ledger
Herramienta de seguimiento y  gestión de inventarios completamente local.

Una solución de software industrial **100% de ejecución local (Client-Side)** diseñada para la gestión, auditoría y trazabilidad integral de lotes de producción a través de múltiples capas logísticas: Stock Crudo (*Crust*), Inventario en Proceso (*WIP*) y Producto Terminado Activo (*Acabado*).

Esta herramienta resuelve de forma ágil la pérdida de visibilidad histórica de los ERPs tradicionales al permitir calcular la antigüedad real de los lotes e indexar las cadenas de reasignaciones de demanda sin infraestructura de red ni configuraciones complejas.

---

## 🚀 Características Clave

*   **Operación Completamente Local (Offline First):** No requiere conexión a internet, servidores remotos, bases de datos ni instalaciones complejas de entornos de ejecución. Se despliega abriendo un único archivo en el navegador.
*   **Seguridad y Privacidad Absoluta:** Los datos estratégicos y financieros de la planta jamás abandonan la máquina local. Cero transferencia de datos a través de la red.
*   **Parser Nativo de Archivos .xlsx:** Cuenta con un motor de lectura de hojas de cálculo binarias utilizando las APIs web nativas `DecompressionStream` y `DOMParser`, abstrayendo la necesidad de librerías de terceros pesadas.
*   **Congelamiento de Antigüedad por Snapshot (.json):** Resuelve la rigidez de los reportes volátiles del ERP permitiendo exportar e importar archivos auxiliares de indexación para resguardar las fechas reales del ingreso de lotes.
*   **Rastreo Universal de Lote:** Un motor de búsqueda cruzada multicapa que reconstruye la genealogía de un identificador de lote (origen en Crust, transiciones en WIP, asignación final y eventos de reasignación).

---

## 🛠️ Fortalezas y Debilidades del Sistema

### Fortalezas
1.  **Cero Burocracia Corporativa (Bypass TI):** Al no requerir instalación ni privilegios de administrador, puede ser utilizado inmediatamente por gerentes y supervisores de planta.
2.  **Rendimiento Ligero:** Carga y parsea miles de registros en segundos aprovechando la potencia del procesamiento local del navegador.
3.  **Interfaz de Alto Contraste:** Estilo visual optimizado bajo los estándares de tableros de Inteligencia de Negocios (Estilo Dark Enterprise / Power BI) con alertas codificadas por colores para lotes con criticidad por antigüedad.
4.  **Diccionario Operacional Homologado:** Mapeo automático de códigos de producción rígidos del ERP a lenguaje natural de planta (ej. Mapeos para procesos como Raspado, Recurtido, Secado en maquilas específicas, Mossback, entre otros).

### Debilidades y Limitaciones de Diseño
1.  **Sin Sincronización Automática:** Al ser de uso estrictamente personal y local, los datos residen únicamente en la memoria y archivos del usuario operativo.
2.  **Concurrencia Manual:** No permite la edición colaborativa simultánea en tiempo real a través de distintas terminales. La consolidación se debe hacer mediante el archivo maestro `.xlsx`.
3.  **Persistencia Volátil:** Los ajustes manuales de fechas realizados en la interfaz requieren ser exportados explícitamente como `Snapshot (.json)` antes de cerrar la pestaña para evitar su pérdida.

---

## 🏗️ Detalles Técnicos de la Arquitectura

El sistema está construido en un único entorno desacoplado utilizando estándares web modernos:

*   **Motor de Descompresión:** El flujo procesa el binario del Excel (`.xlsx`), localiza el *End of Central Directory* (EOCD) del archivo ZIP, extrae los fragmentos XML correspondientes a los libros (`sharedStrings.xml`, `workbook.xml` y hojas de cálculo específicas) y los procesa de forma asíncrona mediante streams nativos del navegador.
*   **Trazabilidad de Reasignaciones:** Implementa algoritmos recursivos de árboles de decisión (estructuras de grafos dirigidos) para resolver cadenas complejas donde un lote original de Producto Terminado se fragmenta o cambia de ID debido a nuevas demandas del cliente.

### Mapeo Logístico de Procesos (WIP)
El sistema homologa automáticamente los códigos de operación internos del ERP. Algunos de los flujos rastreados nativamente incluyen:
*   `5A` ➔ RASPADO
*   `5B` ➔ RECURTIDO
*   `5C` ➔ SECADO
*   `M1` a `M8` ➔ Procesos en Maquilas Externas (DURLI, HQL, CURFIMEX, MAB, PANAMERICANA)
*   `5L` ➔ MOSSBACK
*   `5M` ➔ BASE / `PB` ➔ PRE-BASE
*   `5P` ➔ TOP



## 📋 Requisitos del Archivo Matriz (.xlsx)

Para el correcto funcionamiento del Dashboard, el archivo de Excel cargado debe contener al menos las siguientes hojas estructuradas (los nombres de las pestañas deben incluir las palabras clave en mayúsculas):

1.  **STOCK:** Debe incluir columnas mapeables para `PLANTA`, `PARTE`, `CANTIDAD`, `ESTATUS`, `UBICACION` y `LOTE`.
2.  **WIP:** Debe incluir columnas para `PARTE/NUMERO DE PARTE`, `LOTE`, `CANTIDAD` y `ESTATUS`.
3.  **ASIGNACIONES:** Requiere campos de `FECHA`, `ITEM`, `LOTE ACABADO`, `CANTIDAD`, `COMENTARIO` e `ID CRUST`.
4.  **REASIGNACIONES (Opcional):** Registra cambios de demanda con columnas para `LOTE ORIGINAL`, `NUEVO ID`, `PT`, `CANTIDAD`, `SOLICITA` y `ESTATUS`.

---

## 💻 Instrucciones de Uso

1.  Descarga o clona el archivo `.html` en tu computadora.
2.  Haz doble clic sobre el archivo para abrirlo en cualquier navegador web moderno (Chrome, Edge, Firefox, Safari).
3.  Haz clic en **📊 Cargar Excel Matriz** e integra tu reporte consolidado del ERP.
4.  *(Opcional)* Si cuentas con un historial guardado de días anteriores, haz clic en **📂 Cargar Historial Antigüedad (.json)** para actualizar los cálculos automáticos de días en andén.
5.  Utiliza las pestañas del Dashboard para navegar entre los módulos, aplicar filtros dinámicos por estatus o realizar auditorías en la pestaña de **Rastreo Universal de Lote**.
6.  Al finalizar cambios manuales de fechas, presiona **💾 Exportar Snapshot (.json)** para congelar los datos modificados.

---

## ⚖️ Licencia

Este proyecto es de código abierto y uso libre para optimización de operaciones logísticas personales e industriales.
