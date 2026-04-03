# SIUMA - Sistema de Inscripción UPTNTMS

Sistema de Inscripción para la Universidad Politécnica Territorial del Norte del Táchira "Manuela Sáenz"

## 📋 Descripción

SIUMA es un sistema profesional de inscripción de aspirantes que permite:

- ✅ Registro completo de datos personales y académicos
- ✅ Carga y validación de documentos requeridos
- ✅ Verificación de duplicados (cédula y email)
- ✅ Panel de administración para gestión de aspirantes
- ✅ Gestión de carreras/oferta académica
- ✅ Seguridad con validación client-side y server-side

## 🛠️ Tecnologías Utilizadas

### Backend
- **Node.js** con Express.js
- **SQLite 3** - Base de datos
- **Multer** - Gestión de archivos
- **Express-validator** - Validación de datos

### Frontend
- **HTML5** - Estructura
- **CSS3** - Estilos personalizados
- **Bootstrap 5** - Framework CSS responsive
- **JavaScript Vanilla** - Lógica del cliente

## 📁 Estructura del Proyecto

```
Sistema de Inscrpciones UPTNTMS/
├── config/
│   ├── database.js          # Configuración base de datos
│   └── constants.js          # Constantes y patrones de validación
├── database/
│   ├── schema.sql            # Esquema de la base de datos
│   └── siuma.db             # Base de datos SQLite (generada)
├── middleware/
│   └── validators.js         # Middleware de validación
├── public/
│   ├── css/
│   │   └── styles.css       # Estilos personalizados
│   ├── js/
│   │   ├── utils.js         # Utilidades compartidas
│   │   ├── enrollment.js    # Lógica de inscripción
│   │   └── admin.js         # Lógica del panel admin
│   ├── index.html           # Formulario de inscripción
│   └── admin.html           # Panel de administración
├── routes/
│   ├── students.js          # Rutas de estudiantes
│   ├── careers.js           # Rutas de carreras
│   └── documents.js         # Rutas de documentos
├── scripts/
│   └── initDatabase.js      # Script de inicialización DB
├── uploads/                  # Directorio de archivos cargados
├── .env.example             # Ejemplo de configuración
├── .gitignore               # Archivos ignorados
├── package.json             # Dependencias del proyecto
├── server.js                # Servidor Express principal
└── README.md                # Este archivo
```

## 🚀 Instalación y Configuración

### Requisitos Previos

- Node.js v14 o superior
- npm v6 o superior

### Pasos de Instalación

1. **Instalar dependencias**
   ```bash
   npm install
   ```

2. **Configurar variables de entorno**
   ```bash
   # Copiar el archivo de ejemplo
   copy .env.example .env
   
   # Las configuraciones por defecto son:
   # PORT=3000
   # DB_PATH=./database/siuma.db
   # MAX_FILE_SIZE=5242880 (5MB)
   ```

3. **Inicializar la base de datos**
   ```bash
   npm run init-db
   ```

4. **Iniciar el servidor**
   ```bash
   # Modo producción
   npm start
   
   # Modo desarrollo (con nodemon)
   npm run dev
   ```

5. **Acceder a la aplicación**
   - Formulario de inscripción: http://localhost:3000
   - Panel de administración: http://localhost:3000/admin

## 📊 Base de Datos

### Tablas

#### `students` - Aspirantes
- Datos personales (nombres, apellidos)
- Cédula de identidad (UNIQUE)
- Email (UNIQUE)
- Teléfono
- Fecha de nacimiento
- Carrera seleccionada
- Estado (Pendiente, Verificado, Rechazado)

#### `careers` - Carreras
- Nombre de la carrera
- Tipo (Licenciatura, Ingeniería, TSU, Diplomado, Postgrado, Taller)
- Estado (Activa, Inactiva)

#### `documents` - Documentos
- Relación con estudiante
- Tipo de documento
- Ruta del archivo
- Metadatos (nombre, tamaño, MIME type)

