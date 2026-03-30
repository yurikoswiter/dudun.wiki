ПРОПИСЫВАЕМ ПРАВИЛО НА ISP, HQ-RTR и BR-RTR

Добавим правило для NAT в nftables.conf

`nano /etc/nftables.conf`

Указываем интерфейс, смотрящий в сторону Интернета (ens192)

<img width="553" height="386" alt="image" src="https://github.com/user-attachments/assets/611493a8-0ba5-4aec-82fb-2c538d6a4fc7" />

    table inet nat {
    chain POSTROUTING {
    type nat hook postrouting priority srcnat;
    oifname "ens192" masquerade
    }
    }

(Tab где нужно расставить не забываем)

    systemctl enable nftables
 - добавление службы в автозапуск

    systemctl start nftables
 - включение службы

Не забываем про переадресацию пакетов `nano /etc/sysctl.conf`
