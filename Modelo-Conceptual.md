![image](https://github.com/user-attachments/assets/a295a55f-9a3e-4694-b9c8-824866015f8e)

---
El modelo conceptual mostrado en la imagen refleja las principales entidades y relaciones involucradas en la simulación del proceso de venta de vehículos usados, tal como se describe en el proyecto. Las entidades principales incluyen Vendedor, Comprador, Vehículo y Pago. Los vendedores pueden registrar vehículos, los cuales contienen información como marca, modelo, año, descripción y precio. Los compradores pueden visualizar los vehículos disponibles y realizar compras. El sistema también registra los pagos asociados a las transacciones entre compradores y vendedores. Esta estructura permite gestionar de manera eficiente el inventario de vehículos y las transacciones de compra-venta, proporcionando una base sólida para las funcionalidades mencionadas, como la búsqueda de vehículos y el proceso de pago.


CONCEPTO | DESCRIPCIÓN | OBSERVACIONES
-- | -- | --
**Usuario** |id: Identificador único, nombre: Nombre del usuario | Información básica para el registro y autenticación.
**Registro Usuario** | id: Identificador único, usuario: Información del usuario (nombre, etc.) | Proceso para registrar un nuevo usuario.
**Iniciar Sesion** | usuario: Identificador del usuario, password: Contraseña del usuario | Proceso de autenticación para acceder al sistema.
**Seleccionar Vnetana** | modo: Opción seleccionada (Compra o Venta)| Permite elegir si el usuario quiere comprar o vender un vehículo.
**Registrar Vehiculo** | vehículo: Información del vehículo (marca, modelo, precio), vendedor: Usuario que registra el vehículo| El proceso para registrar un vehículo en venta.
**Vehiculo** | id: Identificador único del vehículo, marca: Marca, modelo: Modelo, precio: Precio del vehículo, vendedor: Vendedor del vehículo| Información de los vehículos disponibles en el sistema.
**Exploracion de Vehiculos**|Permite al comprador explorar los vehículos disponibles en el sistema.| Se muestran todos los vehículos registrados por los vendedores.
**Buscar Vehiculo** |filtro: Filtros aplicados (marca, modelo, precio)  | Filtra los vehículos disponibles según los criterios del comprador.
**Comprar Vehiculo** | vehículo: Identificador del vehículo, comprador: Identificador del comprador | Proceso para realizar la compra de un vehículo seleccionado.
**Sistema de Pago** | Procesa el pago del comprador por el vehículo seleccionado | Puede seleccionar diferentes tipos de transaccion
**Realizar Pago** | comprador: Información del comprador, monto: Monto a pagar | Método para ejecutar el pago.




