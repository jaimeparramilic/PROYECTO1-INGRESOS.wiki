1. Habilitar Internet Explorer para descargas de Internet desde el explorador.

1.1. En Internet Explorer ir a Opciones de Internet

1.2. Luego en la pestaña de seguridad dar clic sobre el botón de Custom Level.

1.3. Buscar la opción de descargas y asegurarse de que esté habilitado, junto con la revisión de las demás alternativas necesarias.

1.4. **Nota: No olvidar crear una contraseña para el usuario sa (super admin) durante la instalación**

1.5. Habilitar puertos TCP **1433** y **1434** en el firewall de windows https://www.vultr.com/docs/how-to-open-a-port-in-windows-firewall-on-windows-server-2012 y en el firewall de google cloud https://cloud.google.com/vpc/docs/firewalls

1.6. Para los casos en los cuales el puerto es externo, verificar que ha quedado abierto con alguna herramienta para checkeo de puertos https://www.yougetsignal.com/tools/open-ports/

1.7. Habilitar la conexión remota al sql server https://blogs.msdn.microsoft.com/walzenbach/2010/04/14/how-to-enable-remote-connections-in-sql-server-2008/

1.8. Apuntar el puerto 1433 a la instancia de la base de datos desde el management para toda IP como al final del siguiente link https://blogs.msdn.microsoft.com/walzenbach/2010/04/14/how-to-enable-remote-connections-in-sql-server-2008/