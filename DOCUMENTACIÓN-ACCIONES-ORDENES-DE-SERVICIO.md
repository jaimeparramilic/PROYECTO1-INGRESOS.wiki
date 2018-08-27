**ACCIONES**
Las acciones asociadas a la gestión de las ordenes de servicio están clasificadas en regiones asociadas a paquetes de funcionalidades. A continuación se describe cada una de las regiones y acciones contenidas en las acciones ([Ver código fuente](https://github.com/jaimeparramilic/PROYECTO1-INGRESOS/blob/master/syncfusion_payc/syncfusion_payc/Controllers/FlujoProyectosController.cs)):

**Acciones relacionadas con vistas:** Incluye las acciones para la visualización de a las vistas [Index](https://github.com/jaimeparramilic/PROYECTO1-INGRESOS/blob/master/syncfusion_payc/syncfusion_payc/Views/FlujoProyectos/Index.cshtml), [Add](https://github.com/jaimeparramilic/PROYECTO1-INGRESOS/blob/master/syncfusion_payc/syncfusion_payc/Views/FlujoProyectos/Add.cshtml), [pendientes_facturar](https://github.com/jaimeparramilic/PROYECTO1-INGRESOS/blob/master/syncfusion_payc/syncfusion_payc/Views/FlujoProyectos/pendientes_facturar.cshtml) y [Edit](https://github.com/jaimeparramilic/PROYECTO1-INGRESOS/blob/master/syncfusion_payc/syncfusion_payc/Views/FlujoProyectos/Edit.cshtml) para la gestión de las ordenes de servicio.

**Guardar elementos documentales**: Contiene las acciones relacionadas con el almacenaje, eliminación y edición de los archivos adjuntos (contrato, acta de inicio de proyecto y documentos descriptivos para la asignación de los roles).

**Cargue datos roles**: Contiene las acciones relacionadas con la [grid](https://mvc.syncfusion.com/demos/web/grid/hierarchygrid) para el cargue de información asociada a los roles de la orden de servicio. _GetOrderData_rol_ permite las acciones relacionadas con la busqueda, filtrado y paginación de la grid,  _PerformInsert_rol_ permite el insert de nuevos roles a ordenes de servicio, _PerformUpdate_rol_ permite la actualización de roles asociados a las ordenes de servicio y _PerformDelete_rol_ su eliminación. 

**Cargue de datos items**:Contiene las acciones relacionadas con la [grid](https://mvc.syncfusion.com/demos/web/grid/hierarchygrid) para el cargue de información asociada a los items de la orden de servicio. _GetOrderData_item_ permite las acciones relacionadas con la busqueda, filtrado y paginación de la grid,  _PerformInsert_item_ permite el insert de nuevos items a ordenes de servicio, _PerformUpdate_rol_ permite la actualización de roles asociados a las ordenes de servicio y _PerformDelete_item_ su eliminación. 

**Guardar etapas**: Contiene las acciones asociadas al almacenaje de nuevos contratos, proyectos y su actualización.

**Regenerar flujos**: Contiene las acciones _regenerar_flujo_rol_ y _regenerar_flujo_item_ que permiten la regeneración de los flujos de ingresos a partir de las tablas contrato_rol y items_contratos.

**Index orden de servicio**: Contiene las acciones _GetOrderData_contrato_proyecto_ y _PerformDelete_contrato_proyecto_ para la gestión de las operaciones de busqueda de la [grid](https://mvc.syncfusion.com/demos/web/grid/hierarchygrid) que aparece en la vista [Index](https://github.com/jaimeparramilic/PROYECTO1-INGRESOS/blob/master/syncfusion_payc/syncfusion_payc/Views/FlujoProyectos/Index.cshtml) de las ordenes de servicio y para la eliminación de ordenes de servicio respectivamente.

**Completa**: Contiene la acción _cerrar_cargue_ para la revisión de la completitud del cargue o edición de las ordenes de servicio.

**Finalizar o revertir**: Contiene las acciones de finalización o reversión de la finalización de las ordenes de servicio. Solo las ordenes finalizadas deben ser presentadas para añadir colaboradores, generar facturas o registras items reembolsables variables.

**Incrementos Salariales**: Incluye las acciones de generación _cargue_inicial_incrementos_ para el cargue inicial de los incrementos para la orden de servicio que se encuentra en edición o adición y las acciones _GetOrderData_incrementos_, _PerformInsert_incrementos_,_PerformUpdate_incrementos_ y _PerformDelete_incrementos_ para la gestión de la [grid](https://mvc.syncfusion.com/demos/web/grid/hierarchygrid) de gestión de los incrementos de cada orden.

**Pendientes facturar**: Contiene las acciones asociadas a la vista [pendientes_facturar](https://github.com/jaimeparramilic/PROYECTO1-INGRESOS/blob/master/syncfusion_payc/syncfusion_payc/Views/FlujoProyectos/pendientes_facturar.cshtml). Por un lado, la acción _valor_facturar_ que permite la ejecución del script de R de la función valor a facturar. Por otro lado, la acción _GetOrderData_pendientes_facturar_ que permite las opraciones de gestión de la [grid](https://mvc.syncfusion.com/demos/web/grid/hierarchygrid) contenida en la vista [pendientes_facturar](https://github.com/jaimeparramilic/PROYECTO1-INGRESOS/blob/master/syncfusion_payc/syncfusion_payc/Views/FlujoProyectos/pendientes_facturar.cshtml)



