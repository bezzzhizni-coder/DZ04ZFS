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
root@testsrv:/home/gor# 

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

root@testsrv:/home/gor# zpool destroy testpool3
root@testsrv:/home/gor# zpool create pool01 /dev/sdb /dev/sdc
root@testsrv:/home/gor# zpool create pool02 /dev/sdd /dev/sde
root@testsrv:/home/gor# zpool create pool03 /dev/sdf /dev/sdg
root@testsrv:/home/gor# zpool create pool04 /dev/sdh /dev/sdi

root@testsrv:/home/gor# zfs set compression=lzjb pool01
root@testsrv:/home/gor# zfs set compression=lz4 pool02
root@testsrv:/home/gor# zfs set compression=gzip-9 pool03
root@testsrv:/home/gor# zfs set compression=zle pool04
root@testsrv:/home/gor# zpool list
NAME     SIZE  ALLOC   FREE  CKPOINT  EXPANDSZ   FRAG    CAP  DEDUP    HEALTH  ALTROOT
pool01   960M   122K   960M        -         -     0%     0%  1.00x    ONLINE  -
pool02   960M   122K   960M        -         -     0%     0%  1.00x    ONLINE  -
pool03   960M   144K   960M        -         -     0%     0%  1.00x    ONLINE  -
pool04   960M   138K   960M        -         -     0%     0%  1.00x    ONLINE  -
root@testsrv:/home/gor# zfs get all | grep compression
pool01  compression           lzjb                       local
pool02  compression           lz4                        local
pool03  compression           gzip-9                     local
pool04  compression           zle                        local

root@testsrv:/home/gor# for i in {1..4}; do wget -P /pool0$i https://gutenberg.org/cache/epub/2600/pg2600.converter.log; done
--2025-11-20 12:52:02--  https://gutenberg.org/cache/epub/2600/pg2600.converter.log
Resolving gutenberg.org (gutenberg.org)... 152.19.134.47, 2610:28:3090:3000:0:bad:cafe:47
Connecting to gutenberg.org (gutenberg.org)|152.19.134.47|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 41189447 (39M) [text/plain]
Saving to: ‘/pool01/pg2600.converter.log’

root@testsrv:/home/gor# ls -l /pool0*
/pool01:
total 22114
-rw-r--r-- 1 root root 41189447 ноя  2 08:31 pg2600.converter.log

/pool02:
total 18015
-rw-r--r-- 1 root root 41189447 ноя  2 08:31 pg2600.converter.log

/pool03:
total 10970
-rw-r--r-- 1 root root 41189447 ноя  2 08:31 pg2600.converter.log

/pool04:
total 40252
-rw-r--r-- 1 root root 41189447 ноя  2 08:31 pg2600.converter.log

root@testsrv:/home/gor# zfs list
NAME     USED  AVAIL  REFER  MOUNTPOINT
pool01  21.7M   810M  21.6M  /pool01
pool02  17.7M   814M  17.6M  /pool02
pool03  10.9M   821M  10.7M  /pool03
pool04  39.5M   793M  39.3M  /pool04


root@testsrv:/home/gor# wget -O archive.tar.gz --no-check-certificate 'https://drive.usercontent.google.com/download?id=1MvrcEp-WgAQe57aDEzxSRalPAwbNN1Bb&export=download'
--2025-11-20 13:00:45--  https://drive.usercontent.google.com/download?id=1MvrcEp-WgAQe57aDEzxSRalPAwbNN1Bb&export=download
Resolving drive.usercontent.google.com (drive.usercontent.google.com)... 74.125.131.132, 2a00:1450:4010:c0e::84
Connecting to drive.usercontent.google.com (drive.usercontent.google.com)|74.125.131.132|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 2427 (2,4K) [text/html]
Saving to: ‘archive.tar.gz’

root@testsrv:/home/gor# tar -xzvf archive.tar.gz

gzip: stdin: not in gzip format
tar: Child returned status 1
tar: Error is not recoverable: exiting now
root@testsrv:/home/gor# file archive.tar.gz
archive.tar.gz: HTML document, ASCII text, with very long lines (2427), with no line terminators
```
> ошибка, это не архив
```
root@testsrv:/home/gor# wget -O otus_task2.file --no-check-certificate https://drive.usercontent.google.com/download?id=1wgxjih8YZ-cqLqaZVa0lA3h3Y029c3oI&export=download
[1] 5517
root@testsrv:/home/gor#
Redirecting output to ‘wget-log’.

[1]+  Done                    wget -O otus_task2.file --no-check-certificate https://drive.usercontent.google.com/download?id=1wgxjih8YZ-cqLqaZVa0lA3h3Y029c3oI

root@testsrv:/home/gor# zfs receive pool01/test@today < otus_task2.file

root@testsrv:/pool01/test/task1/file_mess# cat secret_message
https://otus.ru/lessons/linux-hl/
```
```
root@testsrv:/pool01/test# df -T
Filesystem                        Type  1K-blocks    Used Available Use% Mounted on
tmpfs                             tmpfs    401032    1256    399776   1% /run
/dev/mapper/ubuntu--vg-ubuntu--lv ext4   10218772 6358380   3319720  66% /
tmpfs                             tmpfs   2005156       0   2005156   0% /dev/shm
tmpfs                             tmpfs      5120       0      5120   0% /run/lock
/dev/sda2                         ext4    1768056  112116   1547808   7% /boot
tmpfs                             tmpfs    401028      16    401012   1% /run/user/1000
pool01                            zfs      848896   22144    826752   3% /pool01
pool02                            zfs      851840   18048    833792   3% /pool02
pool03                            zfs      851712   11008    840704   2% /pool03
pool04                            zfs      851840   40320    811520   5% /pool04
pool03/wood                       zfs      840832     128    840704   1% /pool03/wood
pool01/test                       zfs      829312    2560    826752   1% /pool01/test
```
