
| Campo            | Información                                                                                              |
|------------------|----------------------------------------------------------------------------------------------------------|
| **Autor**        | Esteban/Juan                                                                        |    
| **Nombre**       | Registro de usuarios                                                                                     |
| **Descripción**  | El usuario puede registrarse ingresando los datos solicitados de usuario seleccionando su rol (comprador o vendedor), tales como: nombre y una contraseña |
| **Datos entrada**| Nombre y contraseña                                                                              |
| **Datos salida** | N/A            |
| **Actor**        | Usuario (Comprador/Vendedor)                                                                                                      |
| **Requerimiento base** | RQ-01                                                                                              |
| **Precondiciones** | N/A                                                                                                    |
| **Postcondiciones** | El usuario podrá ingresar con su cuenta creada                                                        |
| **Mockup**       | ![image](https://github.com/user-attachments/assets/c292f290-9b71-40e1-ab24-a8d9fcfd2011)                                                                                         |

**Flujo**
---

| Actor            | Sistema|
|------------------|--------|
| 1.El usuario selecciona la opción "Registrar usuario".|       |       
| 2.Introduce sus datos personales (nombre, contraseña, rol: comprador o vendedor). |3.El sistema valida los datos y crea una cuenta.  |

**Excepciones**

| Paso    | Solución|
|------------------|--------|
|                  |        |
|1. Al intentar registrarse, el usuario esta repetido |1. Generara un mensaje avisando del error |

 