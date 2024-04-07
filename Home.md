Bienvenido a la wiki del Grupo 1 de la Materia de Proyecto Final MISW4501-2024-11 y MISW4502-2024-12

# Integrantes de Grupo 1:

|   Nombre                         |   Correo                      | Codigo    | 
|----------------------------------|-------------------------------|-----------|
| Jhon Fredy Guzmán Caicedo        | jf.guzmanc1@uniandes.edu.co   | 202216872 |
| Haiber Humberto Galindo Sanchez  | h.galindos@uniandes.edu.co    | 202216850 |
| Jorge M. Carrillo                | jm.carrillo@uniandes.edu.co   | 200426097 |
| Shiomar Alberto Salazar Castillo | s.salazarc@uniandes.edu.co    | 202213359 |

### Enlace a Tablero de Trabajo:
https://github.com/users/shiomar-salazar/projects/6

### Enlace a Repositorio de Backend:
https://github.com/shiomar-salazar/MISW-PF-Grupo1-Backend

### Enlace a Repositorio de Movil:
https://github.com/shiomar-salazar/MISW-PF-Grupo1-Movil

### Flujo de trabajo
| Nombre rama | Propósito |
| - | - |
| master | Tener el código productivo en versiones siempre estables |
| feature/XXX| XXX: equivale al número de tarea que se está desarrollando o HU, en estas ramas cada miembro del equipo, desarrollara las funcionalidades necesarias para el cumplimiento del caso de uso y los criterios de aceptación, antes de integrar en master|
| fix/master-xxx| xxx: equivale al número de versión generada, si luego de generar una versión en producción, se encuentra un bug o algo a corregir que no se identifico previamente, se crea esta rama a partir de master, se corrige el defecto y luego se hace merge nuevamente a la rama master para asegurar que todo el código se encuentre actualizado|


### Flujo de Integracion y Despliegue Continuo:
* La integracion Continua inicia cuando se crea una nueva version en master.
* La integracion continua hace un build completo de la aplicacion.
* Si el build es exitoso se ejecutan todas las pruebas unitarias y de cobertura.
* Si las pruebas unitarias y de cobertura son existosas se ejecutan las pruebas E2E.
* Si las pruebas E2E son exitosas se inicia la construcción de la imagen de la aplicación.
* Posteriormente se Publica la imagen en Artifact Registry.

 
