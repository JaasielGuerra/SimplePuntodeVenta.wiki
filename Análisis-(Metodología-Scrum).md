# Indice
* [Descripción de la metodología de trabajo](#DESCRIPCION)
    - [Introduccion](#INTRODUCCION)
    - [Proposito del proyecto](#PROPO)
    - [Alcance](#alcance)
* [Metodologia seleccionada](#METODOLOGIAESCO)
    - [Metodología Scrum](#SCRUM)
    - [Por que se selecciono la metodología Scrum](#PORQ)
* [Pla de trabajo](#Generalproyec)
    - [Descripcion](#DESCRIP)
    - [Funcionalidades](#Funcionalidades) 
    - [Valor de trabajo](#VALORES)
* [Calendario de revisiones](#Calendario)
* [Cronograma de actividades](#Cronograma )
* [Personal y roles del proyecto](#Personal)
* [Análisis](#ANALISIS)
#

<a name="DESCRIPCION"/>

## Descripción de la metodología de trabajo
#
<a name="Introduccion"/>

**Introducción**
#
Este documentos presenta el análisis que se a desarrollado para la aplicación de control de inventario donde se puede llevar el control del producto ingresado, poder llevar una bitácora del inventario, control de los usuarios, reportes de ventas de los empleados para un mejor manejo de los procesos.

#
<a name="PROPO"/>

**Propósito del proyecto**
#
Tener un control del inventario, ingresos y egresos de artículos al inventario, ventas de servicios y generar reportes de todas estas transacciones, así tener un mejor control en el ambiente laboral de la Empresa.
#
<a name="Alcance"/>

**Alcance**
#
1. Desarrollar una aplicación para el control de inventario y venta de servicios de un car audio.
1. Bitácora de movimientos del inventario.
1. Generación de reportes.
1. Crear una interfaz amigable para el usuario.
#
<a name="METODOLOGIAESCO"/>

## Metodología escogida
#
La metodología que se adecua a nuestro tiempo estipulado y por su facilidad de trabajo es la metodología Scrum la cual se explicara a continuación del documento presentado.
#
<a name="SCRUM"/>

**Metodología Scrum**
#
Es un marco que nos permite el trabajo entre equipo donde se trabaja por medio de cronograma de actividades del proyecto seleccionado dividido en actividades o Sprints con el objetivo de ir revisando y poder mejorar la fase del anterior el cual se va revisando el trabajo validado de la anterior semana, por lo cual la metodología scrum se centra en ajustar los resultados y responder a las exigencias reales.
#
<a name="PORQ"/>

**Por que se selecciono la metodología Scrum**
#
Se selecciono la metodología Scrum por la rapidez de desarrollo ya que las actividades se desarrollan mas rápido por que se tiene un limite de tiempos para el manejo de actividades y se deben cumplir además que la metodología se adecua a la forma de trabajar en el ambiente de desarrollo.
#
<a name="Generalproyec"/>

## Plan de trabajo
#
<a name="DESCRIP"/>

**Descripción**
#
Se presenta la descripcion de las funcionalidades a desarrollar en el proyecto.
#
<a name="Funcionalidades"/>

**Funcionalidades**
#

|**Funcionalidad**|**Descripción**|
| :- | :- |
|Control del inventario|<p>Gestionar inventario de artículos, cantidad en existencia, ajustar existencia, control de movimientos,</p><p>entradas, salidas, devoluciones al inventario entre otras transacciones</p>|
|Realización de ventas|<p>Realización de ventas al contado o crédito, generación de ticket de cobro, venta de servicios y/o</p><p>artículos</p>|
|Realización de compras|<p>Ingreso de facturas de compras al inventario de artículos, realizar compras tanto al contado como al</p><p>crédito</p>|

|Administración de clientes|<p>Control de los clientes que se les vende al crédito, realizar abonos a créditos, impresión de comprobante</p><p>de abono, registro de clientes</p>|
| :- | - |
|Catálogo de artículos|Administración	de	catálogo	de artículos para la venta|
|Administración de proveedores|<p>Control de los proveedores que se les compra al crédito, control de abonos a facturas al crédito, registro</p><p>de nuevos proveedores</p>|
|Servicios|Registro y administración de servicios para   la   venta   con   los   diferentes precios para el público|
|Generación de reportes|<p>Salida de reportes de inventario, estados de cuenta de clientes, reportes de ventas o compras,</p><p>catálogo de artículos, entre otros</p>|
|Configuración de Empresa|<p>Registro	de	datos	empresariales</p><p>para la personalización de reportes, ticket o comprobantes</p>|
|Control de usuarios|Gestionar usuarios y permisos de acceso a los módulos.|

![](Aspose.Words.150121b2-3c49-411f-87e7-580cc4fbed5e.002.png) ![](Aspose.Words.150121b2-3c49-411f-87e7-580cc4fbed5e.003.png)




1. **MÓDULOS FUNCIONALES**

Se detallen los módulos y las funcionalidades contenidas dentro de cada uno:


|**Módulo**|**Funciones**|
| :- | :- |
|Ventas|<p>a. Realizar ventas al contado, descontar inventario y registrar movimiento.</p><p>b. Realizar ventas al crédito a un cliente en específico, cargarlo a su cuenta y demás procesos.</p><p>c. Buscar un producto ya sea por código o descripción e ingresarlo al detalle de venta.</p><p>d. Ver el reporte de ventas por tipo, rango de fecha o estado.</p><p>e. Impresión de ticket de cobro, o reimpresión desde el reporte de ventas realizadas.</p><p>f. Poder cancelar ventas y hacer</p><p>una devolución al inventario.</p>|

![](Aspose.Words.150121b2-3c49-411f-87e7-580cc4fbed5e.002.png)

||<p>**g.** Guardar ventas que no se han realizado	como	pendientes,</p><p>para su posterior realización</p>|
| :- | :- |
|Artículos|<p>a. Creación de nuevos artículos incluyendo su marca y poder asignarlos a una categoría, seleccionar en donde va estar ubicado</p><p>b. Consultar el catálogo de artículos registrados y poder filtrarlo por código, marca, categoría, ubicación</p><p>c. Administración de marcas, categorías y ubicaciones</p><p>d. Dar de baja a un artículo</p>|
|Inventario|<p>a. Consulta      de      inventario      y</p><p>búsqueda    de    inventario    de algún artículo.</p><p>b. Ver total de inventario, costo y ganancia de todo el inventario.</p><p>c. Poder realizar el ajuste de</p><p>inventario  de  algún  artículo  en específico,  este  debe  poder  ser buscado       por       código       o descripción.</p><p>d. Reporte de los movimientos realizados en el inventario, entradas, salidas, devoluciones, ajustes, poder filtrar por rango de</p><p>fecha o buscar el movimiento de un artículo en específico.</p>|
|Compras|<p>a. Realizar ingreso de factura de</p><p>compra al contado, dar ingreso al inventario y registrar movimientos.</p><p>b. Realizar ingreso de factura al contado, demás procesos involucrados en el inventario.</p><p>c. Consulta de facturas de</p><p>compras      y      búsqueda      por número de factura.</p><p>d. Cancelar una compra realizada</p><p>y dar salida de cada detalle en el inventario.</p>|
|Clientes|<p>a. Creación de nuevos clientes.</p><p>b. Consulta de clientes y búsqueda</p><p>por nombre.</p>|

![](Aspose.Words.150121b2-3c49-411f-87e7-580cc4fbed5e.002.png)

||<p>c. Administrar créditos que se le han dado al cliente</p><p>d. Abono	e	impresión	de comprobante</p><p>e. Dar de baja a un cliente</p>|
| :- | :- |
|Proveedores|<p>a. Registrar proveedores.</p><p>b. Consultar a los proveedores registrados y buscarlos por nombre.</p><p>c. Control de abonos a facturas al</p><p>crédito de un proveedor.</p><p>d. Impresión de comprobante de</p><p>abono.</p>|
|Servicios|<p>a. Registro de nuevos servicios con tres diferentes precios para la venta.</p><p>b. Consulta de servicios y búsqueda por descripción</p><p>c. Dar de baja a un servicio.</p>|
|Usuarios|<p>a. Registrar usuarios y asignación de privilegio.</p><p>b. Registro de privilegios y asignación de permiso de acceso a los módulos.</p><p>c. Dar de baja a un usuario o un</p><p>permiso.</p>|
|Empresa|<p>**a.** Registro	de	los	datos	de	la</p><p>Empresa	para	personalizar reportes, comprobantes o ticket.</p>|


1. **REPORTES**

Los reportes que el software generará se detallan a continuación:


|**Reporte**|**Descripción**|
| :- | :- |
|Inventario|<p>Reporte de inventario de todos los artículos activos, pueden ser filtrados</p><p>por marca o categoría.</p>|
|Estado de cuenta|Reporte de estado de cuenta de un cliente en específico.|
|Ventas|Reporte de ventas realizadas en un rango de fecha especificado.|
|Compras|Reporte de compras realizadas en un rango de fecha especificado.|
|Créditos pendientes|Reporte de clientes que tiene créditos pendientes y su respectivo saldo.|

![](Aspose.Words.150121b2-3c49-411f-87e7-580cc4fbed5e.002.png)

|Inventario bajo|Reporte de los artículos que están bajos en inventario.|
| :- | :- |
|Catálogo de artículos|<p>Reporte	de	catálogo	de	artículos</p><p>registrados en el sistema, puede ser filtrado por marca, categoría y estado.</p>|
|Ganancias|Reporte de las ganancias obtenidas de las ventas realizadas.|
|Movimientos|<p>Reporte	de	movimientos	del inventario,		puede	ser	filtrado	por</p><p>rango de fecha y/o por artículo.</p>|

1. **CONCEPTOS UI**

Los siguientes bocetos son solo un concepto, estas vistas pueden cambiar cuando el software se desarrolle.

Menú principal

![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/Aspose.Words.150121b2-3c49-411f-87e7-580cc4fbed5e.004.png)

Menú módulo artículo

![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/Aspose.Words.150121b2-3c49-411f-87e7-580cc4fbed5e.005.png)

Menú módulo compras

![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/Aspose.Words.150121b2-3c49-411f-87e7-580cc4fbed5e.006.png)

Configuración Empresa

![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/Aspose.Words.150121b2-3c49-411f-87e7-580cc4fbed5e.007.png)

Menú reportes del sistema

![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/Aspose.Words.150121b2-3c49-411f-87e7-580cc4fbed5e.008.png)

Módulo de ventas


![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/Aspose.Words.150121b2-3c49-411f-87e7-580cc4fbed5e.009.png)

1. **ENTREGABLES**

![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/entregables.png)


1. **RESPONSABLES**

**Jaasiel Ebiezer Guerra González**

Responsable de la ejecución del proyecto


**Estuardo Alberto Villatoro Gómez**

Validación y calificación del proyecto

![](Aspose.Words.150121b2-3c49-411f-87e7-580cc4fbed5e.010.png)

1. **PRECIO**



**El precio de este proyecto es 40.**
#
<a name="VALORES"/>

**Valores de trabajo**
#
Los valores que se practican son los que se desarrollan en el proyecto.
#
1. Responsabilidad 
2. Diciplina
4. Conocimiento 
6. visibilidad
#
<a name="Calendario"/>

# ******Calendario de revisiones****** 
#
|  Fecha 	| Version  	| Descripcion  	|
|---	|---	|---	|
|  11/05/2021 	| 0.0  	| Presentacion de propuesta de proyecto  	|
|  15/05/2021 	| 0.1  	| Primera presentacion de avances   	|
|  22/05/2021 	| 0.5  	| Segunda presentacion de avances   	|
|  29/05/2021 	| 1.0  	| Presentacion del proyecto final 	|
#
<a name="Cronograma"/>

## Cronograma de actividades



|  Fechas	    | Actividad  | Ilustración 	| Commit|
|---	        |---	     |---	            |---| 
|  Sprint#1 17/05/2021	| [CRUD Articulos](https://github.com/JaasielGuerra/SimplePuntodeVenta/issues/7)	|![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/sprint1/sprint1.png)	| [Issue#7](https://github.com/JaasielGuerra/SimplePuntodeVenta/commit/4d772977436da6fd5d0cafd02d33ecdaea04123e) |
|  Sprint#1 17/05/2021	| [CRUD ubicaciones](https://github.com/JaasielGuerra/SimplePuntodeVenta/issues/6)	|![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/sprint1/sprint2.png)	| [Issue#6](https://github.com/JaasielGuerra/SimplePuntodeVenta/commit/297b2a9343e55f508493e06c89f7ce9f448f8150) |
|  Sprint#1 17/05/2021	| [CRUD categorias](https://github.com/JaasielGuerra/SimplePuntodeVenta/issues/5)	|![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/sprint1/sprint3.png)	|[Issue#5](https://github.com/JaasielGuerra/SimplePuntodeVenta/commit/6e9793411f475cccb55e5d344ef459e9eba06cdf) |
|  Sprint#1 17/05/2021	| [CRUD marcas](https://github.com/JaasielGuerra/SimplePuntodeVenta/issues/4)	|![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/sprint1/sprint4.png)	|[Issue#4](https://github.com/JaasielGuerra/SimplePuntodeVenta/commit/1f84f2cdd529628eb06c47eed101c6e3fd0297fc) |
|  Sprint#1 17/05/2021	| [Hacer Interfaces de usuario](https://github.com/JaasielGuerra/SimplePuntodeVenta/issues/3)	|![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/sprint1/sprint5.png)	|[Issue#3](https://github.com/JaasielGuerra/SimplePuntodeVenta/commit/57278743889add2a0be499cb864efb0932434729) |
|  Sprint#1 17/05/2021	| [Realización ER](https://github.com/JaasielGuerra/SimplePuntodeVenta/issues/2)	|![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/sprint1/sprint6.png)	|[Issue#2](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/ER/ER.png)|
|  Sprint#1 17/05/2021	| [Documento de anteproyecto](https://github.com/JaasielGuerra/SimplePuntodeVenta/issues/1)	|![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/sprint1/sprint7.png)	|[Issue#1](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/Documentos/Propuesta%20Proyecto.pdf) |
|  Sprint#2 22/05/2021	| [Módulo de compras ](https://github.com/JaasielGuerra/SimplePuntodeVenta/issues/15)	|![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/sprint2/sprint2.1.png)	| [Issue#15 ](https://github.com/JaasielGuerra/SimplePuntodeVenta/commit/0d9f0dda525a253861ebed3f9cd9727eea2058ac)|
|  Sprint#2 22/05/2021	| [CRUD proveedores ](https://github.com/JaasielGuerra/SimplePuntodeVenta/issues/14)	|![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/sprint2/sprint2.2.png)	|[Issue#14 ](https://github.com/JaasielGuerra/SimplePuntodeVenta/commit/4fcc494b102046f9123b935f62784f6486e8e37c) |
|  Sprint#2 22/05/2021	| [Manejo Créditos clientes](https://github.com/JaasielGuerra/SimplePuntodeVenta/issues/13)	|![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/sprint2/sprint2.3.png)	|[Issue#13](https://github.com/JaasielGuerra/SimplePuntodeVenta/commit/022072947e431ab81e025bf806640bf7562a918f) |
|  Sprint#2 22/05/2021	| [Consultar venta y cancelacion](https://github.com/JaasielGuerra/SimplePuntodeVenta/issues/12)	|![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/sprint2/sprint2.4.png)	| [Issue#12](https://github.com/JaasielGuerra/SimplePuntodeVenta/commit/03b75427b82f4a5f5d6e69cc8d7c10a5069af609)|
|  Sprint#2 22/05/2021	| [Venta al credito](https://github.com/JaasielGuerra/SimplePuntodeVenta/issues/11)	|![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/sprint2/sprint2.5.png)	|[Issue#11](https://github.com/JaasielGuerra/SimplePuntodeVenta/commit/03b75427b82f4a5f5d6e69cc8d7c10a5069af609) |
|  Sprint#2 22/05/2021	| [Venta al contado](https://github.com/JaasielGuerra/SimplePuntodeVenta/issues/10)	|![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/sprint2/sprint2.6.png)	|[Issue#10](https://github.com/JaasielGuerra/SimplePuntodeVenta/commit/4107403a4e0d178a2c8613b52a70059cfd70f052) |
|  Sprint#2 22/05/2021	| [CRUD clientes ](https://github.com/JaasielGuerra/SimplePuntodeVenta/issues/9)	|![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/sprint2/sprint2.7.png)	|[Issue#9 ](https://github.com/JaasielGuerra/SimplePuntodeVenta/commit/293d6b948a224138ffdeb65fc3d0cad2154050db) |
|  Sprint#2 22/05/2021	| [Modulo inventario](https://github.com/JaasielGuerra/SimplePuntodeVenta/issues/8)	|![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/sprint2/sprint2.8.png)	|[Issue#8](https://github.com/JaasielGuerra/SimplePuntodeVenta/commit/af5ff40634e9cffdecab32e3600ff59b49fd5b2d) |
|  Sprint#3 29/05/2021	| [Modulo de servicios](https://github.com/JaasielGuerra/SimplePuntodeVenta/issues/18)	|![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/sprint3/sprint3.1.png)	|[Issue#18](https://github.com/JaasielGuerra/SimplePuntodeVenta/commit/9b33e484bd02dccb5bb30cda7e3027626cecffca) |
|  Sprint#3 29/05/2021	| [Manejo compras crédito](https://github.com/JaasielGuerra/SimplePuntodeVenta/issues/17)	|![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/sprint3/sprint3.2.png)	| [Issue#17](https://github.com/JaasielGuerra/SimplePuntodeVenta/commit/f35927114096be218b9efeea0b112497ee2c0465)|
|  Sprint#3 29/05/2021	| [Modulo configuración Empresa ](https://github.com/JaasielGuerra/SimplePuntodeVenta/issues/16)	|![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/sprint3/sprint3.3.png)	|  [Issue#16 ](https://github.com/JaasielGuerra/SimplePuntodeVenta/commit/d9fcd4132d00bb4235c6a83647ef26fa31132e96)|
|  Sprint#3 29/05/2021	| [Reportes del sistema ](https://github.com/JaasielGuerra/SimplePuntodeVenta/issues/21)	|![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/sprint3333.png)	|  [Issue#21 ](https://github.com/JaasielGuerra/SimplePuntodeVenta/commit/475c9180819665840e12d7f58c05e3e6024a3323)|
|  Sprint#3 29/05/2021	| [Módulo de usuarios ](https://github.com/JaasielGuerra/SimplePuntodeVenta/issues/20)	|![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/sprint33332.png)	|  [Issue#20 ](https://github.com/JaasielGuerra/SimplePuntodeVenta/commit/2168dfb6d77e5b2cf17d93292ab0c263a55d7d77)|
|  Sprint#3 29/05/2021	| [Ventas de servicios ](https://github.com/JaasielGuerra/SimplePuntodeVenta/issues/19)	|![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/sprint333323.png)	|  [Issue#19 ](https://github.com/JaasielGuerra/SimplePuntodeVenta/commit/6bc6b868259f94980894a30a6e8127b9040bf67c)|
|  Sprint#3 29/05/2021	| [Backup de la base de datos ](https://github.com/JaasielGuerra/SimplePuntodeVenta/issues/22)	|![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/sprint33332322.png)	|  [Issue#22 ](https://github.com/JaasielGuerra/SimplePuntodeVenta/commit/ebd6003918109861121e4784fc0421dfd8a1e47a)|

#
<a name="Personal"/>

# ` `******Personal y roles del proyecto****** 
#
|  Persona 	| Contacto  	| Rol  	|
|---	|---	|---	|
|  Jaasiel Guerra	| 48349579  	| Scrum Master  	|
|  Jaasiel Guerra	| 48349579  	| Product Owner|
|  Jaasiel Guerra 	| 48349579  	| Desarrollador|
#

## ` `Análisis <a name="ANALISIS"/>


Se describen las funcionalidades del sofware y las funcionalidades que se tubieron por mi persona a la hora del desarrollo del sistema de inventario en el proyecto.

Informacion del proyecto
  - descripción de sprint
 Sprints
 
 Incremento del proyecto
 
 Graficas y registro avance
 

### Pila de Sprint

se presenta presenta los requisitos a desarrollar en el sistema y las responsabilidades que se deben cumplir para el correcto desarrollo de la metodología Scrum.

Responsabilidades del Product Owner

 - Supervisa el cumplimiento de actividades desarrolladas
 - Crea las actividades a seguir durante el desarrollo
 - Supervisa el desarrollo del Scrum Manager
 - Supervisa el desarrollo del documento
 - Realiza las correcciones necesarias en el análisis

Responsabilidades del Scrum Manager

 - Supervisa el cumplimiento de las actividades implantadas
 - Desarrolla el análisis del proyecto
 - Asigna las fechas y las actividades a desarrollar
 - supervisa a los desarrolladores 
 - Crea y modifica actividades 

Responsabilidades del desarrollador

 - Desarrolla el software
 - Cumple con las actividades dispuestas
 - Soluciona las dudas del Scrum Manager
 - Desarrolla los diagramas y ayuda en el desarrollo del análisis


## Cuadros sobre el desarrollo del proyecto.

Sprint#1 
[Ver sprint](https://github.com/JaasielGuerra/SimplePuntodeVenta/milestone/1?closed=1)

Fecha: 17/05/2021
|   ID	|  ACTIVIDADES 	|   DESCRIPCION	|   TIPO	|   ASIGNADOS	|   ESTADO	|
|---	|---	|---	|---	|---	|---	|
|  1 	|   CRUD Articulos	| El objetivo de esta tarea es realizar el CRUD completo del formulario de articulo, Debe crearse un controlador reutilizable para poder usarlo en otros modulos que necesiten la funcionalidad	|  Prioridad alta 	|   Jaasiel Guerra	|   FINALIZADO	|
|   2	|   CRUD ubicaciones	| Persistencia del catalogo de ubicaciones, esta tabla define el lugar donde va estar ubicado cada articulo, estante, caja, etc...  	|   Prioridad normal	|   Jaasiel Guerra	|   FINALIZADO	|
|   3	|   CRUD categorias	|  Realizar CRUD del catalogo 	|   Prioridad normal	|  Jaasiel Guerra 	|   FINALIZADO	|
|   4	|   CRUD marcas	|   Esta tarea comprender la realizacion de un CRUD del catalogo de marcas	|   Prioridad normal	|   Jaasiel Guerra 	|  FINALIZADO  	|
|   5	|   Hacer Interfaces de usuario	|    ventas, articulos, inventario, compras, clietes, proveedores, servicios, usuarios, empresa	|   Prioridad normal	|   Jaasiel Guerra	|  FINALIZADO 	|
|   6	|  Realización ER 	| Registros Obligatorios (fecha_commit, hora_commit, estatus, usuario) por tabla. Ventas, Artpiculos, Inventario, Compras, Clientes, Proveedores, Servicios, Usuarios, Empresa  	|   Prioridad alta	|   Jaasiel Guerra	|   FINALIZADO 	|
|   7	|   Documento de anteproyecto	|   Lo que debo hacer documento formal donde declare todo lo que va llevar el - - proyecto, modulos, caracteristicas, reportes, bocetos... calendario de entregables, Poner al final cuanto va costar, 40 sin poner puntos, Subir proyecto a GitHub, Datos descritos de la propuesta, Descripcion de modulos, Reportes, Bocetos de conceptos UI, Calendario de actividades, Ultimos datos (percio y responsables)	|Prioridad alta documentation   	|   Jaasiel Guerra	|   	FINALIZADO |

Sprint#2
[Ver sprint](https://github.com/JaasielGuerra/SimplePuntodeVenta/milestone/2?closed=1)

Fecha: 22/05/2021

|   ID	|  ACTIVIDADES 	|   DESCRIPCION	|   TIPO	|   ASIGNADOS	|   ESTADO	|
|---	|---	|---	|---	|---	|---	|
|  1 	|   Módulo de compras	| crear un trigger que por cada detalle que se inserte, se sume el inventario y se registre movimiento de entrada en kardex con motivo de realizacion de compra con No. compra, crear un trigger que por cada detalle que se actualice, se reste el inventario y registre una salida en kardex con motivo de cancelacion de compra con No. compra|  Prioridad alta 	|   Jaasiel Guerra	|   FINALIZADO	|
|   2	|   CRUD proveedores	| Realizar el CRUD completo para el catalogo de proveedores|   Prioridad normal	|   Jaasiel Guerra	|   FINALIZADO	|
|   3	|   Manejo Créditos clientes	|  Realizar el CRUD completo para el catalogo de proveedores 	|   Prioridad normal	|  Jaasiel Guerra 	|   FINALIZADO	|
|   4	|   Consultar venta y cancelacion	|   Esta tarea comprender la realizacion de un CRUD del catalogo de marcas	|   Prioridad normal	|   Jaasiel Guerra 	|  FINALIZADO  	|
|   5	|   Venta al credito		|    crear un trigger que por cada detalle que se inserte, se reste el inventario y se registre movimiento de salida en kardex con motivo de realizacion de venta con No. Venta crear un trigger que por cada detalle que se actualice, se sume el inventario y registre una devolucion en kardex con motivo de cancelacion de venta con no. venta	|   Prioridad media	|   Jaasiel Guerra	|  FINALIZADO 	|
|   6	| Venta al contado		| crear un trigger que por cada detalle que se inserte, se reste el inventario y se registre movimiento de salida en kardex con motivo de realizacion de venta con No. Venta crear un trigger que por cada detalle que se actualice, se sume el inventario y registre una devolucion en kardex con motivo de cancelacion de venta con no. venta 	|   Prioridad alta	|   Jaasiel Guerra	|   FINALIZADO 	|
|   7	|   CRUD clientes	|   Realizar un CRUD completo para el catálogo de clientes |Prioridad normal	|   Jaasiel Guerra	|   	FINALIZADO |
|   8	|  Modulo inventario	|  Las tareas que deben cumplirse son: consultar inventario, Ajustar inventario, Consultar movimiento del inventario La consulta del inventario debe contener los siguientes filtros, La busqueda de los siguientes filtros deben ser usando precedimientos mysql, FIltrar por rango de fecha, Buscar movimiento de un articulo (por nombre o descripcion), Suma de totales de inventario usando funciones |Prioridad alta	|   Jaasiel Guerra	|   	FINALIZADO |

Sprint#3
[Ver sprint](https://github.com/JaasielGuerra/SimplePuntodeVenta/milestone/3?closed=1)

Fecha: 29/05/2021

|   ID	|  ACTIVIDADES 	|   DESCRIPCION	|   TIPO	|   ASIGNADOS	|   ESTADO	|
|---	|---	|---	|---	|---	|---	|
|  1 	|   Modulo de servicios	| Funcionalidad completa para el modulo, Realizar registro de un servicio, Actualizacion de servicio, Busqueda de servicio por descripcion, nota: usar funciones mysql	|  Prioridad alta 	|   Jaasiel Guerra	|   FINALIZADO	|
|   2	|   Manejo compras crédito	| Funcionalidad para llevar comprar al credito trigger que por cada insert, se registre en el historial de abono de proveedor, Realizar la compra y registro al credito, Realizar abonos a una compra, Ver abonos, Imprimir comprobante por cada abono 	|   Prioridad media	|   Jaasiel Guerra	|   FINALIZADO	|
|   3	|   Modulo configuración Empresa	|  Modulo destinado para configuracion de datos de la empresa, Cargar logo, registrar datos, Guardar o actualizar datos 	|   Prioridad media	|  Jaasiel Guerra 	|   FINALIZADO	|
|   4	|   Reportes del sistema	|  Usar en los reportes Invocar reportes con preocedimientos almacenado,https://community.jaspersoft.com/wiki/how-execute-oracle-stored-procedure-jaspersoft-studio-621,https://meezageekyside.blogspot.com/#!/2012/04/jasper-reports-ireport-45-using-oracle.html, https://community.jaspersoft.com/questions/845593/calling-mysql-stored-procedure-invalid-jrmxl|   Prioridad media	|  Jaasiel Guerra 	|   FINALIZADO	|
|   5	|   Módulo de usuarios	|  Integracion del modulo de usuarios al sistema, CRUD de permisos, CRUD de usuarios, Hacer sistema de loguin, Validar permisos a modulos	|   Prioridad media	|  Jaasiel Guerra 	|   FINALIZADO	|
|   6	|   Ventas de servicios	|  Integracion al modulo de compras, Buscar un servicio por codigo o descripcion, Agregar servicio seleccionando su precio y ponerlo en el detalle de venta, Realizar venta y demas procedimientos.|   Prioridad alta	|  Jaasiel Guerra 	|   FINALIZADO	|
|   7	|   Backup de la base de datos	|  Esto implica el exportado del esquema y la data de la base de datos en un archivo, para poner sistema en produccion|   Prioridad alta	|  Jaasiel Guerra 	|   FINALIZADO	|
## Desarrollo de sprints

Los Sprint desarrollados fueron 3 los cuales se describirá el tiempo en que se desarrollaron los Sprint.

Sprint#1

El desarrollo del sprint 1 fue de 13 días el cual empezó el 2 de mayo y culmino el 15/05/2021 donde se desarrollaron 7 actividades que ya se mostraron y sus respectivas descripciones.

Sprint#2

El desarrollo del sprint 2 fue de 6 días el cual empezó en la tercera semana de mayo y culmino el 22/05/2021 donde se desarrollaron 8 actividades que ya se mostraron y sus respectivas descripciones.

Sprint#3

el desarrollo del sprint 3 fue de 7 días el cual empezó en la cuarta semana de mayo y culmino el 29/05/2021 donde se desarrollaron 7 actividades que ya se mostraron y sus respectivas descripciones.

## Grafica de desarrollo de los Sprints

Se presentada el desarrollo de los sprint por medio de una grafica donde se puede observar el desarrollo que tuvieron los sprint durante el tiempo estipulado en el desarrollo del software. 

[Grafica de desarrollo](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/Documentos/Grafica%20de%20avances%20de%20sprints.docx)

![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/Grafica/grafica.png)

## Presentación de capturas del sistema desarrollado

Se presentara el sistema de desarrollo por medio de capturas donde se mostraran  las diferentes ventanas del software desarrollado.
[La version 1.0 funcional del sistema se encuentra aquí](https://github.com/JaasielGuerra/SimplePuntodeVenta/releases/tag/1.0)
#
**Ventana de proveedores**

[Proveedores](https://github.com/JaasielGuerra/SimplePuntodeVenta/tree/master/SimplePuntodeVenta/src/main/java/com/guerra/simplepuntodeventa/vista/proveedores)

![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/programa/PROVEEDORES/Captura%20de%20pantalla%20de%202021-05-20%2016-38-43.png)
![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/programa/PROVEEDORES/Captura%20de%20pantalla%20de%202021-05-20%2016-39-18.png)
![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/programa/PROVEEDORES/Captura%20de%20pantalla%20de%202021-05-20%2016-39-29.png)
![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/programa/PROVEEDORES/Captura%20de%20pantalla%20de%202021-05-20%2016-39-43.png)

**Ventana de reportes**

[Reportes](https://github.com/JaasielGuerra/SimplePuntodeVenta/tree/master/SimplePuntodeVenta/src/main/java/com/guerra/simplepuntodeventa/vista/reportes)

![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/programa/REPORTES/Captura%20de%20pantalla%20de%202021-05-20%2016-40-06.png)

**Ventana de Servicios**

[Servicios](https://github.com/JaasielGuerra/SimplePuntodeVenta/tree/master/SimplePuntodeVenta/src/main/java/com/guerra/simplepuntodeventa/vista/servicios)

![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/programa/SERVICIOS/Captura%20de%20pantalla%20de%202021-05-20%2016-40-32.png)

**Ventana de usuarios**

[Usuarios](https://github.com/JaasielGuerra/SimplePuntodeVenta/tree/master/SimplePuntodeVenta/src/main/java/com/guerra/simplepuntodeventa/vista/usuarios)

![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/programa/USUARIOS/Captura%20de%20pantalla%20de%202021-05-20%2016-40-58.png)
![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/programa/USUARIOS/Captura%20de%20pantalla%20de%202021-05-20%2016-41-29.png)
![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/programa/USUARIOS/Captura%20de%20pantalla%20de%202021-05-20%2016-41-45.png)

**Ventana de ventas**

[Ventas](https://github.com/JaasielGuerra/SimplePuntodeVenta/tree/master/SimplePuntodeVenta/src/main/java/com/guerra/simplepuntodeventa/vista/ventas)

![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/programa/VENTAS/Captura%20de%20pantalla%20de%202021-05-20%2016-42-02.png)
![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/programa/VENTAS/Captura%20de%20pantalla%20de%202021-05-20%2016-42-43.png)
![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/programa/VENTAS/Captura%20de%20pantalla%20de%202021-05-20%2016-43-00.png)

**Ventana de articulos**

[Articulos](https://github.com/JaasielGuerra/SimplePuntodeVenta/tree/master/SimplePuntodeVenta/src/main/java/com/guerra/simplepuntodeventa/vista/articulos)

![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/programa/articulos/Captura%20de%20pantalla%20de%202021-05-20%2016-27-38.png)
![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/programa/articulos/Captura%20de%20pantalla%20de%202021-05-20%2016-28-08.png)
![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/programa/articulos/Captura%20de%20pantalla%20de%202021-05-20%2016-28-35.png)
![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/programa/articulos/Captura%20de%20pantalla%20de%202021-05-20%2016-28-56.png)
![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/programa/articulos/Captura%20de%20pantalla%20de%202021-05-20%2016-29-10.png)

**Ventana de cliente**

[Cliente](https://github.com/JaasielGuerra/SimplePuntodeVenta/tree/master/SimplePuntodeVenta/src/main/java/com/guerra/simplepuntodeventa/vista/clientes)

![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/programa/cliente/Captura%20de%20pantalla%20de%202021-05-20%2016-32-55.png)
![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/programa/cliente/Captura%20de%20pantalla%20de%202021-05-20%2016-33-31.png)
![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/programa/cliente/Captura%20de%20pantalla%20de%202021-05-20%2016-33-57.png)

**Ventana de compras**

[Compras](https://github.com/JaasielGuerra/SimplePuntodeVenta/tree/master/SimplePuntodeVenta/src/main/java/com/guerra/simplepuntodeventa/vista/compras)

![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/programa/compras/Captura%20de%20pantalla%20de%202021-05-20%2016-34-19.png)
![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/programa/compras/Captura%20de%20pantalla%20de%202021-05-20%2016-34-46.png)
![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/programa/compras/Captura%20de%20pantalla%20de%202021-05-20%2016-35-07.png)
![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/programa/compras/Captura%20de%20pantalla%20de%202021-05-20%2016-35-36.png)

**Ventana de configuración**

[Configuracion](https://github.com/JaasielGuerra/SimplePuntodeVenta/tree/master/SimplePuntodeVenta/src/main/java/com/guerra/simplepuntodeventa/vista/empresa)

![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/programa/configuracion/Captura%20de%20pantalla%20de%202021-05-20%2016-36-42.png)

**Ventana de inventario**

[Inventario](https://github.com/JaasielGuerra/SimplePuntodeVenta/tree/master/SimplePuntodeVenta/src/main/java/com/guerra/simplepuntodeventa/vista/inventario)

![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/programa/inventario/Captura%20de%20pantalla%20de%202021-05-20%2016-37-16.png)
![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/programa/inventario/Captura%20de%20pantalla%20de%202021-05-20%2016-37-41.png)
![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/programa/inventario/Captura%20de%20pantalla%20de%202021-05-20%2016-38-00.png)
![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/programa/inventario/Captura%20de%20pantalla%20de%202021-05-20%2016-38-26.png)

**Ventana de menu**

[Menu](https://github.com/JaasielGuerra/SimplePuntodeVenta/tree/master/SimplePuntodeVenta/src/main/java/com/guerra/simplepuntodeventa/vista)

![](https://github.com/JaasielGuerra/SimplePuntodeVenta/blob/master/fotos/programa/Captura%20de%20pantalla%20de%202021-05-20%2016-45-21.png)







