# EVIDENCE — turnero-backend

Evidencia técnica extraída por inspección remota (GitHub API) sin clonado local del repositorio.

## Archivos y artefactos clave
- `bin/pom.xml` — Manifiesto Maven: dependencias y stack backend.
- `pom.xml` — Manifiesto Maven: dependencias y stack backend.
- `src/main/java/com/sistema/examenes/controladores/AuthenticationController.java` — Controlador: endpoints/capa de entrada.
- `src/main/java/com/sistema/examenes/controladores/AdminController.java` — Controlador: endpoints/capa de entrada.
- `src/main/java/com/sistema/examenes/controladores/MPController.java` — Controlador: endpoints/capa de entrada.
- `src/main/java/com/sistema/examenes/controladores/PublicController.java` — Controlador: endpoints/capa de entrada.
- `src/main/java/com/sistema/examenes/controladores/ReservaController.java` — Controlador: endpoints/capa de entrada.
- `src/main/java/com/sistema/examenes/controladores/UserController.java` — Controlador: endpoints/capa de entrada.
- `src/main/java/com/sistema/examenes/controladores/UsuarioController.java` — Controlador: endpoints/capa de entrada.
- `src/main/java/com/sistema/examenes/dynamicDB/MPWebController.java` — Controlador: endpoints/capa de entrada.
- `src/main/java/com/sistema/examenes/dynamicDB/MercadoPagoSandboxRestController.java` — Controlador: endpoints/capa de entrada.
- `src/main/java/com/sistema/examenes/dynamicDB/PreferenceService.java` — Servicio: lógica de negocio.
- `src/main/java/com/sistema/examenes/repositorios/RolRepository.java` — Repositorio: acceso a datos.
- `src/main/java/com/sistema/examenes/repositorios/UsuarioRepository.java` — Repositorio: acceso a datos.
- `src/main/java/com/sistema/examenes/servicios/UsuarioService.java` — Servicio: lógica de negocio.
- `src/main/java/com/sistema/examenes/repositorios/mios/AsignacionRecursoTipoTurnoRepository.java` — Repositorio: acceso a datos.
- `src/main/java/com/sistema/examenes/repositorios/mios/ComentarioRepository.java` — Repositorio: acceso a datos.
- `src/main/java/com/sistema/examenes/repositorios/mios/EstadoRepository.java` — Repositorio: acceso a datos.
- `src/main/java/com/sistema/examenes/repositorios/mios/HorarioRepository.java` — Repositorio: acceso a datos.
- `src/main/java/com/sistema/examenes/repositorios/mios/PlanRepository.java` — Repositorio: acceso a datos.
- `src/main/java/com/sistema/examenes/repositorios/mios/RecursoRepository.java` — Repositorio: acceso a datos.
- `src/main/java/com/sistema/examenes/repositorios/mios/ReservaRepository.java` — Repositorio: acceso a datos.
- `src/main/java/com/sistema/examenes/repositorios/mios/ReservanteRepository.java` — Repositorio: acceso a datos.
- `src/main/java/com/sistema/examenes/repositorios/mios/TipoPlanRepository.java` — Repositorio: acceso a datos.
- `src/main/java/com/sistema/examenes/repositorios/mios/TipoTurnoRepository.java` — Repositorio: acceso a datos.

