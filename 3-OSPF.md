## HQ-RTR

Устанавливаем, при необходимости, frr.

    apt install frr -y

Далее, включаем OSPF, поменяв значение "no" на "yes".

    nano /etc/frr/daemons

<img width="731" height="362" alt="image" src="https://github.com/user-attachments/assets/f5add502-63e1-4ae4-b9ac-faf4ddde64a4" />

Добавляем frr в автозагрузку.

    systemctl enable frr

Перезагружаем frr.

    systemctl restart frr

Зайдем в frr, введя команду 

    vtysh

Далее, переходим в 

    conf t

пропишем 

    ip forwarding

и затем в 

    router ospf

Прописываем следующие команды:

    passive-interface default

.

    network 192.168.100.0/26 area 0

.

    network 192.168.200.0/28 area 0

.

    network 10.10.0.0/30 area 0

.

    area 0 authentication

.

    exit

.

    interface tun1

.

    no ip ospf network broadcast

.

    no ip ospf passive

.

    ip ospf authentication

.

    ip ospf authentication-key password

.

    exit

.

    do write 

 ЭТО САМОЕ ГЛАВНОЕ, ОНА СОХРАНЯЕТ КОНФИГ. БЕЗ НЕЕ БУДЕТ СБРОС ВЫШЕУПОМЯНУТЫХ КОМАНД

Выходим из frr командой `exit` и перезапускаем службу

    systemctl restart frr




















На всякий

<img width="632" height="189" alt="image" src="https://github.com/user-attachments/assets/965c7346-f191-439b-bc96-41142d035149" />
