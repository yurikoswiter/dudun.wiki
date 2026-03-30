Настройку делаем на HQ-SRV

Скачиваем пакет bind9

    apt install bind9 -y

## Основная конфигурация

    nano /etc/bind/named.conf.options

<img width="799" height="427" alt="image" src="https://github.com/user-attachments/assets/dfb623cb-ec73-477d-a1bc-579895ca63c2" />

    forwsrders { 8.8.8.8; };
    listen-on port 53 { any; };

.

    dnssec-validation no;

    allow-query { any; };

    listen-on-v6 { none; };
    };

## Обозначение зон

    nano /etc/bind/named.conf.default-zones

Удаляем или комментируем имеющиеся зоны и добавляем свои.






