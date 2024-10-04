| Campo            | Información                                                                                              |
|------------------|----------------------------------------------------------------------------------------------------------|
| **Autor**        | Comprador                                                                                                |    
| **Nombre**       | Exploración de Vehículos                                                                                 |
| **Descripción**  |  El comprador puede buscar vehículos disponibles aplicando varios filtros como marca, modelo, precio.    |
| **Datos entrada**|             |                                                          
| **Datos salida** | N/A            |
| **Actor**        | Usuario                                                                                                  |
| **Requerimiento base** | RQ-03                                                                                              |
| **Precondiciones** | El comprador ha iniciado sesión                                                                        |                                       
| **Postcondiciones**| El comprador visualiza una lista de vehículos que coinciden con los filtros aplicados.                                                                  |
| **Mockup**       | ![image](https://github.com/user-attachments/assets/2fa60ad4-f031-4100-a8fd-fdef64c83383)                                                                                         |

**Flujo**
---

| Actor            | Sistema|
|------------------|--------|
| 1.El comprador selecciona la opción "Buscar vehículo". |        |       
| 2.Introduce los filtros de búsqueda (marca, modelo, año, precio.). |3.El sistema muestra una lista de vehículos que cumplen con los criterios. |                                                                            |

**Excepciones**

| Paso    | Solución|
|------------------|--------|
|                  |        |
|1.El sistema no encuentra ningún vehículo que cumpla con los criterios de búsqueda definidos por el comprador.  |1. No se muestra ningún vehículo, y el comprador debe ajustar los filtros si desea continuar explorando. |