## 🔒 Seguridad

### Validaciones Implementadas

1. **Client-Side (JavaScript)**
   - Validación de formato con RegEx
   - Validación de tamaño de archivo (5MB máx)
   - Validación de tipo de archivo (PDF, PNG, JPG)
   - Verificación de duplicados en tiempo real

2. **Server-Side (Express)**
   - Express-validator para todos los campos
   - Prepared statements (prevención SQL Injection)
   - Sanitización de nombres de archivo
   - Validación de MIME types
   - Límites de tamaño de archivo

### Patrones de Validación

- **Cédula**: `^[VE]-?\d{6,8}$` (Formato venezolano)
- **Email**: RFC 5322 compatible
- **Teléfono**: Formato internacional (+58...)
- **Nombres**: Solo letras y espacios (con acentos)

## 📝 Documentos Requeridos

1. Imagen de la Cédula de Identidad
2. Partida de Nacimiento
3. Título Fondo Negro
4. Notas Certificadas
5. Comprobante(s) de Pago (múltiples permitidos)

## 🎯 Funcionalidades

### Módulo de Inscripción

- ✅ Formulario responsive con Bootstrap 5
- ✅ Validación en tiempo real
- ✅ Verificación de duplicados
- ✅ Carga de múltiples archivos
- ✅ Mensaje de éxito profesional
- ✅ Manejo de errores amigable

### Panel de Administración

- ✅ Lista de aspirantes con paginación
- ✅ Búsqueda por nombre, cédula o email
- ✅ Filtros por estado y carrera
- ✅ Cambio de estado (Pendiente/Verificado/Rechazado)
- ✅ CRUD de carreras
- ✅ Gestión de oferta académica

## 🔧 API Endpoints

### Estudiantes
- `POST /api/students` - Crear inscripción
- `GET /api/students` - Listar estudiantes (con filtros)
- `GET /api/students/:id` - Obtener estudiante
- `PUT /api/students/:id/status` - Actualizar estado

### Carreras
- `GET /api/careers` - Listar carreras
- `POST /api/careers` - Crear carrera
- `PUT /api/careers/:id` - Actualizar carrera
- `DELETE /api/careers/:id` - Eliminar carrera

### Documentos
- `POST /api/documents/upload` - Subir documentos
- `GET /api/documents/:studentId` - Listar documentos
- `GET /api/documents/download/:id` - Descargar documento

## 📱 Responsive Design

El sistema está completamente optimizado para:
- 📱 Móviles (< 768px)
- 💻 Tablets (768px - 1024px)
- 🖥️ Desktop (> 1024px)

## 🛡️ Manejo de Errores

### Errores Comunes

1. **Cédula duplicada**: "La Cédula de Identidad ya se encuentra registrada"
2. **Email duplicado**: "El correo electrónico ya se encuentra registrado"
3. **Archivo muy grande**: "El archivo excede el tamaño máximo de 5MB"
4. **Tipo de archivo inválido**: "Solo se aceptan PDF, PNG y JPG"

## 🎨 Personalización

### Colores del Tema (CSS Variables)

```css
--uptntms-primary: #0056b3;
--uptntms-secondary: #003d82;
--uptntms-accent: #28a745;
--uptntms-danger: #dc3545;
```

## 📈 Próximas Mejoras

- [ ] Sistema de autenticación para administradores
- [ ] Envío de correos electrónicos automáticos
- [ ] Generación de reportes en PDF
- [ ] Dashboard con estadísticas
- [ ] Exportación de datos a Excel
- [ ] Sistema de notificaciones
- [ ] Integración con pasarela de pagos

## 👥 Soporte

Para soporte técnico o consultas:
- 📧 Email: soporte@uptntms.edu.ve
- 🌐 Web: www.uptntms.edu.ve

## 📄 Licencia

© 2025 Universidad Politécnica Territorial del Norte del Táchira "Manuela Sáenz"

---

**Desarrollado con ❤️ para UPTNTMS**
