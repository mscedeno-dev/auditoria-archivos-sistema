# Sistema de Auditoría de Archivos

**Asignatura:** Herramientas informáticas para el despliegue de diagramas (TG-DS-PAIT-03-3)
**Ciclo:** Tercero — Tecnología en Desarrollo de Software
**Autor:** Marcelo Cedeño
**Tecnología:** Spring Boot + PostgreSQL

## Descripción general del proyecto

El auditor recibe constantemente los archivos de sus clientes a través de diferentes medios, lo que dificulta identificar qué documentos hacen falta o a qué cliente pertenece cada uno. Esto provoca que los clientes reenvíen archivos que ya habían entregado o, por el contrario, no envíen los que aún faltan. Con este sistema se busca automatizar el flujo de recepción de archivos: el auditor crea el checklist de documentos requeridos para cada cliente, y el cliente visualiza de forma práctica cuáles debe subir al sistema, el cual los organiza automáticamente. Además, cada documento queda registrado con los datos de quién lo subió, cuándo y desde qué dispositivo, garantizando trazabilidad. El sistema maneja tres roles mediante control de acceso basado en roles (RBAC): Administrador (gestiona usuarios, roles y el funcionamiento general del sistema), Auditor (define los requerimientos documentales de cada cliente) y Cliente (sube y da seguimiento a sus propios archivos). De esta manera se logra un mayor orden, eliminando la pérdida y repetición de archivos.

## Objetivo final

Diseñar un sistema de organización automática de archivos que evite la desorganización y pérdida de documentos de los clientes durante el proceso de asesoría, mediante la recepción de archivos dentro del propio sistema y un checklist que permita visualizar qué documentos están completos y cuáles faltan.

## Requerimientos

### Funcionales

| # | Requerimiento |
|---|---|
| RF01 | El sistema debe permitir el control de acceso basado en roles (RBAC): Usuario, Rol, Permiso, Usuario-Rol, Rol-Permiso. |
| RF02 | El sistema debe gestionar tres roles: Administrador, Auditor y Cliente, cada uno con permisos distintos. |
| RF03 | El Auditor debe poder crear y configurar un checklist personalizado de documentos requeridos para cada Cliente. |
| RF04 | El Cliente debe poder visualizar su checklist, viendo qué documentos ha entregado y cuáles le faltan. |
| RF05 | El Cliente debe poder subir sus propios documentos directamente al sistema. |
| RF06 | El sistema debe organizar automáticamente cada documento subido, asociándolo al cliente y al ítem del checklist correspondiente. |
| RF07 | El sistema debe registrar, por cada documento, quién lo subió, cuándo y desde qué dispositivo (trazabilidad/auditoría). |
| RF08 | Cada documento debe tener sus propios datos de registro y debe indicarse su tipo de documento. |
| RF09 | El Administrador debe poder gestionar usuarios y roles del sistema. |

### No funcionales

| # | Requerimiento |
|---|---|
| RNF01 | El sistema debe usar PostgreSQL como motor de base de datos relacional. |
| RNF02 | El sistema debe implementar autenticación basada en JWT (JSON Web Tokens). |
| RNF03 | Las contraseñas de los usuarios deben almacenarse cifradas mediante BCrypt. |
| RNF04 | La autorización por rol debe aplicarse a nivel de endpoint usando Spring Security. |

## Modelo de base de datos

Decisiones de diseño:
- `Cliente` es una tabla aparte (relación 1 a 1 con `Usuario`) para datos como cédula/RUC/teléfono, visibles para Auditor y Admin.
- `ChecklistItem.nombre_documento` es texto libre: el Auditor lo escribe libremente, apoyado por un catálogo `TipoDocumento` que funciona solo como sugerencia (no es obligatorio).
- La relación `ChecklistItem`–`Documento` es 1 a 1 activa: no se guarda historial. Para corregir un archivo, se borra el anterior antes de subir el nuevo.
- Los archivos se almacenan como `bytea` directamente en PostgreSQL (no en disco ni almacenamiento externo), para mantener integridad total entre el registro y el archivo, y evitar pérdida de archivos si el hosting de despliegue no ofrece disco persistente.