## Endpoints REST detectados (muestra)
- `GET /actual-usuario` -> `obtenerUsuarioActual` (src/main/java/com/sistema/examenes/controladores/AuthenticationController.java)
- `GET /api/v1/admin/reservas` -> `listarReservas` (src/main/java/com/sistema/examenes/controladores/AdminController.java)
- `GET /api/v1/admin/clientes` -> `getClientes` (src/main/java/com/sistema/examenes/controladores/AdminController.java)
- `POST /api/v1/admin/recursos` -> `guardarRecurso` (src/main/java/com/sistema/examenes/controladores/AdminController.java)
- `POST /api/v1/admin/recursos-edit` -> `editarDatosRecurso` (src/main/java/com/sistema/examenes/controladores/AdminController.java)
- `POST /api/v1/admin/horarios` -> `guardarHorario` (src/main/java/com/sistema/examenes/controladores/AdminController.java)
- `POST /api/v1/admin/tipos-de-turno` -> `guardarTipoDeTurno` (src/main/java/com/sistema/examenes/controladores/AdminController.java)
- `POST /api/v1/admin/asignar-recurso-a-tipo-turno` -> `guardarTipoDeTurno` (src/main/java/com/sistema/examenes/controladores/AdminController.java)
- `POST /api/v1/admin/datos-asignacion` -> `setDatosAsignacion` (src/main/java/com/sistema/examenes/controladores/AdminController.java)
- `POST /api/v1/admin/recursos/{id}/eliminado` -> `habilitarRecurso` (src/main/java/com/sistema/examenes/controladores/AdminController.java)
- `POST /api/v1/admin/tipos-de-turno/{id}/eliminado` -> `habilitarTipoTurno` (src/main/java/com/sistema/examenes/controladores/AdminController.java)
- `POST /api/v1/admin/horarios-asignacion/{id}` -> `setHorariosAsignacion` (src/main/java/com/sistema/examenes/controladores/AdminController.java)
- `POST /api/v1/admin/registrar-feriado/{fecha}` -> `registrarFeriado` (src/main/java/com/sistema/examenes/controladores/AdminController.java)
- `POST /api/v1/admin/datos-asignacion` -> `datosAsignacion` (src/main/java/com/sistema/examenes/controladores/AdminController.java)
- `GET /api/v1/public/payment` -> `cobrar` (src/main/java/com/sistema/examenes/controladores/MPController.java)
- `GET /api/v1/public/comentarios` -> `listarComentarios` (src/main/java/com/sistema/examenes/controladores/PublicController.java)
- `GET /api/v1/public/recursos` -> `listarRecursos` (src/main/java/com/sistema/examenes/controladores/PublicController.java)
- `GET /api/v1/public/tipos-de-turno` -> `listarTiposDeTurno` (src/main/java/com/sistema/examenes/controladores/PublicController.java)
- `GET /api/v1/public/recursos/tipo-turno-{id}` -> `listarRecursosPorTipoTurno` (src/main/java/com/sistema/examenes/controladores/PublicController.java)
- `GET /api/v1/public/tipos-de-turno/recurso-{id}` -> `listarTiposDeTurnoPorRecurso` (src/main/java/com/sistema/examenes/controladores/PublicController.java)
- `GET /api/v1/publicasignaciones` -> `listarAsignaciones` (src/main/java/com/sistema/examenes/controladores/PublicController.java)
- `GET /api/v1/publichorarios-asignacion/{id}` -> `verAsignacion` (src/main/java/com/sistema/examenes/controladores/PublicController.java)
- `GET /api/v1/publichorarios-asignacion/{id}/{fecha}` -> `verAsignacion` (src/main/java/com/sistema/examenes/controladores/PublicController.java)
- `GET /api/v1/publichorarios-disponibles-asignacion/{idAsig}/{fecha}` -> `horarioDisponiblesParaAsignacion` (src/main/java/com/sistema/examenes/controladores/PublicController.java)
- `GET /api/v1/public/estados` -> `getEstados` (src/main/java/com/sistema/examenes/controladores/PublicController.java)
- `POST /api/v1/public/comentarios` -> `registrarComentario` (src/main/java/com/sistema/examenes/controladores/PublicController.java)
- `POST /api/v1/public/reserva` -> `guardarReserva` (src/main/java/com/sistema/examenes/controladores/PublicController.java)
- `POST /api/v1/public/reserva/{id}/cambiar-estado` -> `cambiarEstadoReserva` (src/main/java/com/sistema/examenes/controladores/PublicController.java)
- `GET /api/v1//reservas` -> `listarReservas` (src/main/java/com/sistema/examenes/controladores/ReservaController.java)
- `POST /api/v1//reservas` -> `guardarReserva` (src/main/java/com/sistema/examenes/controladores/ReservaController.java)
- `GET /usuarios/{username}` -> `obtenerUsuario` (src/main/java/com/sistema/examenes/controladores/UsuarioController.java)
- `POST /usuarios/` -> `guardarUsuario` (src/main/java/com/sistema/examenes/controladores/UsuarioController.java)
- `POST /usuarios/editar` -> `editarUsuario` (src/main/java/com/sistema/examenes/controladores/UsuarioController.java)
- `DELETE /usuarios/{usuarioId}` -> `eliminarUsuario` (src/main/java/com/sistema/examenes/controladores/UsuarioController.java)
- `GET /mp/generic` -> `success` (src/main/java/com/sistema/examenes/dynamicDB/MPWebController.java)
- `GET /mp/createAndRedirect/{id}` -> `createAndRedirect` (src/main/java/com/sistema/examenes/dynamicDB/MercadoPagoSandboxRestController.java)
- `GET /mp/success` -> `success` (src/main/java/com/sistema/examenes/dynamicDB/MercadoPagoSandboxRestController.java)
- `GET /mp/failure` -> `failure` (src/main/java/com/sistema/examenes/dynamicDB/MercadoPagoSandboxRestController.java)
- `POST /mp/create` -> `createPreference` (src/main/java/com/sistema/examenes/dynamicDB/MercadoPagoSandboxRestController.java)

