| Campo            | Información                                                                                              |
|------------------|----------------------------------------------------------------------------------------------------------|
| **Autor**        | Juan/Esteban                                                                                             |    
| **Nombre**       | Realizar Compra                                                                                          |
| **Descripción**  | El comprador finaliza la compra de un vehículo a través de la app generando una notificación al vendedor y al comprador garantizando su compra exitosa |              
| **Datos entrada**| numero de tarjeta y contraseña                                                                           |                                                          
| **Datos salida** | Notificación de compra                                                                                   |
| **Actor**        | Comprador                                                                                                |
| **Requerimiento base** | RQ-05                                                                                              |
| **Precondiciones** | El comprador ha seleccionado un vehículo y desea comprarlo.                                            |                                                                            
| **Postcondiciones** | El vehículo es marcado como vendido, y el vendedor recibe una notificación.                           |
| **Mockup**       | ![image](https://github.com/user-attachments/assets/5cb6cef7-b878-4b65-88b4-e2bd9797e9db)                                                                                         |

**Flujo**
---

| Actor            | Sistema|
|------------------|--------|
| 1.El comprador selecciona la opción "Comprar vehículo". |        |       
| 2.El comprador confirma la compra. |3.El sistema genera la transacción y notifica al vendedor.|   


**Excepciones**

| Paso    | Solución|
|------------------|--------|
|                  |        |
|1. Al seleccionar la opcion de compra y el sistema verificar la información pero detecta que el saldo es insuficiente para completar la transacción | 1.Generara un mensaje avisando del error |
  