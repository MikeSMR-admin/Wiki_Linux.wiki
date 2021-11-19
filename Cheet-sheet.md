Команды Linux

* `df -i /dev/sda` - посмотреть количество inodes

***
Файловые системы Linux
* `sudo mkfs.btrfs /dev/sdc -L single_drive` - установка BTRFS на одно устройство
* `sudo mkfs.btrfs /dev/sdc /dev/sdd -L double_drive` - установка BTRFS с нескольких устройств
* `sudo mkfs.btrfs /dev/sdc /dev/sdd -d raid1 -m raid1 -L raid1_drive` - установка ФС BTRFS с указанием профиля