* En el siguiente link esta un tutorial para la creación de aplicaciones tipo MVC haciendo uso de entity framwork. https://docs.microsoft.com/en-us/aspnet/mvc/overview/getting-started/getting-started-with-ef-using-mvc/creating-an-entity-framework-data-model-for-an-asp-net-mvc-application

* Cuando se modifique alguna tabla de la base de datos, la misma tabla en el modelo de entity framework que esta en la aplicación debe ser eliminada e incluida de nuevo, sino, la aplicación generará errores.

* EN CASO DE LOS ERRORES:
Exception thrown: 'System.Reflection.TargetInvocationException' in mscorlib.dll
An exception of type 'System.Reflection.TargetInvocationException' occurred in mscorlib.dll but was not handled in user code
Se produjo una excepción en el destino de la invocación.

Se detectó una referencia circular al serializar un objeto de tipo 'System.Data.Entity.DynamicProxies

SOLUCION:
en el dbContext:

public partial class test_payc_contabilidadEntities : DbContext
    {
        public test_payc_contabilidadEntities()
            : base("name=test_payc_contabilidadEntities")
        {
            this.Configuration.ProxyCreationEnabled = false;
            this.Configuration.LazyLoadingEnabled = false;
        }