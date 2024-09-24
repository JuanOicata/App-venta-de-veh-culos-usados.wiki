
**1. Registro de Usuarios**

    Caso de Prueba 1: Registro exitoso como comprador
        Datos de entrada: Nombre, correo electrónico, número de contacto, dirección y contraseña segura completos.
        Resultado esperado: Usuario registrado exitosamente como comprador.

    Caso de Prueba 2: Registro exitoso como vendedor
        Datos de entrada: Nombre, correo electrónico, número de contacto, dirección y contraseña segura completos.
        Resultado esperado: Usuario registrado exitosamente como vendedor.

    Caso de Prueba 3: Datos faltantes en el registro
        Datos de entrada: Campos de registro incompletos.
        Resultado esperado: Mensaje de error indicando que todos los campos son obligatorios.

    Caso de Prueba 4: Contraseña no segura
        Datos de entrada: Contraseña que no cumple con los criterios de seguridad.
        Resultado esperado: Mensaje de error indicando que la contraseña debe ser segura.

2. Gestión de Vehículos (Vendedores)

    Caso de Prueba 5: Registro exitoso de un vehículo
        Datos de entrada: Marca, modelo, año de fabricación, kilometraje, precio, descripción detallada y fotos.
        Resultado esperado: Vehículo publicado y visible para todos los usuarios.

    Caso de Prueba 6: Registro de vehículo con datos incompletos
        Datos de entrada: Campos de registro incompletos.
        Resultado esperado: Mensaje de error indicando que todos los campos son obligatorios.

    Caso de Prueba 7: Actualización de vehículo
        Datos de entrada: Cambios en la información de un vehículo ya registrado.
        Resultado esperado: Información del vehículo actualizada exitosamente.

    Caso de Prueba 8: Eliminación de vehículo
        Datos de entrada: Solicitud de eliminación de un vehículo.
        Resultado esperado: Vehículo eliminado exitosamente.

3. Exploración de Vehículos (Compradores)

    Caso de Prueba 9: Visualización de vehículos disponibles
        Datos de entrada: Acceso a la sección de vehículos.
        Resultado esperado: Listado de vehículos visibles con imágenes y detalles.

    Caso de Prueba 10: Uso de filtros de búsqueda
        Datos de entrada: Filtros aplicados por marca, modelo, año, estado y rango de precios.
        Resultado esperado: Resultados filtrados que coinciden con los criterios especificados.

    Caso de Prueba 11: Visualización de detalles completos de un vehículo
        Datos de entrada: Selección de un vehículo específico.
        Resultado esperado: Detalles completos del vehículo, incluidas imágenes y datos del vendedor.

4. Comparación de Vehículos

    Caso de Prueba 12: Comparación de vehículos
        Datos de entrada: Selección de hasta tres vehículos.
        Resultado esperado: Visualización de diferencias clave entre los vehículos seleccionados.

5. Sistema de Pago

    Caso de Prueba 13: Pago exitoso
        Datos de entrada: Detalles de pago válidos (tarjeta de crédito/débito, transferencia bancaria, etc.).
        Resultado esperado: Pago procesado exitosamente, notificación enviada al comprador y vendedor.

    Caso de Prueba 14: Pago fallido
        Datos de entrada: Detalles de pago inválidos.
        Resultado esperado: Mensaje de error indicando que el pago no se pudo procesar.

6. Interacción entre Comprador y Vendedor

    Caso de Prueba 15: Mensajería directa
        Datos de entrada: Mensaje enviado por el comprador al vendedor.
        Resultado esperado: Mensaje enviado exitosamente.

    Caso de Prueba 16: Calificación de vendedor
        Datos de entrada: Calificación y comentarios del comprador.
        Resultado esperado: Calificación registrada y visible para otros usuarios.