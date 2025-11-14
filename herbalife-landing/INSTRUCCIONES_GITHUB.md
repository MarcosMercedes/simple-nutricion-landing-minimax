# Instrucciones para Subir a GitHub

## Opción 1: Línea de Comandos

### Paso 1: Crear repositorio en GitHub
1. Ve a https://github.com
2. Haz clic en el botón "+" en la esquina superior derecha
3. Selecciona "New repository"
4. Nombra tu repositorio (ej: "simple-nutricion-landing")
5. Marca la opción "Private" (privado)
6. NO marques "Initialize this repository with a README"
7. Haz clic en "Create repository"

### Paso 2: Subir tu proyecto desde la terminal
```bash
# Navega a la carpeta del proyecto
cd /workspace/herbalife-landing

# Inicializa git (si no está inicializado)
git init

# Agrega todos los archivos
git add .

# Haz tu primer commit
git commit -m "Primer commit - Landing page Simple Nutricion"

# Conecta con tu repositorio de GitHub (reemplaza TU_USUARIO con tu nombre de usuario)
git remote add origin https://github.com/TU_USUARIO/simple-nutricion-landing.git

# Sube los archivos
git push -u origin main
```

**Nota**: GitHub te pedirá tu usuario y contraseña. Si tienes autenticación de dos factores, necesitarás crear un Personal Access Token.

---

## Opción 2: GitHub Desktop (Interfaz Gráfica)

1. Descarga GitHub Desktop: https://desktop.github.com
2. Instala y abre la aplicación
3. Ve a "File" → "Add local repository"
4. Selecciona la carpeta `/workspace/herbalife-landing`
5. Haz clic en "Publish repository"
6. Marca la opción "Keep this code private"
7. Haz clic en "Publish repository"

---

## Opción 3: Subida Manual por Web

1. Ve a https://github.com y crea un nuevo repositorio privado
2. En tu computadora, comprime toda la carpeta `herbalife-landing` en un .zip
3. En GitHub, ve a tu repositorio
4. Haz clic en "Add file" → "Upload files"
5. Arrastra todos los archivos del proyecto
6. Escribe un mensaje de commit (ej: "Primera versión")
7. Haz clic en "Commit changes"

---

## Archivos a Incluir en el Repositorio

Los siguientes archivos están en tu proyecto:
- `index.html` (archivo principal)
- `README.md` (documentación)
- `ACTUALIZACIONES.md` (historial de cambios)
- `CAMBIOS-FINALES.md` (últimos cambios)
- `test-progress.md` (testing)

**Archivos de referencia** (opcional, están en /workspace/docs):
- `design-specification.md`
- `design-tokens.json`
- `content-structure-plan.md`
- `politicas_privacidad.md`
