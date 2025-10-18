# 🐳 Hoja de Trabajo - Docker Compose: Flask + PostgreSQL

Este proyecto implementa una aplicación web multi-contenedor usando Docker Compose que integra:

- **Flask API** (Python) para manejo de mensajes
- **PostgreSQL** como base de datos con persistencia de datos

## 🚀 Inicio Rápido

### Prerrequisitos
- Docker Desktop instalado y ejecutándose
- Git (opcional, para clonar el repositorio)

### Instalación y Ejecución

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/Evan21001/HojadeTrabajoAnalisis.git
   cd HojadeTrabajoAnalisis
   ```

2. **Ejecutar la aplicación:**
   ```bash
   docker compose up -d
   ```

3. **Verificar que funciona:**
   ```bash
   curl http://localhost:8080
   ```

## 🧪 Pruebas de la API

### Verificar conexión a PostgreSQL
```bash
curl http://localhost:8080
```
**Respuesta esperada:** `App connected to PostgreSQL ✅`

### Agregar mensajes
```bash
curl -X POST "http://localhost:8080/add?texto=Mi mensaje"
```

### Listar todos los mensajes
```bash
curl http://localhost:8080/list
```

## 📁 Estructura del Proyecto

```
docker-lab/
├── app.py              # Aplicación Flask
├── requirements.txt    # Dependencias Python
├── Dockerfile         # Configuración de imagen Docker
├── docker-compose.yml # Configuración multi-contenedor
├── .gitignore         # Archivos a ignorar por Git
└── README.md          # Este archivo
```

## 🔧 Comandos Útiles

### Gestión de contenedores
```bash
# Ver contenedores activos
docker ps

# Ver logs
docker compose logs -f

# Detener aplicación
docker compose down

# Reiniciar aplicación
docker compose restart
```

### Limpieza
```bash
# Detener y eliminar volúmenes (¡CUIDADO! Borra datos)
docker compose down -v

# Limpiar imágenes no utilizadas
docker image prune
```

## 🎯 Funcionalidades

- ✅ **Conexión a PostgreSQL** - La aplicación se conecta automáticamente a la base de datos
- ✅ **CRUD de mensajes** - Crear, leer mensajes desde la API
- ✅ **Persistencia de datos** - Los datos se mantienen entre reinicios usando volúmenes Docker
- ✅ **Variables de entorno** - Configuración segura usando variables de entorno
- ✅ **Multi-contenedor** - Flask y PostgreSQL ejecutándose en contenedores separados

## 🏆 Criterios de Evaluación Cumplidos

| Criterio | Puntos | Estado |
|----------|--------|--------|
| Dockerfile funcional | 20 | ✅ |
| docker-compose.yml correctamente configurado | 30 | ✅ |
| Aplicación accede y guarda datos en PostgreSQL | 25 | ✅ |
| Persistencia mediante volumen | 15 | ✅ |
| Buenas prácticas y limpieza | 10 | ✅ |
| **TOTAL** | **100** | **✅** |

## 📚 Tecnologías Utilizadas

- **Docker** - Containerización
- **Docker Compose** - Orquestación multi-contenedor
- **Flask** - Framework web Python
- **PostgreSQL** - Base de datos relacional
- **psycopg2** - Adaptador PostgreSQL para Python

## 👨‍💻 Autor

**Evan21001** - [GitHub](https://github.com/Evan21001)

---

*Proyecto completado como parte de la Hoja de Trabajo Docker Compose*
