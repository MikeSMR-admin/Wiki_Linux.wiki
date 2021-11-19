Команды Linux

Дисковые системы
* `df -i /dev/sda` - Посмотреть количество inodes
* `df -hT` - Посмотреть подключенные диски с выводом информации о размере и свободном пространстве

***
Файловые системы
* `sudo mkfs.btrfs /dev/sdc -L single_drive` - установка BTRFS на одно устройство
* `sudo mkfs.btrfs /dev/sdc /dev/sdd -L double_drive` - установка BTRFS с нескольких устройств
* `sudo mkfs.btrfs /dev/sdc /dev/sdd -d raid1 -m raid1 -L raid1_drive` - установка ФС BTRFS с указанием профиля

GREP
* `grep -e 'Class 1' -e Todd Students.txt` - ПОИСК ПО НЕСКОЛЬКИМ ПАРАМЕТРАМ