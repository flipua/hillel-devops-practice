# Моя VM для Linux-ДЗ

| Що | Значення |
|---|---|
| Ім'я VM (hostname) | devops |
| Мій комп'ютер (ОС і процесор) | macOS 27.0.1, Apple M5 Pro |
| Гіпервізор і версія | Multipass 1.17.2 |
| Драйвер / бекенд гіпервізора | qemu (QEMU + Hypervisor.framework) |
| Гостьова ОС | Ubuntu 26.04.1 LTS |
| Ядро (`uname -r`) | 7.0.0-48-generic |
| Архітектура (`uname -m`) | aarch64 |
| `systemd-detect-virt` | qemu |
| vCPU / RAM / диск | 2 / 4 ГБ / 20 ГБ |
| Адреса VM | 192.168.252.3 |

## Як підключитися

```bash
ssh ubuntu@192.168.252.3
# або через ~/.ssh/config: ssh devops (окремий ключ id_ed25519_devops_vm)
```

## Чому цей гіпервізор

Multipass — основний варіант курсу: одна команда на будь-якій ОС, cloud image + cloud-init
як в EC2. На Mac з Apple Silicon працює нативно з образом arm64.

## Що побачив зсередини VM

- Диски (`lsblk -d`): `sda` 20G — кореневий диск через virtio-scsi (тому `sd*`, а не `vd*`);
  `vda` 54K — seed-диск cloud-init (NoCloud, read-only).
- virtio-пристрої (`lspci | grep -i virtio`): Virtio network device, Virtio SCSI, Virtio block device.
- `systemd-detect-virt` = `qemu`: на macOS Multipass запускає QEMU поверх Hypervisor.framework, KVM тут немає.

## Знімок і відкат (завдання з зірочкою)

1. `multipass stop devops` → `multipass snapshot devops --name clean` → `multipass start devops`.
2. Зламав: `rm ~/.bashrc` — файл зник.
3. `multipass stop devops` → `multipass restore devops.clean` → `multipass start devops`.
4. `~/.bashrc` повернувся — VM відкотилась до стану знімка.

Знімок зберігається поруч із диском VM, тож це не бекап: помре диск — помре і знімок.
