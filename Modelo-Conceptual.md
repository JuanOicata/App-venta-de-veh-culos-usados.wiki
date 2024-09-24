![image](https://github.com/user-attachments/assets/a295a55f-9a3e-4694-b9c8-824866015f8e)

---
El modelo conceptual mostrado en la imagen refleja las principales entidades y relaciones involucradas en la simulación del proceso de venta de vehículos usados, tal como se describe en el proyecto. Las entidades principales incluyen Vendedor, Comprador, Vehículo y Pago. Los vendedores pueden registrar vehículos, los cuales contienen información como marca, modelo, año, descripción y precio. Los compradores pueden visualizar los vehículos disponibles y realizar compras. El sistema también registra los pagos asociados a las transacciones entre compradores y vendedores. Esta estructura permite gestionar de manera eficiente el inventario de vehículos y las transacciones de compra-venta, proporcionando una base sólida para las funcionalidades mencionadas, como la búsqueda de vehículos y el proceso de pago.


CONCEPTO | DESCRIPCIÓN | OBSERVACIONES
-- | -- | --
Usuario |id: Identificador único, nombre: Nombre del usuario | Información básica para el registro y autenticación.
Registro Usuario | id: Identificador único, usuario: Información del usuario (nombre, etc.) | Proceso para registrar un nuevo usuario.
Iniciar Sesion | usuario: Identificador del usuario, password: Contraseña del usuario | Proceso de autenticación para acceder al sistema.
Seleccionar Vnetana | modo: Opción seleccionada (Compra o Venta)| Permite elegir si el usuario quiere comprar o vender un vehículo.
Elección | id: Identificador único, nombre: Nombre de la elección, fecha_inicio: Fecha y hora de inicio, fecha_fin: Fecha y hora de finalización, candidatos: Lista de candidatos, votos: Número total de votos | Define y gestiona una elección.
IniciarElección | Comienza la elección | Cambia el estado de la elección a activa.
FinalizarElección | Termina la elección | Cambia el estado de la elección a finalizada.
ContarVotos | Cuenta los votos emitidos | Método para calcular los resultados.





