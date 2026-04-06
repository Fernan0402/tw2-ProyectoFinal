# Bitácora de decisiones (IA) — Sistema de Gestión de Tareas Multilingüe

## Análisis de la base de datos existente (`db_ef(1).sql`)

- **`users`**: Estructura adecuada para identidad; el campo `language` (por defecto `es`) permite persistir la preferencia de interfaz, alineado con inclusión lingüística.
- **Ausencia de `tasks`**: El volcado no incluía tablas de tareas; se añadió `config/schema_multilingual_tasks.sql` para crear `tasks` y `tasks_translations`.
- **`tasks_translations` y CakePHP 5**: Se adoptó el modelo **shadow** del `TranslateBehavior`: la clave primaria compuesta es `(id, locale)` donde `id` coincide con `tasks.id`. No se usa `task_id`; un esquema con `task_id` e `id` autoincremental separado **no** coincide con la estrategia por defecto del framework y rompería guardados y joins.
- **`pagos`**: Aparece en el `CREATE` pero sin índices ni `AUTO_INCREMENT` en el fragmento analizado; queda como tabla huérfana/incompleta respecto al resto del volcado. No forma parte del alcance del sistema de tareas; conviene completarla o eliminarla en una futura limpieza de esquema.
- **`regiones_estados`**: Módulo ajeno al enunciado de tareas; se mantiene sin cambios funcionales.

## Rutas y seguridad

- **Corrección `/` → `login`**: La ruta apuntaba a la acción inexistente `users`, lo que impedía la entrada al sistema desde la raíz.
- **Perfil y usuarios**: Tras el login, el listado global de usuarios se redirige a **tareas**; `view`/`edit`/`delete` quedan acotados al **propio** `id` de sesión (excepto el flujo público de `register`). Esto reduce riesgos de privacidad y refuerza un enfoque centrado en el propio aprendizaje y la autonomía del usuario (coherente con lo socioformativo).

## Internacionalización (i18n)

- **Locale por defecto `es_ES`** en `config/app.php`: El proyecto y los datos de ejemplo están en español; el inglés se ofrece como segunda lengua vía `en_US` y traducciones en `resources/locales/en_US/default.po`.
- **`App::beforeFilter`**: Tras autenticar, se llama a `I18n::setLocale()` según `users.language` (`es` → `es_ES`, `en` → `en_US`). Así la preferencia **no depende solo del navegador** y queda alineada con datos persistidos (requisito explícito).
- **Cambio rápido en barra de navegación**: `UsersController::changeLanguage` actualiza BD y sesión (`syncIdentityLocale`) para feedback inmediato sin pasar obligatoriamente por el formulario de perfil.

## Tareas multilingües

- **Campos base en español** en `tasks` (`defaultLocale` del behavior = `es_ES`); **inglés** opcional en `tasks_translations` para `en_US`.
- **Búsqueda y filtros**: Parámetros GET `q` y `status` sobre el conjunto de tareas del usuario; las **etiquetas** de estado y la UI usan `__()` para que el mismo filtro se entienda en el idioma activo.

## Refactorización sugerida (ventaja competitiva)

- **Migraciones Phinx** en lugar de solo SQL suelto: versionar el esquema en el repositorio y aplicar cambios reproducibles en cualquier entorno (CI, compañeros, producción). Ventaja: despliegues auditables y menos errores al importar dumps a mano.
- **Roles (admin / estudiante)** si en el futuro se requiere que un docente vea a todos los usuarios: separar políticas con `Authorization` plugin o políticas explícitas en controladores, sin reabrir el listado global a todos los perfiles.

## Cómo aplicar el esquema de tareas en MariaDB

Ejecutar el script contra la base `db_ef` (desde phpMyAdmin o cliente SQL):

`config/schema_multilingual_tasks.sql`

---

*Documento generado como apoyo al trabajo por fases; actualizar cuando cambien requisitos o esquema.*
