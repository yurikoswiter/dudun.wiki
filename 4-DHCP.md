Устанавливаем DHCP сервер, при необходимости:

    apt install isc-dhcp-server -y

Будет много красных строк, не пугаемся, это служба пыталась запуститься, но без правильной настройки конфига она не запустится.

Переходим в

    nano /etc/default/isc-dhcp-server

и в строчке INTERFACESv4= прописываем интерфейс, КОТОРЫЙ ИДЕТ В СТОРОНУ HQ-CLI!! ().


    subnet 192.168.200.0 netmask 255.255.255.240 {
    range 192.168.200.2 192.168.200.14;
    option domain-name-servers 192.168.100.2;
    option domain-name "au-team-irpo";
    option routers 192.168.200.1;
    default-lease-time 600;
    max-lease-time 7200;
    }