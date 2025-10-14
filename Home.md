### **Descripcion**
**como**:Gestor de contastos 
**quiero**:Registrar contactos nuevos 
**para**:Almacenarlos, poder buscarlos y hacer uso de ellos 

###**Cristerios de aceptacion**

1.Se presenta una pagina con un formulario que contiene los siguientes campos:

-Nombre:cadena de caracteres de minimo 1 y maximo 100 obligatorio

-Numero de telefono:cadena de caracteres debe de ser de 10 caracteres opcionales 

-Correo electronico:cadena de carecteres de maximo 100 opcional, se debe verificar que el correo sea un direccion de correo validad (es decir que tenga el caracter @ y el dominio)
- cargo :lista de seleccion y es opcional

2.al menos se debe ingresar el o el telefono o el correo electronico pero los dos no puedes ser vacios.

3.se debe presentar una boton llamado (registrar) que al precionarlo almecene el contacto del sistema. Si la operacion es exitosa se presenta un  mesaje de exito, si la operacion es fallida, se presenta un mensaje con la causa del error.

4.se debe presentar un boton llamado [cancelar] que al presionarlo limpie el formulario y no guarde cambios. 