```
Usuario (id, nombre, email, password_hash, activo, fecha_creacion)
Rol (id, nombre)                      -- ADMIN, AUDITOR, CLIENTE
Permiso (id, nombre)
Usuario_Rol (usuario_id FK, rol_id FK)
Rol_Permiso (rol_id FK, permiso_id FK)

Cliente (id, usuario_id FK unique, cedula, ruc, telefono, direccion)

TipoDocumento (id, nombre)             -- catálogo de sugerencias, no obligatorio

ChecklistItem (id, cliente_id FK, nombre_documento, estado [PENDIENTE/ENTREGADO])

Documento (id, checklist_item_id FK unique, nombre_archivo, contenido [bytea],
           usuario_subio_id FK -> Usuario, fecha_subida, dispositivo, ip_origen)
```

**Relaciones clave:**
- `Usuario` 1—N `Usuario_Rol` N—1 `Rol` (muchos a muchos)
- `Rol` 1—N `Rol_Permiso` N—1 `Permiso` (muchos a muchos)
- `Usuario` 1—1 `Cliente` (solo para quienes tienen rol CLIENTE)
- `Cliente` 1—N `ChecklistItem`
- `ChecklistItem` 1—1 `Documento` (opcional: puede no tener documento aún = PENDIENTE)

## Arquitectura a usar

El sistema se construirá bajo una **arquitectura en capas (layered architecture)**, que separa las responsabilidades en cuatro niveles: una capa de **Presentación (Controllers)**, encargada de recibir y responder las peticiones HTTP; una capa de **Negocio (Services)**, donde se aplican las reglas del sistema (gestión del checklist, organización automática de documentos, trazabilidad de subida); una capa de **Acceso a Datos (Repositories)**, responsable de la comunicación con PostgreSQL mediante Spring Data JPA; y las **Entidades (Entities)**, que representan las tablas del modelo de datos. Además, se incorporan los paquetes transversales de seguridad (autenticación JWT y autorización por rol con Spring Security), DTOs (para exponer solo los datos necesarios por la API) y manejo centralizado de excepciones. Esta organización garantiza la separación de responsabilidades, facilita el mantenimiento y permite aislar los cambios de una capa sin afectar a las demás.

```
com.auditoria.sistema
├── controller      (DocumentoController, ChecklistController, ClienteController, AuthController...)
├── service         (DocumentoService, ChecklistService, ClienteService...)
├── repository      (DocumentoRepository, ChecklistItemRepository, ClienteRepository, UsuarioRepository...)
├── entity          (Usuario, Rol, Permiso, Cliente, ChecklistItem, Documento, TipoDocumento)
├── dto             (DocumentoRequest, DocumentoResponse, ChecklistItemResponse...)
├── security        (config de Spring Security, filtro JWT, @PreAuthorize por rol)
└── exception       (manejo centralizado de errores)
```

## Declaración de uso de Inteligencia Artificial

**Herramienta utilizada:** Claude Code (modelo Claude Sonnet 5, Anthropic).

**Alcance de utilización:** Se usó como guía conversacional durante la fase de análisis y diseño del proyecto — identificación del problema, definición de requerimientos, diseño del modelo de datos y elección de la arquitectura. En cada punto de decisión (modelo de roles, relación entre checklist y documento, forma de almacenar los archivos, estilo de arquitectura) la IA planteó opciones con sus ventajas y desventajas; el autor fue quien decidió y confirmó cada una antes de continuar. No se usó para generar el documento final de forma directa ni para producir código sin participación del autor.

El registro detallado del proceso de consultas (prompts, objetivo de cada uno, información obtenida y cómo cada consulta llevó a la siguiente) está en [`TRAZABILIDAD-IA.md`](./TRAZABILIDAD-IA.md).
