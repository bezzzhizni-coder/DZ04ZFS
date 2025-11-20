# DZ04ZFS
> 1. Определить алгоритм с наилучшим сжатием:  
 Определить какие алгоритмы сжатия поддерживает zfs (gzip, zle, lzjb, lz4);  
 создать 4 файловых системы на каждой применить свой алгоритм сжатия;  
 для сжатия использовать либо текстовый файл, либо группу файлов.  
> 2. Определить настройки пула.  
 С помощью команды zfs import собрать pool ZFS.  
 Командами zfs определить настройки   
    - размер хранилища;  
    - тип pool;  
    - значение recordsize;  
    - какое сжатие используется;  
    - какая контрольная сумма используется.  
> 3. Работа со снапшотами:  
скопировать файл из удаленной директории;  
восстановить файл локально. zfs receive;  
найти зашифрованное сообщение в файле secret_message.  
```
root@testsrv:/home/gor# lsblk
NAME                      MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
loop0                       7:0    0 50,9M  1 loop /snap/snapd/25577
loop1                       7:1    0 63,8M  1 loop /snap/core20/2682
loop2                       7:2    0 73,9M  1 loop /snap/core22/2139
sda                         8:0    0   16G  0 disk
├─sda1                      8:1    0    1M  0 part
├─sda2                      8:2    0  1,8G  0 part /boot
└─sda3                      8:3    0 14,2G  0 part
  └─ubuntu--vg-ubuntu--lv 252:0    0   10G  0 lvm  /
sdb                         8:16   0   10G  0 disk
sdc                         8:32   0    2G  0 disk
sdd                         8:48   0    1G  0 disk
sde                         8:64   0    1G  0 disk
sr0                        11:0    1  3,1G  0 rom


root@testsrv:/home/gor# apt install zfsutils-linux
Чтение списков пакетов… Готово
Построение дерева зависимостей… Готово
Чтение информации о состоянии… Готово
Будут установлены следующие дополнительные пакеты:
  libnvpair3linux libuutil3linux libzfs4linux libzpool5linux zfs-zed
Предлагаемые пакеты:
  nfs-kernel-server samba-common-bin zfs-initramfs | zfs-dracut
Следующие НОВЫЕ пакеты будут установлены:
  libnvpair3linux libuutil3linux libzfs4linux libzpool5linux zfs-zed
  zfsutils-linux
Обновлено 0 пакетов, установлено 6 новых пакетов, для удаления отмечено 0 пакетов, и 26 пакетов не обновлено.
Необходимо скачать 2 355 kB архивов.
После данной операции объём занятого дискового пространства возрастёт на 7 399 kB.
Хотите продолжить? [Д/н] y



