# AdGuard Home con Docker Compose 🛡️

Este proyecto permite desplegar **AdGuard Home** de manera sencilla utilizando Docker Compose para filtrar contenido, bloquear anuncios y gestionar el DNS de tu red local.

## 🚀 Instalación rápida

1.  **Clona este repositorio** (o copia el archivo `docker-compose.yml`).
2.  **Levanta el contenedor**:
    ```bash
    docker compose up -d
    ```
3.  **Configura tu DNS**:
    Apunta el DNS de tu sistema a `127.0.0.1`.

## ⚙️ Configuración del Panel Web

Accede a la interfaz de administración en tu navegador:
*   Instalación inicial: `http://localhost:3000`
*   Panel de control: `http://localhost`

## 🚫 Bloqueo de Servicios (Ejemplo: ChatGPT)

AdGuard Home permite bloquear servicios específicos con un solo clic. En la sección de **Filtros > Bloqueo de servicios**, puedes restringir el acceso a plataformas como YouTube, redes sociales o herramientas de IA.

### Resultado del bloqueo
A continuación, se muestra el resultado al intentar acceder a ChatGPT tras activar el filtro:

![Resultado del Bloqueo](./bloqueo.png)

## 🛠️ Estructura del Proyecto

*   `docker-compose.yml`: Configuración de servicios y puertos.
*   `/workdir`: Datos persistentes (logs, estadísticas).
*   `/confdir`: Archivos de configuración de AdGuard.

---
Creado para mejorar la privacidad y el control de la red local.
