# Práctica 1 — Administración Básica de Sistemas GNU/Linux

**Sistema operativo:** Debian GNU/Linux 13 (*Trixie*) en VirtualBox

| Datos de entrega | Información |
| :--- | :--- |
| **Alumno** | José Luis González Soto |
| **GitHub** | [github.com/pepegonzalezsoto](https://github.com/pepegonzalezsoto) |
| **Unidad** | Administración básica de Linux |
| **Entorno** | Máquina virtual `Debian-Hanoi` (Debian 13 gráfico) |
| **Hostname** | `joseluisgonzalezsoto` |



## 1. Preparación e instalación inicial

1. Instalación de **Debian con entorno gráfico** asignando el nombre de máquina `Debian-Hanoi`.
2. Alta de las cuentas `usuario` (contraseña `usuario`) y `root` (contraseña `peque`).
3. **Esquema de particiones:** en el particionado guiado final de esta VM se crearon la partición principal `/` (`ext4`, en `/dev/sda1`, donde también reside `/home`) y la partición extendida con `swap` (`/dev/sda5`). *(Si el profesor exige `/home` en una partición independiente, habría que crearla aparte.)*
4. **Servidor SSH (`openssh-server`):** permite administrar la máquina virtual de forma remota y cifrada desde el equipo anfitrión (acceso por terminal y transferencia segura de archivos).
5. **Cuentas generadas en la instalación:** únicamente dos — el administrador **`root`** y el usuario estándar **`usuario`**.
6. **Cambio del nombre de equipo (*hostname*):**

   ```bash
   sudo hostnamectl set-hostname joseluisgonzalezsoto
   ```

   También puede editarse `/etc/hostname` con `sudo nano /etc/hostname` y reiniciar la máquina virtual.

---

## 2. Acceso remoto y diagnóstico del sistema

### 2.1. Sesiones y terminales

1. Conexión desde el anfitrión (Windows) hacia la máquina virtual Debian.
2. Creación de la cuenta de usuario `heidi` (`sudo adduser heidi`).
3. **Usuarios conectados actualmente (`who`):**

   ![Usuarios conectados](img/02_usuarios_conectados_who.png)

4. Cierre de la sesión anterior e inicio de sesión como `heidi`.
5. **Terminal asignada (`tty`):**


### 2.2. Datos básicos del equipo

- **Fecha del sistema (`date +%d-%m-%Y`):**


- **Versión de Debian (`lsb_release -a`):**

  ![Versión de Debian](img/02_version_debian.png)

- **Versión del kernel Linux (`uname -r`):**

  ![Versión del kernel](img/02_version_kernel.png)

- **Memoria RAM y swap (`free -h`):**

  ![Memoria RAM libre](img/02_memoria_ram.png)

- **Procesador y número de núcleos:**
  >

- **Discos y particiones (`lsblk -f`):**

  ![Discos y particiones](img/02_discos_particiones.png)

- **Espacio libre en `/` (`df -h /`):**

  ![Espacio libre en raíz](img/02_espacio_raiz.png)

- **Espacio libre en `/home` (`df -h /home`):**

  ![Espacio libre en home](img/02_espacio_home.png)

- **Espacio ocupado por cada usuario en `/home` (`sudo du -hs /home/*`):**

  ![Espacio ocupado por usuarios](img/02_espacio_usuarios_home.png)

### 2.3. Red y conectividad

- **Dirección IP (`ip a`):**

  ![Dirección IP](img/02_direccion_ip.png)

- **Tipo de direccionamiento (estático o dinámico):**
 
- **Puerta de enlace predeterminada:**


- **Servidores DNS (`cat /etc/resolv.conf`):**

  ![DNS configurado](img/02_dns_resolv.png)

- **Comprobación de conectividad:**
  - Ping a la puerta de enlace: **[PENDIENTE — `img/pingGateway.png`]** (`ping -c 4 192.168.1.1`)
  - Ping a `8.8.8.8`: **[PENDIENTE — `img/ping8888.png`]** (`ping -c 4 8.8.8.8`)
  - Ping a `google.es`: **[PENDIENTE — `img/pingGoogle.png`]** (`ping -c 4 google.es`)

### 2.4. Ficheros ocultos y perfil de usuario

![Archivos ocultos iniciales](img/02_archivos_ocultos_inicial.png)

| Fichero | Función principal | Cuándo se ejecuta |
| :--- | :--- | :--- |
| `.profile` | Carga variables de entorno de sesión (como `PATH`) y suele invocar a `.bashrc` cuando se usa Bash. | Al iniciar sesión (*login shell*). |
| `.bashrc` | Configura alias, colores, formato del prompt (`PS1`), funciones y parámetros del historial. | Al abrir una terminal Bash interactiva no de inicio de sesión. |
| `.bash_logout` | Ejecuta tareas de cierre automático (por ejemplo, limpiar la pantalla). | Al salir de una *login shell* de Bash. |


---

## 3. Configuración de Bash e historial

1. **Copia de seguridad de `.bashrc`:**

   ![Copia de seguridad de bashrc](img/03_copia_bashrc.png)

2. **Mensaje de bienvenida añadido a `~/.bashrc`:**

   ```bash
   echo "Hola, $USER. ¿Cómo estás?"
   echo "Bienvenido al servidor $(hostname)"
   echo "Hoy es $(date +%d/%m/%Y)"
   ```

3. **Recarga inmediata (`source ~/.bashrc`):**

   ![Recargar bashrc](img/03_recargar_bashrc.png)

4. **Alias `Fecha` y `Limpiar`:**

   ![Creación de alias y prueba de Fecha](img/03_alias_fecha_limpiar.png)

  

5. **Nuevos archivos ocultos tras iniciar sesión de nuevo:** aparecen `.bash_history` y `.local`.

   ![Archivos ocultos tras iniciar sesión](img/03_archivos_ocultos_tras_sesion.png)

6. **Visualización del historial (`history`):**

   ![Comando history](img/03_historial_history.png)

7. **Contenido de `.bash_history`:**

   ![Contenido de .bash_history](img/03_contenido_bash_history.png)

8. **Ejecutar `history -c`, reiniciar sesión SSH y comprobar `history`:**

   ![history -c tras reconectar](img/03_history_c.png)

9. **Ejecutar `history -w`, reiniciar sesión SSH y comprobar `history`:**

   ![history -w tras reconectar](img/03_history_w.png)

10. **Partes del *prompt* del sistema:** `usuario@joseluisgonzalezsoto:~$`

    | Elemento | Significado |
    | :--- | :--- |
    | `usuario` | Cuenta con la que se está operando. |
    | `joseluisgonzalezsoto` | Nombre asignado al equipo (*hostname*). |
    | `~` | Directorio activo (`$HOME`). |
    | `$` | Nivel de permisos (`$` usuario estándar, `#` `root`). |

11. **Búsqueda de `PS1` en el perfil (`grep -r "PS1" .`):**

    ![Búsqueda de PS1](img/03_grep_ps1.png)

12. **Edición de `~/.bashrc` para personalizar `PS1` y recarga:**

    ```bash
    PS1='(debian) \[\u@\h\]:\[\w\]\$ '
    ```

    ![Edición y recarga de bashrc para PS1](img/03_nano_bashrc_ps1.png)

---

## 4. Copias de seguridad como `root`

1. Creación de `/root/basesDatos` (`bd1.sql`, `bd2.sql`, `bd3.sql`) y `/root/CopiasSeguridad`.
2. Creación del script `crearCopias.sh` para comprimir `basesDatos` en formato `.tar.gz` dentro de `CopiasSeguridad` con fecha y hora.
3. **Visualizar la copia generada:** **[PENDIENTE — `img/root.3.png`]** (`ls -l /root/CopiasSeguridad`)
4. **Permisos de la copia e interpretación:** **[PENDIENTE — Texto]**
5. **Permisos ejecutables del script (`ls -l`):**

   ![Permisos de crearCopias.sh](img/04_root_permisos_script.png)

6. **Ejecución directa del script (`./crearCopias.sh`):**

   ![Ejecución de crearCopias.sh](img/04_root_ejecutar_script.png)

7. **Eliminación de los ficheros en `basesDatos`:**

   ![Borrado de archivos en basesDatos](img/04_root_borrar_basesdatos.png)

8. **Comprobación del contenido del `.tar.gz` y restauración desde `/`:**

   ![Restauración de la copia de seguridad](img/04_root_restaurar_copia.png)

   La opción `-C /` indica a `tar` que extraiga los archivos tomando la raíz del sistema (`/`) como punto de partida.

---

## 5. Filtros I: análisis de registros (`registros.log.txt`)

1. **Cinco primeras y cinco últimas líneas (`head` / `tail`):**

   ![head y tail de registros](img/05_filtros_head_tail.png)

2. **Recuento de registros `INFO`, `WARNING` y `ERROR`:**

   ![Conteo de niveles](img/05_filtros_contar_niveles.png)

3. **Registros relacionados con SSH:**

   ![Errores de SSH](img/05_filtros_ssh.png)

4. **Mensajes de error sin fecha, hora ni nivel:**

   ![Errores sin fecha ni nivel](img/05_filtros_errores_sin_fecha.png)

5. **Informe final `informeErrores.txt`:**

   ![informeErrores.txt](img/05_filtros_informe_errores.png)

---

## 6. Filtros II: combinación de ficheros

*Ficheros utilizados: `nombres.txt`, `correos.txt`, `trabajadores.txt` y `salarios.txt`.*

1. **Combinación de `nombres.txt` y `correos.txt` con `:` → `empleados.txt` (`paste`):**

   ![paste empleados.txt](img/06_filtros_paste_empleados.png)

2. **Cruce de `trabajadores.txt` y `salarios.txt` por identificador → `trabajadores_salarios.txt` (`join`):**

   ![join trabajadores_salarios.txt](img/06_filtros_join_trabajadores.png)

3. **Solo nombres y salarios sin identificador (`cut`):**

   ![cut nombre y salario](img/06_filtros_cut_nombre_salario.png)

4. **Ordenación por salario de mayor a menor (`sort`):**

   ![sort salarios](img/06_filtros_sort_salarios.png)

5. **Trabajadores con salario superior a 1750 € (`awk`):**

   ![Salarios mayores a 1750](img/06_filtros_salarios_mayor_1750.png)

---

## 7. Instalación y puesta en marcha de Apache

1. **Repositorios configurados (`/etc/apt/sources.list`):**

   ![Repositorios en sources.list](img/07_repositorios_sources_list.png)

2. **Actualización de índices y paquetes actualizables:**

   ![apt update y apt list --upgradable](img/07_apt_update_actualizaciones.png)

3. **Estado de `apache2` antes de instalar (`apt policy apache2`):**

   ![apt policy apache2 antes de instalar](img/07_apache_policy_antes.png)

4. **Estado tras instalar Apache (`apt policy apache2`):**

   ![apt policy apache2 instalado](img/07_apache_policy_instalado.png)

   - Navegador abriendo la página por defecto de Apache: **[PENDIENTE — `img/8.42.png`]**

5. **Personalización de `/var/www/html/index.html`:** **[PENDIENTE — `img/8.5.png`]**

6. **Detener y volver a iniciar el servicio Apache:**

   ![Detener Apache](img/07_apache_stop.png)

   - Navegador mostrando error de conexión: **[PENDIENTE — `img/8.62.png`]**

   ![Iniciar Apache](img/07_apache_start.png)

   - Navegador cargando de nuevo la web: **[PENDIENTE — `img/8.64.png`]**

---

## 8. Despliegue de una plantilla web en Apache

### Actividades

1. Seleccionar una plantilla gratuita con botón **Download** en [freewebsitetemplates.com](https://freewebsitetemplates.com/).
2. Descargar la plantilla en Debian mediante `wget`.
3. Identificar el formato y descomprimirla: **[PENDIENTE — `img/9.3.png`]**
4. Revisar estructura de carpetas (`index.html`, CSS, imágenes): **[PENDIENTE — `img/9.4.png`]**
5. Publicar en `/var/www/html/`: **[PENDIENTE — `img/9.5.png`]**
6. Verificar en el navegador del equipo anfitrión: **[PENDIENTE — `img/9.6.png`]**
7. Personalizar algún texto en `index.html` y comprobar el cambio: **[PENDIENTE — `img/9.7.png`]**

### Preparación y comprobación

1. Comprobar que están instalados los paquetes necesarios.
2. Preparar un pequeño script de apoyo si se indica en clase.
3. Verificar la publicación accediendo desde el navegador del anfitrión a la IP de la máquina virtual.

### Cómo obtener el enlace de descarga con `wget`

1. Abrir [freewebsitetemplates.com](https://freewebsitetemplates.com/) desde el navegador del anfitrión.
2. Elegir la plantilla deseada.
3. Hacer clic derecho sobre **Download** y seleccionar **Copiar dirección del enlace**.
4. Ejecutar `wget` en Debian seguido de la URL copiada, por ejemplo:

   ```bash
   wget https://freewebsitetemplates.com/download/rehabilitation-yoga/
   ```

---

## 9. Repositorio externo: instalación y limpieza de Brave

1. Consultar la guía oficial para Debian en [brave.com/linux](https://brave.com/linux/).
2. **Adición del repositorio, actualización e instalación:**

   - Instalación de `curl` y descarga de la clave GPG: **[PENDIENTE — `img/10.2.png` y `img/10.22.png`]**

   ![Añadir repositorio de Brave](img/09_brave_repo_curl.png)

   ![apt update con repositorio de Brave](img/09_brave_apt_update.png)

   ![Instalación de Brave](img/09_brave_install.png)

3. **Localización de la clave GPG y fichero de repositorio:**

   ![Clave GPG y fichero de repositorio](img/09_brave_ls_clave_repo.png)

4. **Versión y origen del paquete instalado (`apt policy brave-browser`):**

   ![apt policy brave-browser](img/09_brave_policy.png)

5. **Eliminación del repositorio y actualización de índices:**

   ![Eliminar repositorio de Brave](img/09_brave_rm_repo_update.png)

   *(El navegador continúa instalado tras quitar el repositorio; solo deja de recibir futuras actualizaciones desde esa fuente).*

6. **Desinstalación de Brave purgando configuración:**

   ![Purgar Brave](img/09_brave_purge.png)

7. **Limpieza de dependencias huérfanas y caché de paquetes:**

   ![autoremove y clean](img/09_brave_autoremove_clean.png)

---


