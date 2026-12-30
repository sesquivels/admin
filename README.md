# Admin

Colección de scripts para aprovisionamiento, mantenimiento e instalación de
herramientas en equipos Linux.

> **Advertencia:** varios scripts requieren privilegios de administrador,
> realizan cambios permanentes en el sistema y pueden modificar redes,
> almacenamiento, paquetes o usuarios. Revise cada script y haga una copia de
> seguridad antes de ejecutarlo.

## Scripts

| Script | Propósito |
| --- | --- |
| `newLinuxVM.sh` | Aprovisionamiento de VMs RHEL/Debian: red estática, expansión de LVM, usuarios y actualizaciones. |
| `debStart.sh` | Instalación inicial en Debian, oh-my-Zsh y ZeroTier. |
| `dockerInstallDeb.sh` | Instalación del repositorio y paquetes oficiales de Docker en Debian. |
| `rhelInit.sh` | Preparación de RHEL compatible con Kubernetes: swap, SELinux, módulos y sysctl. |
| `alfaDeb.sh` | Personalización o instalación de herramientas para Debian. |
| `alfaFedora.sh` | Personalización o instalación de herramientas para Fedora. |
| `broadcom.sh` | Instalación de controladores Broadcom y módulos de kernel. |
| `zerotier.sh` | Instalador independiente de ZeroTier One. |
| `kaliZerotier.sh` | Instalación y configuración de ZeroTier para Kali Linux. |
| `customDistroHop.sh` | Utilidades experimentales para distribución o migración del entorno. |
| `supportVM.sh` | Preparación o diagnóstico de una VM de soporte. |
| `pimp.sh` | Personalización del entorno local. |

También se incluyen paquetes e archivos históricos utilizados en pruebas o
aprovisionamientos específicos. Téngalos en cuenta antes de reutilizar el
repositorio.

## Uso

Conceda permisos de ejecución solo a los scripts que haya revisado:

```bash
chmod u+x nombre-del-script.sh
sudo ./nombre-del-script.sh
```

Algunos scripts solicitan información durante la ejecución. Por ejemplo,
`newLinuxVM.sh` recibe una dirección IP/CIDR:

```bash
sudo ./newLinuxVM.sh 10.20.25.77/22
```

## Consideraciones

- Ejecutar primero en una VM o entorno de prueba.
- Validar las variables de red, DNS, puerta de enlace y nombres de interfaz.
- Revisar cualquier identificador de red, usuario, contraseña o configuración
  interna antes de publicar o compartir cambios.
- Hacer una copia de seguridad de redes, particiones, repositorios de paquetes
  y configuración de SELinux/AppArmor.
