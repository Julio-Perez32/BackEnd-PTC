# Sapientiae · Backend

API REST de **Sapientiae**, una plataforma de gestión académica para universidades. Centraliza la planificación académica (facultades, carreras, pensum, materias y ciclos), el registro académico de estudiantes (inscripciones, evaluaciones y rendimiento), la gestión de personal docente y administrativo, y el control de acceso por roles.

Proyecto Técnico Científico (PTC) 2025.

---

## Funcionalidades

- **Autenticación con JWT**: inicio y cierre de sesión, consulta del usuario actual. El token se entrega en una cookie `httpOnly` (para la web) y también en el cuerpo de la respuesta (para clientes móviles), y se acepta como cookie o como encabezado `Authorization: Bearer`.
- **Control de acceso por roles**: Administrador, Registro académico, Recursos Humanos, Docente y Estudiante, con permisos distintos por módulo y por método HTTP.
- **Contraseñas seguras**: hash con Argon2. Al crear un usuario se genera una contraseña temporal y se envía por correo de bienvenida.
- **Estructura institucional**: universidades, facultades, decanos, localidades (sedes), departamentos y correlativos.
- **Planificación académica**: carreras, tipos de grado, modalidades, niveles académicos, años y ciclos, pensum, materias, familias de materias, requisitos y disponibilidad de carreras por ciclo.
- **Oferta de cursos**: cursos ofertados, horarios y docentes asignados.
- **Registro académico**: estudiantes, inscripción a carrera, a ciclo y a cursos, y rendimiento por ciclo. Incluye un registro "en cascada" que crea en una sola transacción el estudiante, su inscripción a carrera, su inscripción al ciclo y su registro de rendimiento.
- **Evaluaciones**: planes de evaluación, componentes, instrumentos, tipos de instrumento, validaciones y notas de estudiantes.
- **Servicio social**: proyectos de servicio social y su relación con las carreras.
- **Documentos**: categorías de documentos, documentos requeridos y documentos por estudiante, con carga de archivos e imágenes a Cloudinary.
- **Recursos humanos**: personas, tipos de persona, empleados y roles de empleado.
- **Seguridad y administración**: usuarios, roles y permisos del sistema, categorías de permisos, preguntas de seguridad, generadores de códigos, notificaciones y bitácora de auditoría de datos.
- **Paginación** en la mayoría de los listados (`page` y `size`).

## Tecnologías

| Área | Tecnología |
|---|---|
| Lenguaje | Java 17 |
| Framework | Spring Boot 3.5 (Web, Data JPA, Validation, Security, Mail) |
| Base de datos | Oracle Database (driver `ojdbc11`) |
| Autenticación | JWT (`jjwt` 0.11.5) y Spring Security sin sesión |
| Contraseñas | Argon2 (`argon2-jvm`) |
| Archivos | Cloudinary |
| Correo | SMTP con Spring Mail |
| Utilidades | Lombok |
| Build | Maven (con Maven Wrapper), empaquetado como `.war` |
| Despliegue | Heroku (`Procfile`) |

## Estructura del proyecto

```
src/main/java/ptc2025/backend/
├── BackendApplication.java     # Punto de entrada
├── Config/                     # Seguridad, CORS, Argon2, Cloudinary
├── Controller/                 # Controladores REST (un paquete por módulo)
├── Entities/                   # Entidades JPA
├── Models/
│   ├── ApiResponse/            # Formato estándar de respuesta
│   └── DTO/                    # Objetos de transferencia de datos
├── Respositories/              # Repositorios Spring Data JPA
├── Services/                   # Lógica de negocio
├── Exceptions/                 # Excepciones personalizadas
└── Utils/                      # JWT, filtro de cookie, correo, generador de contraseñas
src/main/resources/
└── application.properties      # Configuración (lee variables de entorno)
```

Cada módulo sigue el mismo patrón: **Controller → Service → Repository → Entity**, con DTOs para la entrada y salida de datos.

## Requisitos previos

- JDK 17
- Una base de datos Oracle con el esquema del proyecto ya creado (la aplicación no genera las tablas automáticamente)
- Una cuenta SMTP para el envío de correos
- Una o dos cuentas de Cloudinary (una para imágenes y otra para documentos)

