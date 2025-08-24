# Sistema de Gestión de Inventario - Proyectos Vinculados

Este repositorio contiene el frontend original del Sistema de Gestión de Inventario y el backend vinculado, manteniendo ambos proyectos en su estructura original sin modificaciones.

## 📋 Descripción

El sistema permite:
- **Gestión de usuarios** con diferentes roles (Admin, Empleado)
- **Control de inventario** con productos y stock
- **Registro de ventas y compras**
- **Gestión de proveedores y clientes**
- **Informes y reportes**

## 🏗️ Estructura del Proyecto

```
Inventario-Frontend-final-J-y-O--main/
├── css/                     # Estilos del frontend
├── js/                      # JavaScript del frontend
├── index.html               # Página de login (original)
├── admin.html               # Panel de administrador (original)
├── empleado.html            # Panel de empleado (original)
├── backend/                 # API REST (Spring Boot) - Vinculado
│   ├── src/
│   ├── pom.xml
│   └── Dockerfile
├── vinculacion-backend.js   # Archivo opcional para conectar con backend
├── start-backend.ps1/.sh    # Scripts para iniciar backend
├── start-frontend.ps1/.sh   # Scripts para iniciar frontend
└── README.md
```

## 🔗 Vinculación de Proyectos

- **Frontend Original**: Mantiene su funcionalidad completa sin modificaciones
- **Backend Vinculado**: API REST independiente que puede ser usada opcionalmente
- **Modo Dual**: El frontend funciona standalone o conectado al backend

## 🚀 Tecnologías Utilizadas

### Frontend
- **HTML5** - Estructura de las páginas
- **CSS3** - Estilos y diseño responsivo
- **JavaScript ES6+** - Lógica del cliente
- **Font Awesome** - Iconografía

### Backend
- **Java 21** - Lenguaje de programación
- **Spring Boot 3.5.4** - Framework principal
- **Spring Data JPA** - Persistencia de datos
- **PostgreSQL** - Base de datos
- **Maven** - Gestión de dependencias

## 📦 Instalación y Configuración

### Prerrequisitos

1. **Java 21** o superior
2. **Maven 3.6+**
3. **PostgreSQL 12+**
4. **Node.js** (opcional, para servidor de desarrollo del frontend)

### Configuración de la Base de Datos

1. Instalar PostgreSQL
2. Crear la base de datos:
```sql
CREATE DATABASE gestion_inventario2;
CREATE USER usuario1 WITH PASSWORD 'usuario123';
GRANT ALL PRIVILEGES ON DATABASE gestion_inventario2 TO usuario1;
```

### Configuración del Backend

1. Navegar a la carpeta del backend:
```bash
cd backend
```

2. Configurar la base de datos en `src/main/resources/application.properties`:
```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/gestion_inventario2
spring.datasource.username=usuario1
spring.datasource.password=usuario123
```

3. Ejecutar con Docker:
```bash
# Construir y ejecutar con Docker Compose
docker-compose up --build -d

# Verificar que los contenedores estén corriendo
docker ps
```

## 🚀 Ejecución Rápida

### Opción 1: Con Docker (Recomendado)

```bash
# 1. Clonar el repositorio
git clone https://github.com/TU_USUARIO/sistema-inventario.git
cd sistema-inventario

# 2. Iniciar backend con Docker
cd backend
docker-compose up --build -d

# 3. Iniciar frontend
cd ..
python -m http.server 3000

# 4. Abrir en navegador: http://localhost:3000
```

### Opción 2: Instalación Manual

```bash
# 1. Instalar PostgreSQL y crear base de datos
createdb gestion_inventario2

# 2. Configurar variables de entorno
export DB_URL=jdbc:postgresql://localhost:5432/gestion_inventario2
export DB_USER=usuario1
export DB_PASS=usuario123

# 3. Compilar y ejecutar backend
cd backend
./mvnw spring-boot:run

# 4. Iniciar frontend
cd ..
python -m http.server 3000
```

## 🔧 Comandos Útiles

### Docker
```bash
# Ver logs del backend
docker logs inventario_backend

# Ver logs de la base de datos
docker logs crud_gidemo_db

# Detener servicios
docker-compose down

# Reiniciar servicios
docker-compose restart
```

