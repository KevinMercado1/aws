# Conexión de Backend en EC2 a PostgreSQL en AWS RDS

## Resumen de la arquitectura y pruebas

- **Instancia RDS:** `db-kevin` (`db.t3.micro`, PostgreSQL, región `us-east-2`), base de datos `db_kevin` con usuario `postgres`.
- **Backend en EC2:** Servicio `backend-login` ejecutándose con Docker Compose en Ubuntu (`puerto 3000`), conectado a RDS con cifrado SSL (`TLSv1.3`).
- **Verificación:** Pruebas de salud (`/api/health`), autenticación (`/api/auth/login` con JWT), consulta de eventos (`/api/auth/logins` y tabla `login_events` en `psql`) y persistencia tras recrear contenedores (`docker compose down` / `docker compose up -d`).

---

## Evidencias

### 1. Base de datos en estado Disponible

![Base de datos disponible](evidencias/DB-Disponible.png)

### 2. Regla de entrada del grupo de seguridad de RDS

![Reglas de seguridad](evidencias/Reglas%20de%20Seguridad.png)

### 3. Conexión y SSL desde la EC2 (`\conninfo`)

![Conexión con SSL desde la EC2](evidencias/Captura%20de%20%5Cconninfo%20desde%20la%20EC2.png)

### 4. Registro creado desde la API y consultado con `psql`

![Registro en login_events](evidencias/Captura%20de%20registro.png)

---

## Preguntas de reflexión

### 1. ¿Por qué la base de datos no tiene acceso público? ¿Quién puede conectarse a ella?

Deshabilitar el acceso público reduce drásticamente la superficie de ataque: la base de datos no queda expuesta a escaneos, intentos de fuerza bruta ni conexiones directas desde internet o desde equipos externos. En esta arquitectura, el acceso a través del puerto `5432` está restringido mediante grupos de seguridad (`rds-ec2-...`) únicamente a los recursos asociados a la instancia EC2 donde corre el backend.

### 2. ¿Qué diferencia hay entre tener PostgreSQL en un contenedor y tenerlo en RDS?

Tener PostgreSQL en un contenedor implica administrar tú mismo el ciclo de vida del servicio, el almacenamiento (usando volúmenes para evitar pérdida de datos al recrear el contenedor), las actualizaciones del motor y los respaldos. En cambio, **Amazon RDS** es un servicio de base de datos administrado que separa la persistencia del ciclo de vida del contenedor de aplicación y automatiza tareas operativas como aprovisionamiento, respaldos automáticos, parches y monitoreo del motor.

### 3. Según el modelo de responsabilidad compartida, ¿qué hace AWS por ti en RDS que en EC2 tendrías que hacer tú?

En **EC2**, tú administras el sistema operativo invitado, la instalación/configuración del motor PostgreSQL, los parches de seguridad del SO y de la base de datos, los respaldos y la recuperación ante fallos a nivel de instancia. En **RDS**, AWS se encarga de la infraestructura física y de red, además de automatizar la gestión del motor de base de datos: instalación/actualización del motor, respaldos automáticos, instantáneas, reemplazo/recuperación de la instancia ante fallos y métricas de supervisión de la base de datos (mientras que tú sigues siendo responsable de la seguridad a nivel de aplicación, accesos/credenciales, esquema, datos y configuración de reglas de red).

### 4. ¿Por qué la contraseña va en el `.env` del servidor y no en el código?

Guardar secretos en el código fuente (especialmente si se sube a un repositorio) expone las credenciales a cualquiera con acceso al código o al historial de commits, y obliga a recompilar o redesplegar el código cada vez que se rota una clave. Colocar variables como `DB_PASSWORD` o `JWT_SECRET` en un archivo `.env` en el servidor (excluido del control de versiones mediante `.gitignore`) separa la configuración del código y permite cambiar credenciales o entornos (desarrollo, pruebas, producción) sin modificar la aplicación.

### 5. ¿Por qué RDS exige SSL aunque la base de datos no sea pública?

Aunque la base de datos no sea accesible desde internet público, el tráfico entre la EC2 y RDS viaja por red y exige defensa en profundidad: cifrar en tránsito con SSL/TLS protege credenciales, consultas y datos sensibles frente a escuchas pasivas (sniffing) o interceptación dentro de la red y garantiza la autenticidad del endpoint. Además, los motores administrados en RDS aplican políticas de cifrado en tránsito por seguridad y cumplimiento, evitando conexiones en texto plano.
