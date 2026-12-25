# Docker Engine con Ansible

Proyecto de laboratorio para automatizar la instalación y configuración de Docker Engine y Docker Compose en Ubuntu 24.04 (amd64).

## Qué automatiza

- Instala Docker CE, la CLI, containerd y el complemento de Docker Compose desde el repositorio APT de Docker.
- Configura la clave GPG del repositorio con `signed-by`.
- Configura el daemon con cgroups de systemd, almacenamiento overlay2 y un límite de tamaño de los registros.
- Habilita Docker como servicio de systemd y reinicia el daemon cuando cambia su configuración.

## Requisitos

- Ansible en el equipo de control.
- Una máquina virtual Ubuntu 24.04 amd64 con Python 3, conexión SSH mediante clave y acceso sudo.
- Acceso a los repositorios Ubuntu y Docker desde la máquina de destino.

## Uso en laboratorio

```bash
cp inventory.yml inventory.local.yml
# Edita inventory.local.yml con la IP y el usuario de tu VM.
ansible-inventory -i inventory.local.yml --graph
ansible -i inventory.local.yml all -m ping
ansible-playbook -i inventory.local.yml deploy.yml --syntax-check
ansible-playbook -i inventory.local.yml deploy.yml --ask-become-pass
```

Por defecto no se añaden usuarios al grupo Docker. Si conoces sus implicaciones de seguridad, puedes indicarlo explícitamente:

```bash
ansible-playbook -i inventory.local.yml deploy.yml --ask-become-pass -e '{"docker_users":["ansible"]}'
```

La pertenencia al grupo Docker otorga privilegios equivalentes a root. No es necesaria para ejecutar Docker mediante sudo. El playbook reemplaza `/etc/docker/daemon.json`: revisa cualquier configuración previa y utiliza una VM de pruebas.

## Comprobar el resultado

En la máquina de destino:

```bash
sudo systemctl is-active docker
sudo docker version
sudo docker compose version
sudo docker run --rm hello-world
```

## Estructura

- `deploy.yml`: playbook de instalación y configuración.
- `inventory.yml`: inventario de ejemplo sin datos reales.
- `.gitignore`: excluye inventarios locales y archivos sensibles.

No guardes contraseñas ni claves privadas en Git. Usa claves SSH, solicitudes interactivas de sudo o Ansible Vault según tus necesidades.

## Estado

Proyecto de aprendizaje y demostración de automatización de infraestructura. No constituye una configuración de producción y no afirma disponer de pruebas automatizadas de integración.
