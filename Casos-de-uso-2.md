
| Campo            | Información                                                                                              |
|------------------|----------------------------------------------------------------------------------------------------------|
| **Autor**        | Esteban/Juan                                                                                             |    
| **Nombre**       | Iniciar sesión                                                                                           |
| **Descripción**  | El usuario podrá iniciar sesión con su usuario y contraseña                                              |
| **Datos entrada**| Nombre y contraseña                                                                                      |
| **Datos salida** | N/A            |
| **Actor**        |  Usuario (Comprador/Vendedor)                                                                                                  |
| **Requerimiento base** | RQ-01                                                                                              |
| **Precondiciones** | El usuario ya tiene una cuenta en la plataforma.                                                       |
| **Postcondiciones** | El usuario accede a la plataforma con los permisos correspondientes a su rol (comprador o vendedor).  |                                                  |
| **Mockup**       | ![image](https://github.com/user-attachments/assets/57462300-cce4-4afd-9417-d57bdee9398a)                                                                                        |

**Flujo**
---

| Actor            | Sistema|
|------------------|--------|
|1. El usuario llena el campo de nombre y contraseña|        |       
|2. El usuario oprime el botón de iniciar sesión |3. El sistema verifica las credenciales y permite el acceso. |

**Excepciones**

| Paso    | Solución|
|------------------|--------|
|                  |        |
|  1.Al intentar iniciar sesion, el usuario/contraseña esta mal escrito| Generara un mensaje avisando del error |
 