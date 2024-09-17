### Instalación

Para la instalación de este sistema se tienen dos opciones:

## Requisitos previos (opcionales):
- **MySQL** (version 5.7 o superior)
- **git** (opcional si deseas clonar el repositorio por comando)
- **XAMPP** (opcional si deseas levantar el host por xampp)
- **PHP** (opcional si deseas instalar por comando)

### 1. Instalación con Xampp

### Paso 1: Descargar XAMPP

- Ve al sitio web oficial de [XAMPP](https://www.apachefriends.org/index.html) y descarga la versión adecuada para tu sistema operativo (Windows, Linux, macOS).

### Paso 2: Instalar XAMPP

- Ejecuta el instalador y sigue los pasos de la instalación.
- Una vez instalado, abre el **Panel de Control de XAMPP** y activa los módulos de **Apache** y **MySQL**.

### Paso 3: Configurar MySQL

- En el Panel de Control de XAMPP, asegúrate de que **MySQL** esté corriendo en el puerto **3306** (configuración por defecto).
- Abre **phpMyAdmin** desde XAMPP (normalmente se accede desde `http://localhost/phpmyadmin/`).
- Crea una nueva base de datos con el nombre que requiere tu sistema (por ejemplo, `nombre_base_datos`).

### Paso 4: Descargar el sistema

- Clona el repositorio desde GitHub o descarga los archivos comprimidos.
  
  Para clonar el repositorio:
  ```bash
  git clone https://github.com/tu-usuario/tu-repositorio.git


## 2. Instalación sin Xampp

### Clonar el repositorio:

- Copiar código
```
  git clone https://github.com/tu_usuario/tu_proyecto.git
```

- Navegar a la carpeta del proyecto:

- Copiar código
```
  cd tu_proyecto
```

- Levantar el servidor local de PHP:
- Copiar código
```
  php -S localhost:8000
```

- Abrir http://localhost:8000 en el navegador para acceder al sistema.