## Entidades JPA detectadas
- `Configuracion` (src/main/java/com/sistema/examenes/modelo/mios/Configuracion.java)
- `AsignacionRecursoTipoTurno` (src/main/java/com/sistema/examenes/modelo/mios/AsignacionRecursoTipoTurno.java)
- `CambioEstado` (src/main/java/com/sistema/examenes/modelo/mios/CambioEstado.java)
- `Comentario` (src/main/java/com/sistema/examenes/modelo/mios/Comentario.java)
- `Horario` (src/main/java/com/sistema/examenes/modelo/mios/Horario.java)
- `Plan` (src/main/java/com/sistema/examenes/modelo/mios/Plan.java)
- `Recurso` (src/main/java/com/sistema/examenes/modelo/mios/Recurso.java)
- `Reserva` (src/main/java/com/sistema/examenes/modelo/mios/Reserva.java)
- `Reservante` (src/main/java/com/sistema/examenes/modelo/mios/Reservante.java)
- `TipoPlan` (src/main/java/com/sistema/examenes/modelo/mios/TipoPlan.java)
- `TipoTurno` (src/main/java/com/sistema/examenes/modelo/mios/TipoTurno.java)
- `Rol` (src/main/java/com/sistema/examenes/modelo/usuario/Rol.java)
- `Usuario` (src/main/java/com/sistema/examenes/modelo/usuario/Usuario.java)
- `Estado` (src/main/java/com/sistema/examenes/modelo/mios/state/Estado.java)

## Señales técnicas (búsqueda en código)
- **Seguridad/JWT:**
  - `bin/pom.xml:51` — `<!-- https://mvnrepository.com/artifact/io.jsonwebtoken/jjwt -->`
  - `bin/pom.xml:54` — `<artifactId>jjwt</artifactId>`
  - `pom.xml:53` — `<!-- https://mvnrepository.com/artifact/io.jsonwebtoken/jjwt -->`
  - `pom.xml:56` — `<artifactId>jjwt</artifactId>`
  - `src/main/java/com/sistema/examenes/controladores/AuthenticationController.java:20` — `import com.sistema.examenes.configuraciones.JwtUtils;`
- **Persistencia/DB:**
  - `src/main/java/com/sistema/examenes/controladores/AdminController.java:20` — `import org.hibernate.Hibernate;`
  - `src/main/java/com/sistema/examenes/controladores/AdminController.java:588` — `Hibernate.initialize(h);`
  - `src/main/java/com/sistema/examenes/controladores/AdminController.java:607` — `Hibernate.initialize(asignacion.getHorarios());`
  - `src/main/java/com/sistema/examenes/repositorios/RolRepository.java:3` — `import org.springframework.data.jpa.repository.JpaRepository;`
  - `src/main/java/com/sistema/examenes/repositorios/RolRepository.java:7` — `public interface RolRepository extends JpaRepository<Rol,Long> {`
- **Integraciones:**
  - `pom.xml:69` — `<groupId>com.mercadopago</groupId>`
  - `pom.xml:90` — `<groupId>com.mercadopago</groupId>`
  - `src/main/java/com/sistema/examenes/controladores/MPController.java:14` — `import com.mercadopago.MercadoPagoConfig;`
  - `src/main/java/com/sistema/examenes/controladores/MPController.java:15` — `import com.mercadopago.client.preference.PreferenceClient;`
  - `src/main/java/com/sistema/examenes/controladores/MPController.java:16` — `import com.mercadopago.client.preference.PreferenceItemRequest;`

## Nota de trazabilidad
Las conclusiones del TECHNICAL_PROFILE se basan en los archivos listados arriba y en la metadata de GitHub (commits, lenguajes, árbol). No se ejecutó el proyecto ni se realizaron pruebas en runtime.