## Variables de entorno

La aplicación toma toda su configuración sensible de variables de entorno. No incluyas valores reales en el repositorio.

| Variable | Uso |
|---|---|
| `DB_URL` | URL JDBC de la base de datos Oracle |
| `DB_USERNAME` | Usuario de la base de datos |
| `DB_PASSWORD` | Contraseña de la base de datos |
| `DB_DRIVER` | Clase del driver JDBC |
| `SECRET_KEY_JWT` | Clave para firmar los tokens JWT |
| `SECURITY_JWT_ISSUER` | Emisor de los tokens |
| `JWT_EXPIRATION` | Tiempo de expiración del token, en milisegundos |
| `SPRING_MAIL_HOST` | Servidor SMTP |
| `SPRING_MAIL_PORT` | Puerto SMTP |
| `SPRING_MAIL_USERNAME` | Usuario SMTP |
| `SPRING_MAIL_PASSWORD` | Contraseña SMTP |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary para imágenes |
| `CLOUDINARY_API_KEY` | Cloudinary para imágenes |
| `CLOUDINARY_API_SECRET` | Cloudinary para imágenes |
| `CLOUDINARY_CLOUD_NAME_2` | Cloudinary para documentos |
| `CLOUDINARY_API_KEY_2` | Cloudinary para documentos |
| `CLOUDINARY_API_SECRET_2` | Cloudinary para documentos |
| `PORT` | Puerto del servidor (opcional; Heroku lo define solo) |
| `IS_LOCAL` | Opcional. En desarrollo local permite usar la cookie sin HTTPS |

## Instalación y ejecución

1. Clona el repositorio:

   ```bash
   git clone https://github.com/Julio-Perez32/BackEnd-PTC.git
   cd BackEnd-PTC
   ```

2. Define las variables de entorno de la tabla anterior en tu sistema o en tu IDE.

3. Ejecuta en modo desarrollo:

   ```bash
   ./mvnw spring-boot:run
   ```

   En Windows:

   ```bash
   mvnw.cmd spring-boot:run
   ```

4. Para generar el paquete de producción:

   ```bash
   ./mvnw clean package
   java -jar target/backend-0.0.1-SNAPSHOT.war
   ```

Por defecto la API queda disponible en `http://localhost:8080`.

## Autenticación

| Método | Ruta | Descripción |
|---|---|---|
| POST | `/api/Auth/login` | Recibe `email` y `contrasena`. Devuelve el token y crea la cookie `authToken` |
| POST | `/api/Auth/logout` | Elimina la cookie de sesión |
| GET | `/api/Auth/me` | Datos del usuario autenticado |

Todas las demás rutas requieren un token válido, enviado como cookie `authToken` o como encabezado `Authorization: Bearer <token>`.

## Endpoints principales

Casi todos los módulos exponen las mismas operaciones: listar, listar paginado, crear, actualizar (`/{id}`) y eliminar (`/{id}`). La tabla resume las rutas base:

