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
























На всякий

<img width="632" height="189" alt="image" src="https://github.com/user-attachments/assets/965c7346-f191-439b-bc96-41142d035149" />
