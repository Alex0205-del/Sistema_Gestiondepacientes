# Sistema de Gestión de Pacientes — Enfermería (TESJO) 🏥

Sistema web desarrollado para el área de Enfermería del Tecnológico de Estudios Superiores de Jocotitlán (TESJO). Incluye una página principal informativa, formularios para administrar pacientes y catálogos, consultas multitabla, login/registro de usuarios, recuperación de contraseña y generación de PDFs con TCPDF.

## ¿Para qué sirve?

- Gestionar información de pacientes y registros clínicos en una base de datos Oracle.
- Registrar, buscar, listar y eliminar datos de pacientes, departamentos, consultas médicas, medicamentos, signos vitales y padecimientos.
- Realizar consultas multitabla para obtener estadísticas, como el promedio de peso por género, consultas con restricción de edad, padecimientos y medicamentos.
- Generar documentos PDF, como recetas médicas y datos de consultas.
- Gestionar usuarios mediante inicio de sesión, registro y recuperación de contraseña.

## Módulos y estructura

```text
index.html                 # Portada principal del sistema (incluye conexión a Oracle en PHP)
index1.html                # Pantalla de inicio de sesión y registro
log/                       # Login, registro y validación de usuarios
recuperacion_pass/         # Recuperación de contraseña
tablasBD/                  # Formularios de alta, búsqueda, eliminación y listado de las tablas
funciones/fun_*/           # Scripts PHP de inserción, búsqueda y eliminación por tabla
consultasMultitabla/       # Cinco consultas multitabla con sus formularios y resultados
pdf/                       # Generación de PDFs con TCPDF
assets/, css/, js/, img/, lib/  # Recursos de interfaz y librerías
```

Las tablas principales de Oracle utilizadas por el sistema son `Enf_Paciente`, `Enf_Departamento`, `Enf_Consulta_Medica`, `Enf_Medicamento`, `Enf_SignosVitales`, `Enf_Padecimiento` y `ENF_USUARIO`.

## Tecnologías

- PHP con la extensión **OCI8** para conectarse a Oracle (`oci_connect`)
- Oracle Database XE (`localhost/xe`)
- HTML5, CSS3, JavaScript, Bootstrap y jQuery
- TCPDF para la generación de PDFs

## Requisitos y configuración

1. Contar con un servidor web con PHP y la extensión `oci8` habilitada (por ejemplo, Apache con XAMPP, Laragon o similar).
2. Tener disponible la base de datos Oracle en `localhost/xe` con las tablas del sistema. El repositorio no incluye un script SQL de creación de la base de datos.
3. Revisar las credenciales de conexión escritas directamente en los archivos PHP (usuario `SYSTEM` y contraseña de ejemplo) y reemplazarlas por un archivo de configuración seguro o variables de entorno antes de usar el sistema en producción.
4. Para los PDFs, colocar la librería TCPDF en la carpeta `tcpdf/` (los scripts la cargan como `../tcpdf/tcpdf.php`). El repositorio incluye `pdf/TCPDF-main.zip`.
5. Servir el proyecto desde el servidor web y abrir `index.html` o `index1.html` en el navegador. Algunas rutas y enlaces usan rutas relativas del entorno original (`../aenfermeria/...`), por lo que pueden necesitar ajustes según dónde se despliegue.

## Equipo

- Cruz Salvador Alexander
- Lorenzo Gerardo Kevin
- Hernandez Longinos Juan Manuel