### Desarrollo
```bash
# Compilar sin ejecutar tests
./mvnw clean package -DskipTests

# Ejecutar solo tests
./mvnw test

# Limpiar y recompilar
./mvnw clean install
```

## 🌐 Endpoints de la API

### Autenticación
- `POST /api/auth/login` - Iniciar sesión
- `POST /api/auth/logout` - Cerrar sesión

### Productos
- `GET /api/productos` - Listar productos
- `POST /api/productos` - Crear producto
- `PUT /api/productos/{id}` - Actualizar producto
- `DELETE /api/productos/{id}` - Eliminar producto

### Ventas
- `GET /api/ventas` - Listar ventas
- `POST /api/ventas` - Registrar venta
- `GET /api/ventas/{id}` - Obtener venta

### Proveedores
- `GET /api/proveedores` - Listar proveedores
- `POST /api/proveedores` - Crear proveedor
- `PUT /api/proveedores/{id}` - Actualizar proveedor

## 🎯 Funcionalidades por Rol

### 👨‍💼 Administrador
- ✅ Gestión completa de productos
- ✅ Gestión de usuarios y roles
- ✅ Reportes y estadísticas avanzadas
- ✅ Configuración del sistema
- ✅ Gestión de proveedores
- ✅ Historial completo de transacciones

### 👨‍💻 Empleado
- ✅ Consulta de productos
- ✅ Registro de ventas
- ✅ Actualización de stock
- ✅ Reportes básicos
- ✅ Gestión de clientes

## 🐛 Solución de Problemas

### Error: "Puerto 8080 ya en uso"
```bash
# Encontrar proceso usando el puerto
netstat -ano | findstr :8080

# Terminar proceso (Windows)
taskkill /PID <PID> /F

# Terminar proceso (Linux/Mac)
kill -9 <PID>
```

### Error: "No se puede conectar a PostgreSQL"
```bash
# Verificar que Docker esté corriendo
docker ps

# Reiniciar contenedores
docker-compose down
docker-compose up -d
```

### Error: "Frontend no carga"
```bash
# Verificar que Python esté instalado
python --version

# Usar puerto alternativo
python -m http.server 8000
```

## 📊 Base de Datos

### Estructura Principal
- **usuarios** - Información de usuarios del sistema
- **productos** - Catálogo de productos
- **ventas** - Registro de ventas realizadas
- **detalle_venta** - Detalles de cada venta
- **proveedores** - Información de proveedores
- **compras** - Registro de compras
- **stock** - Control de inventario

### Datos de Prueba
El sistema incluye datos de demostración:
- 2 usuarios (admin y empleado)
- 10+ productos de ejemplo
- 5+ proveedores ficticios
- Transacciones de muestra

## 🔒 Seguridad

- **Autenticación**: Sistema de login con validación
- **Autorización**: Control de acceso por roles
- **Validación**: Validación de datos en frontend y backend
- **CORS**: Configurado para desarrollo local

## 🚀 Despliegue en Producción

### Variables de Entorno
```bash
# Base de datos
DB_HOST=localhost
DB_PORT=5432
DB_NAME=gestion_inventario2
DB_USER=usuario1
DB_PASS=usuario123

# Aplicación
SERVER_PORT=8080
FRONTEND_URL=http://localhost:3000
```

### Docker Compose para Producción
```yaml
version: '3.8'
services:
  backend:
    build: ./backend
    ports:
      - "8080:8080"
    environment:
      - SPRING_PROFILES_ACTIVE=prod
    depends_on:
      - db

  db:
    image: postgres:15
    environment:
      POSTGRES_DB: gestion_inventario2
      POSTGRES_USER: usuario1
      POSTGRES_PASSWORD: usuario123
    volumes:
      - postgres_data:/var/lib/postgresql/data
```

## 📝 Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo `LICENSE` para más detalles.

## 👥 Contribuciones

Las contribuciones son bienvenidas. Por favor:

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📞 Soporte

Si tienes problemas o preguntas:

