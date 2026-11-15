# cambonos-upgrade

Instala el servicio y el timer diario de actualizaciones automáticas de
CambonOS. El timer queda habilitado al instalar el paquete y ejecuta el servicio
con la cuenta de sistema `updates`, creada por el instalador.

El servicio se ejecuta como root para actualizar los paquetes del sistema y
regenerar la configuración de GRUB. Si `yay` está instalado, lo ejecuta como la
cuenta `updates` para actualizar paquetes AUR; si no, solo actualiza los
paquetes de los repositorios. No añade reglas sudo y respeta locks existentes
de Pacman; tampoco elimina paquetes huérfanos.