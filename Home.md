Welcome to the Alt_Linux_- wiki!
Создание LVM-томов ТОЛЬКО ПРИ СОЗДАНИИ СИСТЕМЫ


Sudo прописывать в etc для пользователей /etc/sudoers
user_list host_list=effective_user_list tag_list command_list
user ALL=(ALL) NOPASSWD: ALL


ssh-keygen
ssh-copy-id username@remote_host
Это означает, что ваш локальный компьютер не распознает удаленный хост. Это произойдет при первом подключении к новому хосту.
Введите «yes» и нажмите ENTER, чтобы продолжить.
Затем утилита проведет сканирование локальной учетной записи для поиска ранее созданного ключа id_rsa.pub.
Когда ключ будет найден, вам будет предложено ввести пароль учетной записи удаленного пользователя
Введите пароль (для безопасности вводимый текст не будет отображаться) и нажмите ENTER. Утилита подключится к учетной записи на удаленном хосте, используя указанный вами пароль.
Затем содержимое ключа ~/.ssh/id_rsa.pub будет скопировано в основной каталог ~/.ssh удаленной учетной записи в файл с именем authorized_keys
Если вы не указывали пароль для своего закрытого ключа, вы войдете в систему немедленно.
Если вы указали парольную фразу для закрытого ключа при его создании, вам нужно будет ввести ее сейчас.
После этого для вас будет создан новый сеанс подключения через оболочку с учетной записью на удаленной системе


NAT

iptables -t nat -A POSTROUTING -s 100.64.0.0/10 -j SNAT --to <pool_start_addr>-<pool_end_addr> --persisten
<i_if>, <o_if> — это сетевые интерфейсы, через которые проходит трафик, реально их может быть больше двух. <pool_addr_start>,
<pool_addr_end> — начальный и конечный адрес диапазона «белых» адресов.

net.ipv4.ip_forward = 1
net.ipv4.ip_local_port_range = 8192 65535

net.netfilter.nf_conntrack_generic_timeout = 300
net.netfilter.nf_conntrack_tcp_timeout_syn_sent = 60
net.netfilter.nf_conntrack_tcp_timeout_syn_recv = 60
net.netfilter.nf_conntrack_tcp_timeout_established = 600
net.netfilter.nf_conntrack_tcp_timeout_fin_wait = 60
net.netfilter.nf_conntrack_tcp_timeout_close_wait = 45
net.netfilter.nf_conntrack_tcp_timeout_last_ack = 30
net.netfilter.nf_conntrack_tcp_timeout_time_wait = 120
net.netfilter.nf_conntrack_tcp_timeout_close = 10
net.netfilter.nf_conntrack_tcp_timeout_max_retrans = 300
net.netfilter.nf_conntrack_tcp_timeout_unacknowledged = 300
net.netfilter.nf_conntrack_udp_timeout = 30
net.netfilter.nf_conntrack_udp_timeout_stream = 60
net.netfilter.nf_conntrack_icmpv6_timeout = 30
net.netfilter.nf_conntrack_icmp_timeout = 30
net.netfilter.nf_conntrack_events_retry_timeout = 15
net.netfilter.nf_conntrack_checksum=0


DHCP

sudo apt-get install isc-dhcp-server
sudo nano /etc/dhcp/dhcpd.conf
Настройка
sudo service isc-dhcp-server start
sudo service isc-dhcp-server status



DNS

sudo apt-get install dnsmasq --> ошибки
sudo apt-get install resolvconf
Пакет resolvconf устанавливается для того, чтобы в файл /etc/resolv.conf при перезапуске компьютера автоматически записывалась строчка nameserver 127.0.0.1.
Эта строчка показывает, по какому адресу необходимо выполнить DNS-запросы для определения IP адресов доменов.
sudo apt-get install net-tools (НЕОБЯЗАТЕЛЬНО)
sudo nano /etc/dnsmasq.conf

1. no-resolv (Выкл. загрузки настр. из resolv.conf и набор из dnsmasq.conf)
2. server=8.8.8.8 (Сам DNS. В прим. DNS Google)
3. listen-address=0.0.0.0 (Позволяет осуществлять запросы к Dnsmasq'у с др. хостов)
4. bind-interfaces (Задаёт режим, при котором Dnsmasq не осуществляет привязку к интерфейсам, по которым не должна осуществляться обработка запросов.
Без этой настройки в предлагаемом варианте конфигурации сервер не работает.)
Добавьте в файл /etc/hosts необходимые домены и их IP адреса.
sudo nano /etc/hosts
Например:
1.2.3.4 myserver.tst

Настройка используемых DNS-серверов на клиентах


SQL

sudo apt-get install postgresql(16) postgresql(16)-contrib
sudo systemctl start postgresql.service
sudo -i -u postgres
psql (выход \q)
createdb DATABASE
pgbench -i [other-options] dbname


HAproxy

sudo apt-get install haproxy
sudo systemctl enable haproxy.service
sudo systemctl start haproxy.service
sudo systemctl status haproxy.service
sudo nano /etc/haproxy/haproxy.cfg
найдите строку log 127.0.0.1 local2 и закомментируйте ее, добавив символ # в начало строки, как показано в следующем примере.
Теперь добавьте строку сразу после закомментированной строки со следующим содержимым:  log         /dev/log local0
Весь отредактированный вами раздел /etc/haproxy/haproxy.cfg должен содержать следующие строки: 
#log         127.0.0.1 local2
 log         /dev/log local0
sudo mkdir /var/lib/haproxy/dev
sudo systemctl restart haproxy.service
sudo nano /etc/rsyslog.d/99-haproxy.conf
 $AddUnixListenSocket /var/lib/haproxy/dev/log

 # Send HAProxy messages to a dedicated logfile
 :programname, startswith, "haproxy" {
   /var/log/haproxy.log
   stop
 }
getenforce
sudo systemctl restart rsyslog
