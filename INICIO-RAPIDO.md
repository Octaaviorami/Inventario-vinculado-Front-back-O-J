# 🚀 Inicio Rápido - Proyectos Vinculados

## ⚡ Opciones de Ejecución

### Opción 1: Solo Frontend (Original)
El frontend funciona completamente standalone como estaba originalmente.

### Opción 2: Frontend + Backend (Vinculados)
Ejecutar ambos proyectos para tener funcionalidad completa con base de datos.

## ⚡ Pasos para ejecutar

### 1. Configurar la Base de Datos (PostgreSQL)

```sql
-- Crear base de datos y usuario
CREATE DATABASE gestion_inventario2;
CREATE USER usuario1 WITH PASSWORD 'usuario123';
GRANT ALL PRIVILEGES ON DATABASE gestion_inventario2 TO usuario1;
```

### 2. Iniciar el Backend

**Windows:**
```powershell
.\start-backend.ps1
```

**Linux/Mac:**
```bash
./start-backend.sh
```

**Manual:**
```bash
cd backend
./mvnw spring-boot:run
```

### 3. Iniciar el Frontend

**Windows:**
```powershell
.\start-frontend.ps1
```

**Linux/Mac:**
```bash
./start-frontend.sh
```

**Manual:**
```bash
# Desde el directorio raíz (estructura original)
python -m http.server 5500
```

### 4. Acceder al Sistema

- **Frontend:** http://localhost:5500
- **Backend API:** http://localhost:8080/api

### 5. Usuarios de Prueba

| Usuario | Contraseña | Rol |
|---------|------------|-----|
| admin@demo.com | admin123 | Administrador |
| empleado@demo.com | empleado123 | Empleado |

## 🔧 Requisitos Previos

- ✅ Java 21+
- ✅ PostgreSQL 12+
- ✅ Python 3.x o Node.js (para frontend)
- ✅ Maven (incluido en el proyecto)

## 🆘 Solución Rápida de Problemas

### Backend no inicia
1. Verificar que PostgreSQL esté ejecutándose
2. Verificar credenciales en `backend/src/main/resources/application.properties`
3. Verificar que Java 21+ esté instalado

### Frontend no carga
1. Verificar que Python o Node.js estén instalados
2. Alternativamente, abrir `frontend/index.html` directamente en el navegador

### Error de conexión
1. Verificar que el backend esté ejecutándose en puerto 8080
2. Verificar configuración CORS en el backend
3. Revisar la consola del navegador para errores

## 📱 Funcionalidades Principales

- 🔐 **Autenticación** - Login con roles diferenciados
- 👥 **Gestión de Usuarios** - CRUD completo de usuarios
- 📦 **Inventario** - Control de productos y stock
- 💰 **Ventas** - Registro y seguimiento de ventas
- 🛒 **Compras** - Gestión de compras y proveedores
- 📊 **Reportes** - Informes y estadísticas

## 🌐 Endpoints API Principales

- `POST /api/usuarios/login` - Autenticación
- `GET /api/usuarios` - Listar usuarios
- `POST /api/usuarios` - Crear usuario
- `PUT /api/usuarios/{id}` - Actualizar usuario
- `DELETE /api/usuarios/{id}` - Eliminar usuario

---

**¡Listo para usar! 🎉**

Para más detalles, consulta el [README.md](README.md) completo.