1. Revisa la sección de [Solución de Problemas](#-solución-de-problemas)
2. Busca en los [Issues](https://github.com/TU_USUARIO/sistema-inventario/issues) existentes
3. Crea un nuevo Issue si no encuentras solución

---

⭐ **¡No olvides dar una estrella al proyecto si te fue útil!** ⭐
./mvnw clean compile

# Ejecutar el backend
./mvnw spring-boot:run
```

El backend estará disponible en: `http://localhost:8080`

### Configuración del Frontend

1. Navegar a la carpeta del frontend:
```bash
cd frontend
```

2. Opción 1 - Servidor simple con Python:
```bash
# Python 3
python -m http.server 5500

# Python 2
python -m SimpleHTTPServer 5500
```

3. Opción 2 - Servidor con Node.js (si tienes instalado):
```bash
npx http-server -p 5500
```

4. Opción 3 - Abrir directamente en el navegador:
   - Abrir `frontend/index.html` en tu navegador

El frontend estará disponible en: `http://localhost:5500`

## 🔧 Scripts de Ejecución

### Para Windows (PowerShell)

Crear archivo `start-backend.ps1`:
```powershell
cd backend
./mvnw spring-boot:run
```

Crear archivo `start-frontend.ps1`:
```powershell
cd frontend
python -m http.server 5500
```

### Para Linux/Mac (Bash)

Crear archivo `start-backend.sh`:
```bash
#!/bin/bash
cd backend
./mvnw spring-boot:run
```

Crear archivo `start-frontend.sh`:
```bash
#!/bin/bash
cd frontend
python3 -m http.server 5500
```

## 👥 Usuarios de Demostración

El sistema incluye usuarios predefinidos para pruebas:

| Email | Contraseña | Rol | Descripción |
|-------|------------|-----|-------------|
| admin@demo.com | admin123 | Administrador | Acceso completo al sistema |
| empleado@demo.com | empleado123 | Empleado | Acceso limitado a ventas |

## 🌐 API Endpoints

### Autenticación
- `POST /api/usuarios/login` - Iniciar sesión

### Usuarios
- `GET /api/usuarios` - Obtener todos los usuarios
- `POST /api/usuarios` - Crear usuario
- `PUT /api/usuarios/{id}` - Actualizar usuario
- `DELETE /api/usuarios/{id}` - Eliminar usuario

### Otros endpoints disponibles
- `/api/productos` - Gestión de productos
- `/api/ventas` - Gestión de ventas
- `/api/compras` - Gestión de compras
- `/api/proveedores` - Gestión de proveedores
- `/api/clientes` - Gestión de clientes
- `/api/stock` - Control de inventario

## 🔒 Configuración de CORS

El backend está configurado para aceptar conexiones desde:
- `http://localhost:3000`
- `http://localhost:5500`
- `http://127.0.0.1:5500`
- `file://` (para archivos locales)

## 🐳 Docker (Opcional)

El proyecto incluye configuración Docker para el backend:

```bash
cd backend
docker build -t inventario-backend .
docker run -p 8080:8080 inventario-backend
```

## 📝 Desarrollo

### Estructura del Frontend
- `js/config.js` - Configuración de la API y constantes
- `js/main.js` - Lógica de autenticación
- `js/admin.js` - Funcionalidades del administrador
- `js/empleado.js` - Funcionalidades del empleado
- `js/usuarios.js` - Gestión de usuarios

### Estructura del Backend
- `Controller/` - Controladores REST
- `Model/` - Entidades JPA
- `Repository/` - Repositorios de datos
- `Services/` - Lógica de negocio
- `DTO/` - Objetos de transferencia de datos

## 🚨 Solución de Problemas

### Error de conexión a la base de datos
1. Verificar que PostgreSQL esté ejecutándose
2. Confirmar credenciales en `application.properties`
3. Verificar que la base de datos existe

### Error de CORS
1. Verificar configuración en `Cruddemo2Application.java`
2. Confirmar que el frontend se ejecuta en un puerto permitido

### Frontend no se conecta al backend
1. Verificar que el backend esté ejecutándose en puerto 8080
2. Revisar la configuración en `js/config.js`
3. Verificar la consola del navegador para errores

## 🤝 Contribución

1. Fork el proyecto
2. Crear una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abrir un Pull Request

## 📄 Licencia

Este proyecto está bajo la Licencia MIT - ver el archivo [LICENSE](LICENSE) para detalles.

## 👨‍💻 Autores

- **Juan Martin Casals** - Backend Development
- **Octavio Rami** - Frontend Development

## 📞 Soporte

Para soporte técnico o preguntas:
- Crear un issue en el repositorio
- Contactar a los desarrolladores

---

**¡Gracias por usar nuestro Sistema de Gestión de Inventario!** 🎉