| Módulo | Ruta base |
|---|---|
| Universidades | `/api/University` |
| Facultades | `/api/Faculties` |
| Decanos | `/api/FacultyDeans` |
| Localidades | `/api/Locality` |
| Localidades por facultad | `/api/FacultyLocalities` |
| Correlativos de facultad | `/api/FacultyCorrelative` |
| Departamentos | `/api/Departments` |
| Carreras | `/api/Careers` |
| Tipos de grado | `/api/DegreeTypes` |
| Modalidades | `/api/Modalities` |
| Niveles académicos | `/api/AcademicLevels` |
| Años académicos | `/api/AcademicYear` |
| Tipos de ciclo | `/api/CycleTypes` |
| Ciclos por año | `/api/YearCycles` |
| Disponibilidad de carrera por ciclo | `/api/CareerCycleAvailability` |
| Pensum | `/api/Pensum` |
| Materias del pensum | `/api/PensumSubjects` |
| Definición de materias | `/api/SubjectDefinitions` |
| Familias de materias | `/api/SubjectFamilies` |
| Docentes por materia | `/api/SubjectTeachers` |
| Requisitos | `/api/Requirements` |
| Condiciones de requisito | `/api/RequirementConditions` |
| Cursos ofertados | `/api/CourseOfferings` |
| Horarios de cursos | `/api/courseOfferingSchedules` |
| Docentes por curso | `/api/CourseOfferingsTeachers` |
| Estudiantes | `/api/Students` |
| Inscripción a carrera | `/api/StudentCareerEnrollments` |
| Inscripción a ciclo | `/api/StudentCycleEnrollments` |
| Inscripción a cursos | `/api/CourseEnrollments` |
| Rendimiento por ciclo | `/api/CyclicStudentPerformance` |
| Planes de evaluación | `/api/EvaluationPlans` |
| Componentes del plan | `/api/EvaluationPlanComponents` |
| Instrumentos de evaluación | `/api/EvaluationInstrument` |
| Tipos de instrumento | `/api/InstrumentType` |
| Validación de evaluaciones | `/api/EvaluationValidation` |
| Notas de estudiantes | `/api/StudentEvaluations` |
| Servicio social | `/api/SocialService` |
| Servicio social por carrera | `/api/CareerSocialServiceProjects` |
| Categorías de documentos | `/api/documentCategories` |
| Documentos | `/api/Documents` |
| Documentos de estudiantes | `/api/StudentsDocuements` |
| Carga de archivos | `/api/Files` |
| Personas | `/api/People` |
| Tipos de persona | `/api/TypesPerson` |
| Empleados | `/api/Employees` |
| Roles de empleado | `/api/employeeRoles` |
| Usuarios | `/api/Users` |
| Roles del sistema | `/api/SystemRol` |
| Permisos del sistema | `/api/systemPermissions` |
| Categorías de permisos | `/api/PermissionCategories` |
| Permisos por rol | `/api/RolePermissions` |
| Preguntas de seguridad | `/api/SecurityQuestions` |
| Respuestas de seguridad | `/securityAnswers` |
| Notificaciones | `/api/Notifications` |
| Tipos de evento | `/api/EventTypes` |
| Tipos de entidad | `/api/EntityType` |
| Bitácora de auditoría | `/api/DataAuditLog` |
| Generadores de código | `/api/CodeGenerators` |
| Tokens de código | `/api/CodeToken` |

Ejemplos de rutas concretas:

```
GET    /api/Careers/getCareers
GET    /api/Careers/getCareersPaginated?page=0&size=10
POST   /api/Careers/insertCareer
PUT    /api/Careers/updateCareer/{id}
DELETE /api/Careers/deleteCareer/{id}

POST   /api/Students/insertIntoCascade     # registro de estudiante en cascada
POST   /api/Files/uploadImage              # carga de imagen a Cloudinary
POST   /api/Files/uploadDocument           # carga de documento a Cloudinary
```

## Roles y permisos

| Rol | Acceso general |
|---|---|
| Administrador | Acceso completo a todos los módulos |
| Registro académico | Planificación académica, oferta de cursos, inscripciones, evaluaciones y documentos |
| Recursos Humanos | Empleados y registro de estudiantes |
| Docente | Cursos ofertados, planes de evaluación y rendimiento de estudiantes |
| Estudiante | Consulta de pensum, planes de evaluación e información académica |

Las reglas exactas por ruta y método están en `Config/Security/SecurityConfig.java`.

## Frontend

La interfaz web del proyecto (Sapientiae Web) consume esta API y está en el repositorio [frontEndPTC](https://github.com/Julio-Perez32/frontEndPTC). La configuración de CORS ya admite la versión desplegada en Vercel, `localhost` para desarrollo y clientes móviles con Capacitor.

## Autores

Proyecto desarrollado en equipo como Proyecto Técnico Científico 2025.

- **Julio Josué Pérez Rodríguez** ([@Julio-Perez32](https://github.com/Julio-Perez32))
- **Ivanya Nolazco Cabrera**
- Demás colaboradores: ver la pestaña de [contribuidores](https://github.com/Julio-Perez32/BackEnd-PTC/graphs/contributors) del repositorio.
