# МДК 02.02 · Практика и теория

По единому бланку заданий и гайду Демо 2027, версия 1.0.3 Build 4. Параметры стенда сверяйте с заданием. Все команды предназначены для учебных ВМ. Начните с подготовки.

## Оглавление

- [Подготовка · Подготовка стенда](#p00)
- [Комплекс 01 · Обратный прокси Nginx](#p01)
- [Комплекс 02 · Apache, PHP и MariaDB](#p02)
- [Комплекс 03 · Вход в домен и Firefox ESR](#p03)
- [Комплекс 04 · Сетевой каталог NFS](#p04)
- [Комплекс 05 · OSPF и проверка соседей](#p05)
- [Комплекс 06 · Синхронизация Chrony](#p06)
- [Комплекс 07 · Nginx через Ansible](#p07)
- [Комплекс 08 · SSH на порту 2222](#p08)
- [Комплекс 09 · Импорт в Samba AD](#p09)
- [Комплекс 10 · Печать в PDF через CUPS](#p10)
- [Комплекс 11 · Установка и обновление ПО](#p11)
- [Комплекс 12 · Профиль AppArmor для Nginx](#p12)
- [Комплекс 13 · GRE между офисами](#p13)
- [Комплекс 14 · Обновление и откат Debian](#p14)
- [Комплекс 15 · Writer для файлов DOCX](#p15)
- [Комплекс 16 · Доступ к xrdp только с PC-1](#p16)
- [Комплекс 17 · Приложение в Docker Compose](#p17)
- [Комплекс 18 · Две версии Яндекс Браузера](#p18)
- [Комплекс 19 · Мониторинг atop и htop](#p19)
- [Комплекс 20 · Два ПК через Ansible](#p20)
- [Комплекс 21 · DHCP и резервация адреса](#p21)
- [Комплекс 22 · ClamAV и карантин](#p22)
- [Комплекс 23 · dnsmasq и cron через Ansible](#p23)
- [Комплекс 24 · Профиль RDP в Remmina](#p24)
- [Комплекс 25 · Передача файлов по SFTP](#p25)
- [Комплекс 26 · VLAN в Open vSwitch](#p26)
- [Комплекс 27 · Семь копий rsnapshot](#p27)
- [Комплекс 28 · Перенос профиля с rsync](#p28)
- [Комплекс 29 · Свой центр сертификации и HTTPS](#p29)
- [Комплекс 30 · Защита SSH через fail2ban](#p30)
- [Вопрос 01 · Запуск программ в Linux](#t01)
- [Вопрос 02 · Удалённые рабочие столы](#t02)
- [Вопрос 03 · ISO, диск и эталон](#t03)
- [Вопрос 04 · Доменная и локальная запись](#t04)
- [Вопрос 05 · Шифрование LUKS](#t05)
- [Вопрос 06 · Тестирование обновлений](#t06)
- [Вопрос 07 · Перенос домашнего каталога](#t07)
- [Вопрос 08 · Образы и контейнеры](#t08)
- [Вопрос 09 · Inventory и playbook](#t09)
- [Вопрос 10 · Коммутация и VLAN](#t10)
- [Вопрос 11 · Маршрутизация и OSPF](#t11)
- [Вопрос 12 · Жизненный цикл компьютера](#t12)
- [Вопрос 13 · Пользовательское состояние](#t13)
- [Вопрос 14 · Нагрузка и процессы](#t14)
- [Вопрос 15 · Файлы, печать и время](#t15)
- [Вопрос 16 · Жизненный цикл приложения](#t16)
- [Вопрос 17 · Ansible на рабочих местах](#t17)
- [Вопрос 18 · Zero Touch Installation](#t18)
- [Вопрос 19 · Приёмка приложения](#t19)
- [Вопрос 20 · Инкапсуляция GRE](#t20)
- [Вопрос 21 · RAID и резервные копии](#t21)
- [Вопрос 22 · Инвентаризация](#t22)
- [Вопрос 23 · Минимальные привилегии](#t23)
- [Вопрос 24 · Защита рабочей станции](#t24)
- [Вопрос 25 · DHCP и DNS](#t25)
- [Вопрос 26 · Веб-доступ и прокси](#t26)
- [Вопрос 27 · Сертификаты и HTTPS](#t27)
- [Вопрос 28 · SSH и графический доступ](#t28)
- [Вопрос 29 · Готовность рабочего места](#t29)
- [Вопрос 30 · Загрузка по PXE](#t30)

<a id="p00"></a>

## Подготовка · Подготовка стенда

### Как пользоваться гайдом

Выбери свой номер в разделе «Практика». Каждый комплекс — самостоятельный билет. Номера вопросов в теории независимы. Ссылки внизу ведут к связанным темам. Для поиска по всем материалам нажми /.

> **Важно**  
> Работай в изолированной лаборатории Debian 13. Перед изменениями сделай снимок, сохрани текущие конфиги и открой консоль PNETLab. Примеры с записью в файл рассчитаны на чистый узел. Учебные пароли из бланка не используй на реальных системах.

Команды выполняй в Bash от root, если не указано иначе. Для перехода из обычной записи введи su - и пароль администратора. Для возврата используй exit. Скопируй один блок целиком, дождись результата и только потом переходи дальше. Строки между &lt;&lt;'EOF' и EOF создают файл автоматически. В nano сохрани изменения через Ctrl+O, Enter и выйди через Ctrl+X.

### Адреса из бланка и допущения

SRV-1 — 10.20.10.10, в заданиях с DHCP это также DNS. SRV-2 — 10.30.10.10, в № 09 здесь работает Samba AD. PC-1 — 10.20.20.5/28, шлюз 10.20.20.1. Для RTR-1 и RTR-2 заданы внешние адреса 172.20.1.2 и 172.20.2.2, в GRE — 10.255.0.1 и 10.255.0.2.

Пример адресации для случая, когда преподаватель не дал другую схему. Серверные сети /24 со шлюзами .1, PC-2 — 10.20.20.6/28, EDGE-1 со стороны RTR-1 — 172.20.1.1. Между RTR-2 и FW-1 сеть 10.30.0.0/30 (.1 и .2). Управление — 10.20.99.0/29. Сверь значения, имена портов и имена пользователей перед вставкой.

Из Демо взята последовательность настройки. Примерное соответствие ролей — ISP → EDGE-1, HQ-RTR → RTR-1, HQ-SRV → SRV-1, HQ-CLI → PC-1, BR-RTR → RTR-2, BR-FW → FW-1, BR-SRV → SRV-2. В бланке другой домен и другие сети. Не переноси параметры au-team.irpo.

### Проверка сети до установки пакетов

**Каждый узел · консоль**

```bash
hostname
ip -br link
ip -br address
ip route
cat /etc/resolv.conf
```

Если стенд пустой, в PNETLab соедини cloud_nat с внешним портом EDGE-1. Два других порта ведут к RTR-1 и RTR-2. Сначала добейся адреса по DHCP и default route на самом EDGE-1. На LAN подключи SRV-1 и PC-1 к RTR-1, а SRV-2 через FW-1 к RTR-2. При отдельном SW1 настрой его access и trunk согласно № 26.

**EDGE-1 · только если WAN управляет NetworkManager**

```bash
nmcli device status
nmcli connection show
```

**В интерфейсе**  
В графическом редакторе соединений выбери профиль порта к cloud_nat → IPv4 → Автоматически (DHCP). Переподключи профиль. Для ifupdown вместо этого укажи auto ИМЯ и iface ИМЯ inet dhcp в /etc/network/interfaces, затем подними интерфейс через ifup. Один порт должен обслуживать один сетевой менеджер.

**EDGE-1 · затем остальные узлы**

```bash
ip route get 1.1.1.1
ping -c 3 1.1.1.1
getent hosts deb.debian.org
```

Если нет маршрута на EDGE-1, проверь соединение с cloud_nat, состояние порта и аренду. Замена DNS не создаёт маршрут. Когда IP доступен, а имя нет, проверь DNS. ICMP может фильтроваться, окончательная проверка — успешный apt update.

### Пример маршрутов для учебной схемы

Назначь статические адреса через настройки IPv4 соответствующих профилей. Для сети 172.20.1.0/24 задай EDGE-1 адрес .1, RTR-1 адрес .2 и шлюз .1. Для 172.20.2.0/24 аналогично на EDGE-1 и RTR-2. На внутренних портах шлюз по умолчанию не задавай. FW-1 выходит через 10.30.0.1. На конечных ПК и серверах укажи адреса и шлюзы из раздела об адресах выше. Для № 21 PC-1 переведи на DHCP.

**EDGE-1, RTR-1, RTR-2, FW-1 · на каждом**

```bash
printf 'net.ipv4.ip_forward=1\n' > /etc/sysctl.d/90-campus.conf
sysctl -p /etc/sysctl.d/90-campus.conf
```

**EDGE-1 · обратные маршруты**

```bash
ip route replace 10.20.10.0/24 via 172.20.1.2
ip route replace 10.20.20.0/28 via 172.20.1.2
ip route replace 10.30.0.0/30 via 172.20.2.2
ip route replace 10.30.10.0/24 via 172.20.2.2
```

**RTR-2 · если сервер за FW-1 и ещё нет OSPF**

```bash
ip route replace 10.30.10.0/24 via 10.30.0.2
```

**EDGE-1 · только при отсутствии NAT, один раз**

```bash
WAN=$(ip -4 route show default | awk 'NR==1 {print $5}')
ip link show "$WAN" && nft -f - <<EOF
table ip campus_nat {
  chain postrouting {
    type nat hook postrouting priority srcnat; policy accept;
    oifname "$WAN" ip saddr { 172.20.1.0/24, 172.20.2.0/24, 10.20.0.0/16, 10.30.0.0/16 } masquerade
  }
}
EOF
```

NAT меняет адрес источника только при выходе в облако. Проверь nft list ruleset и разрешения forward для нужных потоков и ответов. Команды ip и nft временные. Для перезагрузки добавь маршруты в профили соединений и правила в действующий конфиг nftables без удаления других таблиц. Если nft отсутствует, установи nftables на EDGE-1 после проверки WAN.

### Репозитории и материалы

**Каждый узел · проверка APT**

```bash
grep -Rni 'cdrom:' /etc/apt/sources.list /etc/apt/sources.list.d 2>/dev/null
```

При запросе диска отключи только источник cdrom. В файле .list закомментируй его строку, в .sources добавь Enabled: no в соответствующий блок. Проверь наличие сетевого репозитория Debian 13 trixie.

**Узлы с доступом к репозиторию**

```bash
apt update
apt install -y curl dnsutils nano
```

В приложенных PDF нет установочных файлов. Для № 02, 09, 15, 17 и 18 возьми выданные преподавателем файлы. Если они на Additional.iso, подключи его как CD-ROM и проверь путь через lsblk. Для /dev/sr0 используй блок ниже. Сверь регистр имён и подкаталоги.

**Узел с подключённым учебным ISO**

```bash
mkdir -p /mnt/demo /root/Additional
mount -o ro /dev/sr0 /mnt/demo
cp -a /mnt/demo/. /root/Additional/
find /root/Additional -maxdepth 3 -type f
```

### Общая подготовка Ansible

Для № 07, 15, 20, 23 и 30 используй только нужные цели. Пример рассчитан на пользователя netuser с sudo. На SRV-1 нужен порт 2222 из № 08, на PC — 22. Если уже есть администратор, подставь его в inventory. Указанные права нужны для установки пакетов.

**Управляемый ПК или SRV-1**

```bash
apt install -y openssh-server sudo python3
id netuser || adduser netuser
usermod -aG sudo netuser
systemctl enable --now ssh
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

**SRV-2 · управляющий узел**

```bash
apt install -y ansible sshpass openssh-client
mkdir -p /root/lab
cd /root/lab
cat > hosts.ini <<'EOF'
[clients]
pc1 ansible_host=10.20.20.5 pcname=pc-1 login=student1
pc2 ansible_host=10.20.20.6 pcname=pc-2 login=student2
[servers]
srv1 ansible_host=10.20.10.10 ansible_port=2222
[all:vars]
ansible_user=netuser
ansible_python_interpreter=/usr/bin/python3
EOF
```

Сначала выполни нужное подключение ниже. Сравни отпечаток ключа с экраном целевого узла и подтверди только при совпадении. Флаг -k спрашивает пароль SSH, -K — пароль sudo. Для разных паролей запускай playbook отдельно по узлам с --limit.

**SRV-2 → PC-1**

```bash
ssh netuser@10.20.20.5 id
```

**SRV-2 → PC-2**

```bash
ssh netuser@10.20.20.6 id
```

**SRV-2 → SRV-1**

```bash
ssh -p 2222 netuser@10.20.10.10 id
```

**SRV-2 · пример для PC-2**

```bash
cd /root/lab
ansible -i hosts.ini pc2 -m ping -bkK
```

**Что показать на защите**  
Ответ pong подтверждает SSH, Python и повышение прав. При UNREACHABLE проверь порт, маршрут и ключ. При ошибке sudo проверь группы в новом сеансе. Для другой цели замени pc2 на pc1 или srv1.

Связанные темы — [Вопрос 29 · Готовность рабочего места](#t29) · [Вопрос 25 · DHCP и DNS](#t25) · [Комплекс 13 · GRE между офисами](#p13) · [Комплекс 26 · VLAN в Open vSwitch](#p26)

[К оглавлению](#оглавление)

<a id="p01"></a>

## Комплекс 01 · Обратный прокси Nginx

Nginx на EDGE-1 принимает запросы к двум именам. По заголовку Host он выбирает сервер. Пароль понадобится только для web.campus.test.

> **Важно**  
> Нужны два работающих сайта. В примере оба слушают порт 80. Если SRV-2 настроен по № 17, замени адрес второго proxy_pass на http://10.30.10.10:8080. Оба имени в DNS должны вести на EDGE-1.

### Этап 1

На EDGE-1 установите Nginx и направьте web.campus.test на SRV-1, а apps.campus.test — на SRV-2. 

**EDGE-1 · установка и проверка сайтов**

```bash
apt install -y nginx apache2-utils curl
curl -I http://10.20.10.10
curl -I http://10.30.10.10
```

Если нет ответа, сначала проверь маршрут и порт на сервере приложения. Для теста на PC-1 без DNS добавь через nano /etc/hosts одну строку с адресом EDGE-1 и обоими именами, например 172.20.1.1 web.campus.test apps.campus.test. Удали временную запись после проверки.

**EDGE-1 · два виртуальных сайта**

```bash
cat > /etc/nginx/sites-available/campus <<'EOF'
server {
    listen 80;
    server_name web.campus.test;
    location / {
        proxy_set_header Host $host;
        proxy_pass http://10.20.10.10;
    }
}
server {
    listen 80;
    server_name apps.campus.test;
    location / {
        proxy_set_header Host $host;
        proxy_pass http://10.30.10.10;
    }
}
EOF
ln -sfn /etc/nginx/sites-available/campus /etc/nginx/sites-enabled/campus
nginx -t && systemctl restart nginx
```

### Этап 2

Для web.campus.test включите вход по логину portaluser и паролю Portal#27. 

Введи учебный пароль Portal#27 дважды. Файл хранится вне каталога сайта. Команда sed добавит проверку в блок web. Выполни её один раз после создания конфига выше.

**EDGE-1 · пароль**

```bash
htpasswd -B -c /etc/nginx/campus.htpasswd portaluser
```

**EDGE-1 · доступ только для web**

```bash
chown root:www-data /etc/nginx/campus.htpasswd
chmod 640 /etc/nginx/campus.htpasswd
sed -i '/server_name web\.campus\.test;/a\    auth_basic "Campus";\n    auth_basic_user_file /etc/nginx/campus.htpasswd;' /etc/nginx/sites-available/campus
nginx -t && systemctl reload nginx
```

**PC-1 · проверка в терминале**

```bash
curl -I http://web.campus.test
curl -I http://apps.campus.test
curl -I -u portaluser http://web.campus.test
```

**Что показать на защите**  
Без пароля web возвращает 401, с верным паролем открывается сайт SRV-1. У apps нет запроса Basic. Ошибка 502 указывает на проблему связи с внутренним сайтом. Для отчёта покажи ответы и обе страницы. HTTP Basic без TLS годится только для этого стенда.

Связанные темы — [Вопрос 26 · Веб-доступ и прокси](#t26) · [Вопрос 27 · Сертификаты и HTTPS](#t27) · [Комплекс 02 · Apache, PHP и MariaDB](#p02) · [Комплекс 17 · Приложение в Docker Compose](#p17)

[К оглавлению](#оглавление)

<a id="p02"></a>

## Комплекс 02 · Apache, PHP и MariaDB

Apache принимает HTTP, PHP исполняет index.php, а MariaDB отвечает за таблицы. В бланке база называется appdb, а дамп — database.sql. Используй именно выданный дамп.

### Этап 1

На SRV-1 установите Apache, MariaDB и PHP и разместите подготовленное веб-приложение. 

**SRV-1 · проверка файлов и порта**

```bash
ls -l /root/Additional/web/
ss -ltnp 'sport = :80'
```

> **Важно**  
> Нужны index.php, logo.png и database.sql. Исправь путь при другом расположении. Если 80 уже занят Nginx, используй отдельный снимок для этого билета.

**SRV-1 · установка и файлы**

```bash
apt install -y apache2 mariadb-server php libapache2-mod-php php-mysql
systemctl enable --now apache2 mariadb
install -m 644 /root/Additional/web/logo.png /var/www/html/
install -m 640 -g www-data /root/Additional/web/index.php /var/www/html/
if test -f /var/www/html/index.html; then mv -n /var/www/html/index.html /root/index.apache.orig; fi
```

### Этап 2

Создайте базу appdb, импортируйте файл database.sql и откройте приложение с PC-1. 

На чистой базе создай отдельного пользователя. Замени пример пароля и используй то же значение в PHP. Перед импортом проверь, нет ли в дампе USE с другим именем базы.

**SRV-1 · SQL через оболочку**

```bash
mariadb <<'SQL'
CREATE DATABASE appdb CHARACTER SET utf8mb4;
CREATE USER 'appuser'@'localhost' IDENTIFIED BY 'DemoOnly_27';
GRANT ALL PRIVILEGES ON appdb.* TO 'appuser'@'localhost';
SQL
mariadb appdb < /root/Additional/web/database.sql
mariadb -e 'SHOW TABLES FROM appdb'
nano /var/www/html/index.php
```

**В интерфейсе**  
В существующих переменных подключения задай сервер localhost, имя appuser, выбранный пароль и базу appdb. Сохрани файл. Не показывай пароль на снимке.

**SRV-1 · синтаксис**

```bash
php -l /var/www/html/index.php
apache2ctl configtest && systemctl restart apache2
```

**PC-1**

```bash
curl -I http://10.20.10.10/
```

**Что показать на защите**  
Открой http://10.20.10.10/ в браузере. Покажи логотип и данные из таблицы. Если видишь 500, проверь tail -n 30 /var/log/apache2/error.log и параметры подключения.

Связанные темы — [Вопрос 16 · Жизненный цикл приложения](#t16) · [Вопрос 26 · Веб-доступ и прокси](#t26) · [Комплекс 01 · Обратный прокси Nginx](#p01)

[К оглавлению](#оглавление)

<a id="p03"></a>

## Комплекс 03 · Вход в домен и Firefox ESR

Для доменного входа сначала нужны действующий контроллер CAMPUS.TEST, корректные часы и DNS. Для второй части нужен сайт с сертификатом из № 29 либо готовый учебный HTTPS-сайт.

### Этап 1

Подключите PC-1 к домену CAMPUS.TEST и установите Firefox ESR. 

**PC-1 · диагностика**

```bash
apt install -y realmd sssd-ad sssd-tools adcli libnss-sss libpam-sss samba-common-bin krb5-user dnsutils firefox-esr
ip -br a
cat /etc/resolv.conf
timedatectl
dig @10.20.10.10 +short SRV _ldap._tcp.dc._msdcs.campus.test
realm discover campus.test
```

При запросе области Kerberos введи CAMPUS.TEST. Через DHCP должен приходить DNS 10.20.10.10. Если AD на SRV-2, сервер DNS на SRV-1 должен обслуживать зону AD либо пересылать запросы campus.test на 10.30.10.10. Для dnsmasq добавь server=/campus.test/10.30.10.10 в /etc/dnsmasq.conf и выполни dnsmasq --test && systemctl restart dnsmasq. Запись самого сайта в этом случае создай в зоне AD. При пустом ответе SRV исправь DNS до присоединения.

**PC-1 · введи пароль администратора домена**

```bash
realm join --client-software=sssd -U Administrator campus.test
```

**PC-1 · создание домашнего каталога при входе**

```bash
pam-auth-update --enable mkhomedir
systemctl restart sssd
realm list
id administrator@campus.test
```

### Этап 2

Добавьте корневой сертификат учебного центра в браузер и откройте https://web.campus.test без предупреждения. 

**В интерфейсе**  
В обычном сеансе открой Firefox → Настройки → Приватность и защита → Сертификаты → Просмотр сертификатов → Центры сертификации → Импортировать. Выбери проверенный campus-ca.crt и разреши доверие для идентификации сайтов. Закрой и заново открой браузер.

**PC-1 · проверка имени**

```bash
getent hosts web.campus.test
```

**Что показать на защите**  
Войди доменным пользователем, импортируй CA именно в его профиль и открой https://web.campus.test. Покажи realm list, whoami и сведения о сертификате без предупреждения. При несовпадении имени проверь SAN. Исключение безопасности не добавляй.

Связанные темы — [Вопрос 04 · Доменная и локальная запись](#t04) · [Вопрос 27 · Сертификаты и HTTPS](#t27) · [Комплекс 09 · Импорт в Samba AD](#p09) · [Комплекс 21 · DHCP и резервация адреса](#p21) · [Комплекс 29 · Свой центр сертификации и HTTPS](#p29)

[К оглавлению](#оглавление)

<a id="p04"></a>

## Комплекс 04 · Сетевой каталог NFS

Сервер экспортирует каталог одному IP. На клиенте systemd подключает его при первом обращении. Для записи через NFS с AUTH_SYS важны числовые UID и GID.

### Этап 1

На SRV-1 установите NFS-сервер и откройте для PC-1 общий каталог /srv/shared. 

**PC-1 · обычный пользователь**

```bash
id
ip -br a
```

Пример предполагает PC-1 с адресом 10.20.20.5 и пользователя с UID и GID 1000. Сверь оба числа с выводом id и замени в команде ниже.

**SRV-1**

```bash
apt install -y nfs-kernel-server
install -d -o 1000 -g 1000 -m 2770 /srv/shared
echo '/srv/shared 10.20.20.5(rw,sync,no_subtree_check,root_squash)' > /etc/exports.d/campus.exports
systemctl enable --now nfs-kernel-server
exportfs -rav
exportfs -v
```

### Этап 2

Настройте автоматическое подключение каталога на PC-1 и проверьте чтение и запись файла. 

**PC-1 · root**

```bash
apt install -y nfs-common
mkdir -p /mnt/shared
grep -qE '[[:space:]]/mnt/shared[[:space:]]' /etc/fstab || echo '10.20.10.10:/srv/shared /mnt/shared nfs defaults,_netdev,nofail,x-systemd.automount 0 0' >> /etc/fstab
systemctl daemon-reload
systemctl start mnt-shared.automount
```

**PC-1 · обычный пользователь**

```bash
echo "NFS $(date)" > /mnt/shared/pc1.txt
cat /mnt/shared/pc1.txt
findmnt -T /mnt/shared/pc1.txt
```

**SRV-1**

```bash
cat /srv/shared/pc1.txt
```

**Что показать на защите**  
Покажи одинаковый текст на двух узлах и источник монтирования. При Permission denied сравни id и ls -ldn /srv/shared. root_squash ограничивает сетевой root, поэтому запись проверяют от владельца.

Связанные темы — [Вопрос 07 · Перенос домашнего каталога](#t07) · [Вопрос 13 · Пользовательское состояние](#t13) · [Вопрос 15 · Файлы, печать и время](#t15)

[К оглавлению](#оглавление)

<a id="p05"></a>

## Комплекс 05 · OSPF и проверка соседей

Вариант по схеме Демо с адресами бланка. RTR-1 и RTR-2 связаны через gre1 из № 13, RTR-2 и FW-1 — через 10.30.0.0/30. В примере SRV-2 находится за FW-1. Если схема другая, укажи фактические сети и имена интерфейсов.

> **Важно**  
> Для этого билета подними только туннель из этапа 1 № 13. Статические маршруты к тем же LAN могут скрыть маршруты OSPF. Убедись, что GRE работает и FW-1 видит RTR-2.

### Этап 1

Установите FRR на RTR-1, RTR-2 и FW-1 и настройте OSPF для обмена маршрутами между сетями. 

**RTR-1, RTR-2 и FW-1 · на каждом**

```bash
apt install -y frr
sed -i 's/^ospfd=.*/ospfd=yes/' /etc/frr/daemons
systemctl enable --now frr
systemctl restart frr
sysctl -w net.ipv4.ip_forward=1
ip -br a
```

**RTR-1**

```bash
vtysh <<'EOF'
configure terminal
interface gre1
 ip ospf network point-to-point
exit
router ospf
 ospf router-id 1.1.1.1
 network 10.255.0.0/30 area 0
 network 10.20.10.0/24 area 0
 network 10.20.20.0/28 area 0
end
write memory
EOF
```

**RTR-2**

```bash
vtysh <<'EOF'
configure terminal
interface gre1
 ip ospf network point-to-point
exit
router ospf
 ospf router-id 2.2.2.2
 network 10.255.0.0/30 area 0
 network 10.30.0.0/30 area 0
end
write memory
EOF
```

**FW-1**

```bash
vtysh <<'EOF'
configure terminal
router ospf
 ospf router-id 3.3.3.3
 network 10.30.0.0/30 area 0
 network 10.30.10.0/24 area 0
end
write memory
EOF
```

### Этап 2

Включите проверку соседей OSPF по MD5 на RTR-1 и RTR-2. 

Одинаковые номер ключа, секрет и режим задаются на обеих сторонах gre1. Пока готова только одна сторона, соседство может пропасть. MD5 нужен по условию лабораторной и не шифрует трафик.

**RTR-1 и RTR-2 · на каждом**

```bash
vtysh <<'EOF'
configure terminal
interface gre1
 ip ospf message-digest-key 1 md5 Campus27
 ip ospf authentication message-digest
end
write memory
EOF
```

**Все три узла · после сходимости**

```bash
vtysh -c 'show ip ospf neighbor'
vtysh -c 'show ip route ospf'
ip route
```

**Что показать на защите**  
На RTR-2 ожидаются два соседа Full. Покажи удалённые сети с меткой O и ping с SRV-1 до 10.30.10.10. Если соседство зависло, сравни area, MTU, таймеры, ключ и доступность IP-протокола 89.

Связанные темы — [Вопрос 11 · Маршрутизация и OSPF](#t11) · [Вопрос 20 · Инкапсуляция GRE](#t20) · [Комплекс 13 · GRE между офисами](#p13)

[К оглавлению](#оглавление)

<a id="p06"></a>

## Комплекс 06 · Синхронизация Chrony

SRV-1 получает время от вышестоящего источника. Клиенты опрашивают SRV-1 по UDP 123. Параметр iburst ускоряет первые измерения.

### Этап 1

На SRV-1 и PC-1 установите chrony и настройте SRV-1 как источник времени для клиента. 

**SRV-1**

```bash
apt install -y chrony
mkdir -p /etc/chrony/conf.d
cat > /etc/chrony/conf.d/campus.conf <<'EOF'
allow 10.20.20.0/28
allow 10.20.10.0/24
allow 10.30.0.0/30
allow 172.20.1.0/24
allow 172.20.2.0/24
allow 10.255.0.0/30
EOF
grep '^confdir' /etc/chrony/chrony.conf
systemctl enable --now chrony
systemctl restart chrony
chronyc sources -v
chronyc tracking
```

Убедись, что основной файл включает confdir /etc/chrony/conf.d. Если строки нет, добавь её в /etc/chrony/chrony.conf и перезапусти службу. Без внешнего времени на изолированном стенде с разрешения преподавателя выставь верные часы сервера и добавь local stratum 5 в campus.conf, затем перезапусти chrony. Это локальная шкала времени без подтверждения точности через интернет.

**PC-1 · настройка клиента**

```bash
apt install -y chrony
cp -an /etc/chrony/chrony.conf /etc/chrony/chrony.conf.orig
sed -i -E '/^(pool|server|peer|sourcedir)[[:space:]]/d' /etc/chrony/chrony.conf
echo 'server 10.20.10.10 iburst' >> /etc/chrony/chrony.conf
systemctl enable --now chrony
systemctl restart chrony
```

### Этап 2

Подключите к источнику времени RTR-1 и RTR-2 и проверьте синхронизацию всех узлов. 

Повтори блок «Настройка клиента» на RTR-1 и RTR-2. Команда ip route get 10.20.10.10 покажет адрес src, для которого сервер должен разрешать запросы.

**PC-1, RTR-1 и RTR-2**

```bash
chronyc sources -v
chronyc tracking
```

**SRV-1**

```bash
chronyc clients
```

**Что показать на защите**  
Покажи ^* рядом с источником SRV-1 на каждом клиенте и Leap status Normal. При ^? подожди несколько опросов, затем проверь allow, UDP 123 и синхронизацию самого сервера.

Связанные темы — [Вопрос 15 · Файлы, печать и время](#t15) · [Вопрос 04 · Доменная и локальная запись](#t04)

[К оглавлению](#оглавление)

<a id="p07"></a>

## Комплекс 07 · Nginx через Ansible

Сначала выполни раздел «Общая подготовка Ansible» на стартовой странице. Цель pc2 — 10.20.20.6 в примере. Контроллер SRV-2 отправляет задачи по SSH, а PC-1 проверяет сайт.

### Этап 1

С SRV-2 удалённо установите Nginx на PC-2 через Ansible. 

**SRV-2 · установка**

```bash
cd /root/lab
cat > web.yml <<'EOF'
- hosts: pc2
  become: true
  tasks:
    - name: Установить Nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true
        cache_valid_time: 3600
    - name: Запустить Nginx
      ansible.builtin.service:
        name: nginx
        enabled: true
        state: started
EOF
ansible-playbook -i hosts.ini web.yml -kK
```

### Этап 2

Разместите на PC-2 главную страницу сайта и откройте её с PC-1 по адресу компьютера. 

Следующий блок добавляет задачу в конец того же списка tasks. Выполни один раз. При повторном тесте запускай только ansible-playbook.

**SRV-2 · главная страница**

```bash
cd /root/lab
cat >> web.yml <<'EOF'
    - name: Разместить страницу
      ansible.builtin.copy:
        dest: /var/www/html/index.html
        mode: '0644'
        content: '<meta charset="utf-8"><h1>PC-2 · Сайт работает</h1>'
EOF
ansible-playbook -i hosts.ini web.yml --syntax-check
ansible-playbook -i hosts.ini web.yml -kK
```

**PC-1**

```bash
curl http://10.20.20.6/
```

**Что показать на защите**  
Открой http://10.20.20.6/ и покажи заголовок вместе с PLAY RECAP без ошибок. Если видна заглушка, проверь root и index активного сайта через nginx -T на PC-2.

Связанные темы — [Вопрос 09 · Inventory и playbook](#t09) · [Вопрос 17 · Ansible на рабочих местах](#t17) · [Подготовка · Подготовка стенда](#p00)

[К оглавлению](#оглавление)

<a id="p08"></a>

## Комплекс 08 · SSH на порту 2222

MaxAuthTries ограничивает число ошибок в одном соединении. Блокировку по IP выполняет отдельная служба в № 30. Здесь разрешён только netuser.

### Этап 1

На SRV-1 настройте SSH для пользователя netuser через порт 2222. 

**SRV-1 · локальная консоль**

```bash
apt install -y openssh-server
id netuser || adduser netuser
systemctl enable --now ssh
grep -En '^(Include|Port|AllowUsers|Match)' /etc/ssh/sshd_config
ss -ltnp
```

> **Важно**  
> Не закрывай консоль. Проверь, что основной конфиг подключает sshd_config.d/*.conf и в остальных файлах нет дополнительных Port и AllowUsers. Если используется ssh.socket, проверь фактический порт сокета. Пример рассчитан на обычную службу ssh.service.

**SRV-1**

```bash
echo 'Port 2222' > /etc/ssh/sshd_config.d/00-campus.conf
/usr/sbin/sshd -t && systemctl restart ssh
ss -ltnp 'sport = :2222'
```

Если вход фильтруется, добавь разрешение до запрета в своей цепочке. Для действующей таблицы inet filter с цепочкой input подходит следующий блок. На чистом узле без фильтра он не нужен. Сохрани изменение в действующих правилах для перезагрузки.

**SRV-1 · только для указанной цепочки**

```bash
nft list chain inet filter input && nft insert rule inet filter input tcp dport 2222 accept
```

### Этап 2

Разрешите вход только netuser, ограничьте число попыток двумя и добавьте приветственный баннер. 

**SRV-1**

```bash
printf '%s\n' 'Campus · Доступ только для авторизованных пользователей' > /etc/issue.campus
cat > /etc/ssh/sshd_config.d/00-campus.conf <<'EOF'
Port 2222
AllowUsers netuser
MaxAuthTries 2
Banner /etc/issue.campus
EOF
/usr/sbin/sshd -t && systemctl restart ssh
/usr/sbin/sshd -T | grep -E '^(port |allowusers |maxauthtries |banner )'
```

**PC-1**

```bash
ssh -p 2222 netuser@10.20.10.10
```

**Что показать на защите**  
Сверь отпечаток ключа, войди и выполни whoami. Покажи баннер и эффективные параметры sshd -T. При Connection refused сначала проверь ss и journalctl -u ssh на сервере.

Связанные темы — [Вопрос 28 · SSH и графический доступ](#t28) · [Вопрос 23 · Минимальные привилегии](#t23) · [Комплекс 25 · Передача файлов по SFTP](#p25) · [Комплекс 30 · Защита SSH через fail2ban](#p30)

[К оглавлению](#оглавление)

<a id="p09"></a>

## Комплекс 09 · Импорт в Samba AD

Нужен действующий домен CAMPUS.TEST на SRV-2 и присоединённый PC-1 из № 03. Импорт создаёт объекты в каталоге. При первом входе PAM создаёт локальную домашнюю папку.

### Этап 1

Импортируйте пользователей из users.csv в домен CAMPUS.TEST и добавьте их в группу staff. 

**SRV-2 · проверка материалов**

```bash
cd /root/Additional
samba-tool domain info 10.30.10.10
ls -l users.csv import.sh
head -n 1 users.csv
less import.sh
```

**В интерфейсе**  
Проверь, как скрипт читает CSV, какой разделитель и заголовки ожидает, куда добавляет записи. Выйди из less клавишей q. Запускай только проверенный скрипт преподавателя. Ниже вариант Демо, где он сам открывает users.csv из текущей папки. Если ожидает аргумент, передай users.csv.

**SRV-2 · однократный импорт**

```bash
cd /root/Additional
samba-tool user list | LC_ALL=C sort > /root/ad-before.txt
samba-tool group show staff >/dev/null 2>&1 || samba-tool group add staff
bash import.sh
samba-tool user list | LC_ALL=C sort > /root/ad-after.txt
LC_ALL=C comm -13 /root/ad-before.txt /root/ad-after.txt > /root/ad-new.txt
cat /root/ad-new.txt
```

Сравни список с CSV. Оставь в ad-new.txt только нужные логины, по одному в строке. Добавь пропущенные уже существующие записи из файла. Не меняй членство посторонних пользователей.

**SRV-2 · группа**

```bash
while IFS= read -r login; do
  [ -n "$login" ] && samba-tool group addmembers staff "$login"
done < /root/ad-new.txt
samba-tool group listmembers staff
```

### Этап 2

На PC-1 войдите под одной из импортированных учётных записей и откройте её домашний каталог. 

**В интерфейсе**  
На PC-1 выйди из сеанса. Выбери «Другой пользователь», введи импортированный логин в виде имя@campus.test и выданный пароль. Открой домашнюю папку через файловый менеджер.

**PC-1 · вошедший пользователь**

```bash
whoami
id
echo "$HOME"
ls -ld "$HOME"
```

**Что показать на защите**  
Покажи имя в списке staff на контроллере и домашний каталог на PC-1. Локальная группа staff может иметь то же короткое имя. Для проверки доменной группы используй вывод samba-tool. Не показывай CSV с паролями.

Связанные темы — [Вопрос 04 · Доменная и локальная запись](#t04) · [Вопрос 07 · Перенос домашнего каталога](#t07) · [Комплекс 03 · Вход в домен и Firefox ESR](#p03)

[К оглавлению](#оглавление)

<a id="p10"></a>

## Комплекс 10 · Печать в PDF через CUPS

CUPS принимает задания по IPP на порту 631. PDF формируется на сервере. Название очереди возьми из lpstat, в примере это PDF.

### Этап 1

На SRV-1 установите CUPS и подключите PC-1 к виртуальному PDF-принтеру. 

**SRV-1**

```bash
apt install -y cups printer-driver-cups-pdf
systemctl enable --now cups
cupsctl --share-printers
lpstat -v
cp -an /etc/cups/cupsd.conf /etc/cups/cupsd.conf.orig
nano /etc/cups/cupsd.conf
```

**В интерфейсе**  
Если очереди нет, на SRV-1 в http://localhost:631/admin выбери Add Printer → CUPS-PDF → имя PDF → драйвер Generic CUPS-PDF. В cupsd.conf проверь Port 631 либо добавь Listen 10.20.10.10:631, если есть только Listen localhost:631. В существующем блоке &lt;Location /> с Order allow,deny добавь Allow from 10.20.20.5. Оставь доступ localhost и ограничения /admin. Сохрани файл.

**SRV-1**

```bash
cupsd -t && systemctl restart cups
lpadmin -p PDF -o printer-is-shared=true
lpstat -p PDF
```

**PC-1 · root**

```bash
apt install -y cups cups-client
systemctl enable --now cups
lpadmin -p CampusPDF -E -v ipp://10.20.10.10:631/printers/PDF -m everywhere
```

### Этап 2

Сделайте принтер устройством по умолчанию на PC-1 и распечатайте тестовую страницу в PDF. 

**PC-1 · обычный пользователь**

```bash
lpoptions -d CampusPDF
lpstat -d
printf 'Campus PDF test\n' | lp
lpstat -W completed -o
```

**SRV-1**

```bash
grep -E '^(Out|AnonDirName)' /etc/cups/cups-pdf.conf
find /home /var/spool/cups-pdf -iname '*.pdf' -mmin -10 2>/dev/null
```

**Что показать на защите**  
Открой созданный PDF и покажи текст. Для пользователя без локальной записи на SRV-1 проверь каталог ANONYMOUS. Если очередь недоступна, проверь адрес /printers/PDF, правила Location и /var/log/cups/error_log.

Связанные темы — [Вопрос 15 · Файлы, печать и время](#t15) · [Вопрос 29 · Готовность рабочего места](#t29)

[К оглавлению](#оглавление)

<a id="p11"></a>

## Комплекс 11 · Установка и обновление ПО

В примере используются Firefox ESR, Mousepad и Galculator. Подготовь графический сеанс PC-1 и выбери первое приложение с доступным обновлением. Если Firefox уже актуален, потребуется более ранний доверенный пакет или другая программа с обновлением.

### Этап 1

Установите на PC-1 три приложения из репозитория Debian или из готовых пакетов. 

**PC-1 · root**

```bash
apt update
apt-cache policy firefox-esr mousepad galculator
apt list --upgradable
```

Если уже установлена более ранняя версия Firefox, сохрани её до этапа 2. Для чистого ПК сначала поставь выданную старую версию через apt install ./имя.deb либо установи доступную версию из репозитория и зафиксируй отсутствие обновлений, если их нет.

**PC-1 · root**

```bash
apt install -y --no-upgrade firefox-esr mousepad galculator
apt-get check
dpkg-query -W firefox-esr mousepad galculator
```

### Этап 2

Первое приложение обновите, второе удалите и установите снова, а третье запустите под обычным пользователем. 

**PC-1 · root**

```bash
apt install --only-upgrade firefox-esr
apt remove mousepad
apt install mousepad
dpkg-query -W firefox-esr mousepad galculator
```

**PC-1 · обычный пользователь в графическом сеансе**

```bash
whoami
galculator
```

**В интерфейсе**  
Открой все три приложения также из меню. В Mousepad набери строку и сохрани файл. В калькуляторе выполни вычисление.

**Что показать на защите**  
Покажи версии до и после, восстановленный редактор и запущенный калькулятор. Сообщение «уже установлена самая новая версия» означает, что фактической смены версии не было.

Связанные темы — [Вопрос 16 · Жизненный цикл приложения](#t16) · [Вопрос 19 · Приёмка приложения](#t19) · [Вопрос 01 · Запуск программ в Linux](#t01)

[К оглавлению](#оглавление)

<a id="p12"></a>

## Комплекс 12 · Профиль AppArmor для Nginx

В complain ядро записывает большинство нарушений, пока ты уточняешь профиль. В enforce обращения вне разрешённых правил блокируются. Профиль зависит от сборки Nginx, поэтому его обучают на рабочем узле.

### Этап 1

На SRV-1 установите Nginx и создайте для него профиль AppArmor. 

**SRV-1 · терминал 1**

```bash
apt install -y nginx apparmor apparmor-utils
aa-status
echo 'Campus AppArmor' > /var/www/html/index.html
systemctl enable --now nginx
aa-genprof /usr/sbin/nginx
```

Если ядро не загрузило AppArmor, проверь cat /sys/module/apparmor/parameters/enabled. Для продолжения нужен Y. Если профиль уже существует, сохрани копию и используй aa-complain /usr/sbin/nginx и aa-logprof для его уточнения.

**SRV-1 · терминал 2 во время обучения**

```bash
systemctl restart nginx
curl http://127.0.0.1/
nginx -t
systemctl reload nginx
```

**В интерфейсе**  
В первом терминале нажми S для просмотра событий. Разрешай только ожидаемые обращения. Для статического сайта оставь чтение /var/www/html/ и /var/www/html/**, чтение конфигурации и библиотек, необходимые сетевые операции, PID и запись в журналы Nginx. Не разрешай чтение всего /var/www/** или /home/**. Повтори проверку, затем F для завершения.

### Этап 2

Переведите профиль в режим enforce, ограничьте доступ каталогом сайта и проверьте открытие страницы с PC-1. 

**SRV-1 · проверка профиля**

```bash
aa-complain /usr/sbin/nginx
systemctl restart nginx
curl http://127.0.0.1/
aa-logprof
```

**SRV-1 · после проверки предложенных правил**

```bash
nano /etc/apparmor.d/usr.sbin.nginx
```

Внутри профиля проверь правила /var/www/html/ r, и /var/www/html/** r, с запятыми в конце. Убери слишком широкие разрешения на контент за пределами сайта. Не удаляй системные правила, необходимые для запуска.

**SRV-1**

```bash
apparmor_parser -r /etc/apparmor.d/usr.sbin.nginx && aa-enforce /usr/sbin/nginx
systemctl restart nginx
aa-status | grep nginx
cat /proc/$(cat /run/nginx.pid)/attr/current
```

**PC-1**

```bash
curl -i http://10.20.10.10/
```

**Что показать на защите**  
Покажи ответ 200, строку Campus AppArmor и статус enforce у процесса. При отказе проверь journalctl -k -g apparmor и сузь исправление до конкретного требуемого пути.

Связанные темы — [Вопрос 23 · Минимальные привилегии](#t23) · [Вопрос 24 · Защита рабочей станции](#t24)

[К оглавлению](#оглавление)

<a id="p13"></a>

## Комплекс 13 · GRE между офисами

Внешние адреса уже должны видеть друг друга через EDGE-1. Туннель содержит собственную сеть /30. Пример использует серверные LAN /24 и отдельный FW-1 за RTR-2. Команды ip действуют до перезагрузки.

### Этап 1

Настройте GRE-туннель между RTR-1 и RTR-2 с адресами 10.255.0.1 и 10.255.0.2. 

**RTR-1**

```bash
ping -c 3 172.20.2.2
ip route get 172.20.2.2
```

**RTR-2**

```bash
ping -c 3 172.20.1.2
ip route get 172.20.1.2
```

> **Важно**  
> Проверь внешний маршрут до создания GRE. На промежуточных устройствах разреши IP-протокол 47 между концами. Если gre1 уже есть, сначала изучи ip -d link show gre1. Не создавай второй интерфейс с теми же концами.

**RTR-1**

```bash
sysctl -w net.ipv4.ip_forward=1
ip tunnel add gre1 mode gre local 172.20.1.2 remote 172.20.2.2 ttl 64
ip addr add 10.255.0.1/30 dev gre1
ip link set gre1 mtu 1476 up
```

**RTR-2**

```bash
sysctl -w net.ipv4.ip_forward=1
ip tunnel add gre1 mode gre local 172.20.2.2 remote 172.20.1.2 ttl 64
ip addr add 10.255.0.2/30 dev gre1
ip link set gre1 mtu 1476 up
ping -c 3 10.255.0.1
```

### Этап 2

Добавьте маршруты через туннель и проверьте связь SRV-1 с SRV-2. 

**RTR-1**

```bash
ip route replace 10.30.10.0/24 via 10.255.0.2 dev gre1
ip route get 10.30.10.10
```

**RTR-2**

```bash
ip route replace 10.20.10.0/24 via 10.255.0.1 dev gre1
ip route replace 10.20.20.0/28 via 10.255.0.1 dev gre1
ip route get 10.20.10.10
```

Если есть FW-1, на RTR-2 нужен маршрут к 10.30.10.0/24 через 10.30.0.2, на FW-1 — forwarding и обратный маршрут через 10.30.0.1. При прямом подключении SRV-2 к RTR-2 этот промежуточный шаг пропусти.

**SRV-1**

```bash
ping -c 4 10.30.10.10
```

**Что показать на защите**  
Покажи ping и вывод ip -s link show gre1 на маршрутизаторах до и после него. Если туннель пингуется, а сервер нет, проверь шлюзы LAN, обратный маршрут и фильтрацию forward.

Связанные темы — [Вопрос 20 · Инкапсуляция GRE](#t20) · [Вопрос 11 · Маршрутизация и OSPF](#t11) · [Комплекс 05 · OSPF и проверка соседей](#p05)

[К оглавлению](#оглавление)

<a id="p14"></a>

## Комплекс 14 · Обновление и откат Debian

> **Важно**  
> В бланке снимок указан вторым этапом, но сделать его нужно до обновления. Здесь порядок действий изменён специально. Сохрани новые пользовательские файлы вне виртуальной машины.

### Этап 2

Перед обновлением создайте снимок узла в PNetLab и восстановите его, если после обновления приложение перестало работать. 

**PC-1 · до обновления**

```bash
cat /etc/os-release
firefox-esr --version
dpkg-query -W firefox-esr
df -h /
```

**В интерфейсе**  
Под обычной записью открой внутренний сайт. Зафиксируй версию. Закрой приложения и корректно останови PC-1. В меню узла PNETLab используй доступную функцию снимков состояния диска, создай pc1-before-update и проверь наличие точки восстановления. Если сборка не поддерживает снимки узла, запроси снимок у администратора гипервизора до продолжения. Экспорт схемы и Wipe не заменяют снимок.

### Этап 1

Обновите Debian 13 на PC-1 и проверьте запуск Firefox ESR после обновления. 

**PC-1 · после запуска со снимком**

```bash
apt update
apt list --upgradable
apt-get -s upgrade
```

Проверь объём загрузки и список изменений. Если держится блокировка APT, дождись окончания другого процесса. Не удаляй файлы блокировки.

**PC-1 · root**

```bash
apt upgrade
```

**PC-1 · после обновления и при необходимости перезагрузки**

```bash
dpkg-query -W firefox-esr
apt-get check
```

**PC-1 · обычный пользователь**

```bash
firefox-esr https://web.campus.test
```

**В интерфейсе**  
При сбое запиши ошибку, проверь отдельно DNS и доступность сайта. Если перестал работать именно браузер, сохрани данные после снимка, останови PC-1, выбери восстановление pc1-before-update и снова проверь версию и сайт. Если всё исправно, откат не требуется.

**Что показать на защите**  
Покажи снимок с датой до обновления, результат APT и работающий Firefox. При откате добавь исходную ошибку и повторный тест.

Связанные темы — [Вопрос 06 · Тестирование обновлений](#t06) · [Вопрос 19 · Приёмка приложения](#t19)

[К оглавлению](#оглавление)

<a id="p15"></a>

## Комплекс 15 · Writer для файлов DOCX

Ассоциация MIME действует в профиле пользователя. Команда от root поменяет настройки root. Для PC-2 используй подготовку Ansible и замени student2 на реально существующего пользователя.

### Этап 1

На PC-1 установите LibreOffice Writer и назначьте его приложением по умолчанию для файлов .docx. Откройте подготовленный документ под обычной учётной записью. 

**PC-1 · root**

```bash
apt install -y libreoffice-writer xdg-utils
ls /usr/share/applications/*writer*.desktop
```

**PC-1 · обычный пользователь в графическом сеансе**

```bash
mime=application/vnd.openxmlformats-officedocument.wordprocessingml.document
xdg-mime default libreoffice-writer.desktop "$mime"
xdg-mime query default "$mime"
```

**В интерфейсе**  
Открой выданный .docx двойным щелчком. Проверь, что запустился Writer. Если имя .desktop отличается, используй фактическое имя из каталога applications.

### Этап 2

Разверните Writer на PC-2 через Ansible и настройте для пользователя такое же открытие файлов .docx по умолчанию. 

**SRV-2 · Ansible**

```bash
cd /root/lab
cat > writer.yml <<'EOF'
- hosts: pc2
  become: true
  vars:
    mime: application/vnd.openxmlformats-officedocument.wordprocessingml.document
  tasks:
    - ansible.builtin.apt:
        name: [libreoffice-writer, xdg-utils]
        state: present
        update_cache: true
    - ansible.builtin.command:
        argv: [runuser, -u, "{{ login }}", --, xdg-mime, query, default, "{{ mime }}"]
      register: current
      changed_when: false
    - ansible.builtin.command:
        argv: [runuser, -u, "{{ login }}", --, xdg-mime, default, libreoffice-writer.desktop, "{{ mime }}"]
      when: current.stdout != 'libreoffice-writer.desktop'
EOF
ansible-playbook -i hosts.ini writer.yml -kK
```

**PC-2 · пользователь из переменной login**

```bash
xdg-mime query default application/vnd.openxmlformats-officedocument.wordprocessingml.document
```

**Что показать на защите**  
Покажи вывод libreoffice-writer.desktop на двух ПК и открытый документ. Если графическая среда переопределяет выбор, в свойствах файла открой «Открывать с помощью» и выбери Writer для этого типа.

Связанные темы — [Вопрос 17 · Ansible на рабочих местах](#t17) · [Вопрос 19 · Приёмка приложения](#t19) · [Подготовка · Подготовка стенда](#p00)

[К оглавлению](#оглавление)

<a id="p16"></a>

## Комплекс 16 · Доступ к xrdp только с PC-1

Служба xrdp создаёт отдельный графический сеанс Xorg. Правило ниже запрещает доступ к TCP 3389 всем адресам, кроме IPv4 PC-1. Перед запуском сверь его фактический адрес. Настраивай через консоль на закрытом стенде.

### Этап 1

Установите xrdp на SRV-1 и подключитесь к его рабочему столу с PC-1. 

**SRV-1 · подготовка XFCE**

```bash
apt install -y xrdp xorgxrdp xfce4 dbus-x11 nftables
adduser xrdp ssl-cert
id deskuser || adduser deskuser
printf 'exec startxfce4\n' > /home/deskuser/.xsession
chown deskuser:deskuser /home/deskuser/.xsession
systemctl enable --now xrdp
systemctl restart xrdp
ss -ltnp 'sport = :3389'
```

**PC-1**

```bash
apt install -y remmina remmina-plugin-rdp netcat-openbsd
nc -vz 10.20.10.10 3389
```

**В интерфейсе**  
Открой Remmina в обычном сеансе. Выбери RDP, сервер 10.20.10.10:3389, сеанс Xorg, пользователь deskuser. Проверь вход и выйди из удалённой системы. Не используй одновременно тот же локальный сеанс XFCE.

### Этап 2

Разрешите подключение только с PC-1 и проверьте вход пользователя в графический сеанс. 

**SRV-1 · отдельная таблица nftables**

```bash
mkdir -p /etc/nftables.d
cat > /etc/nftables.d/campus-rdp.nft <<'EOF'
table inet campus_rdp {
  chain gate {
    type filter hook input priority -10; policy accept;
    ip saddr 10.20.20.5 tcp dport 3389 counter accept
    tcp dport 3389 counter drop
  }
}
EOF
nft -c -f /etc/nftables.d/campus-rdp.nft && nft -f /etc/nftables.d/campus-rdp.nft
nft list table inet campus_rdp
```

Примени таблицу один раз. Если уже есть основной фильтр с политикой drop, в нём тоже нужно разрешение для PC-1. Для сохранения добавь include "/etc/nftables.d/campus-rdp.nft" после очистки таблиц в /etc/nftables.conf, если файл ещё не подключён маской. Проверь nft -c -f /etc/nftables.conf и включи systemctl enable nftables при использовании этого конфига.

**PC-1 и второй ПК · с установленным nc**

```bash
nc -vz -w 3 10.20.10.10 3389
```

**Что показать на защите**  
Повтори вход с PC-1. На PC-2 ожидается тайм-аут. Покажи рабочий стол, whoami и увеличившийся счётчик drop на сервере. При чёрном экране проверь /var/log/xrdp-sesman.log.

Связанные темы — [Вопрос 02 · Удалённые рабочие столы](#t02) · [Вопрос 28 · SSH и графический доступ](#t28) · [Комплекс 24 · Профиль RDP в Remmina](#p24)

[К оглавлению](#оглавление)

<a id="p17"></a>

## Комплекс 17 · Приложение в Docker Compose

Имена архивов и теги взяты со стр. 48 Демо. Проверь свои образы и выданный compose.yaml. В примере портал слушает 80 и читает переменные DB_HOST, DB_NAME, DB_USER, DB_PASSWORD. Если образ ожидает другие имена, перенеси их из его конфигурации, сохранив имя хоста database.

### Этап 1

На SRV-2 разверните веб-приложение и MariaDB с помощью Docker Compose. 

**SRV-2 · импорт образов**

```bash
apt install -y docker.io docker-compose openssl
systemctl enable --now docker
docker compose version
docker load -i /root/Additional/docker/site_latest.tar
docker load -i /root/Additional/docker/mariadb_latest.tar
docker image ls
```

Создай проект один раз в пустом каталоге. В .env сохранятся сгенерированные пароли. Не выкладывай этот файл в репозиторий. При повторном запуске используй прежний .env. Если приложение требует исходный SQL, подключи его в /docker-entrypoint-initdb.d/ при первом старте пустого тома.

**SRV-2 · проект**

```bash
mkdir -p /root/portal
cd /root/portal
if [ ! -e .env ]; then
  (umask 077; printf 'DBPASS=%s\nROOTPASS=%s\n' "$(openssl rand -hex 16)" "$(openssl rand -hex 16)" > .env)
fi
cat > compose.yaml <<'EOF'
services:
  database:
    image: mariadb:10.11
    environment:
      MARIADB_DATABASE: appdb
      MARIADB_USER: appuser
      MARIADB_PASSWORD: $DBPASS
      MARIADB_ROOT_PASSWORD: $ROOTPASS
    volumes:
      - dbdata:/var/lib/mysql
    healthcheck:
      test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
      interval: 5s
      timeout: 4s
      retries: 20
  portal:
    image: site:latest
    ports: ["8080:80"]
    environment:
      DB_HOST: database
      DB_NAME: appdb
      DB_USER: appuser
      DB_PASSWORD: $DBPASS
    depends_on:
      database:
        condition: service_healthy
volumes:
  dbdata: {}
EOF
docker compose config -q && docker compose up -d
docker compose ps
```

### Этап 2

Откройте приложение с PC-1 через порт 8080 и сохраните данные базы после перезапуска контейнеров. 

**PC-1**

```bash
curl -I http://10.30.10.10:8080/
```

**В интерфейсе**  
Открой этот адрес в браузере, создай запись с уникальным названием. Если у портала только чтение, создай контрольную таблицу следующим блоком. При ошибке проверь docker compose logs --tail 30 и наличие healthcheck.sh в конкретной сборке MariaDB.

**SRV-2 · контрольная запись**

```bash
cd /root/portal
docker compose exec -T database sh -c 'exec mariadb -uappuser -p"$MARIADB_PASSWORD" appdb' <<'SQL'
CREATE TABLE IF NOT EXISTS lab_check (id INT PRIMARY KEY);
INSERT IGNORE INTO lab_check VALUES (27);
SELECT * FROM lab_check;
SQL
docker compose restart
docker compose ps
```

**SRV-2 · после готовности базы**

```bash
cd /root/portal
docker compose exec -T database sh -c 'mariadb -uappuser -p"$MARIADB_PASSWORD" appdb -e "SELECT * FROM lab_check"'
```

**Что показать на защите**  
Покажи страницу, состояние контейнеров и ту же запись после перезапуска. Данные хранятся в dbdata. Не используй down -v, он удалит том проекта.

Связанные темы — [Вопрос 08 · Образы и контейнеры](#t08) · [Комплекс 01 · Обратный прокси Nginx](#p01)

[К оглавлению](#оглавление)

<a id="p18"></a>

## Комплекс 18 · Две версии Яндекс Браузера

Понадобятся два доверенных .deb одной ветки и архитектуры. Положи их в /root/old.deb и /root/new.deb. Пример рассчитан на стабильную ветку. Не открывай внешние сайты в устаревшей версии.

### Этап 1

На PC-1 установите Яндекс Браузер из готового пакета .deb и запустите его. 

**PC-1 · сверка пакетов**

```bash
cd /root
dpkg --print-architecture
dpkg-deb -f old.deb Package Version Architecture
dpkg-deb -f new.deb Package Version Architecture
dpkg --compare-versions "$(dpkg-deb -f old.deb Version)" lt "$(dpkg-deb -f new.deb Version)" && echo 'Порядок версий верный'
```

Продолжай при одинаковых названиях пакетов, подходящей архитектуре и подтверждённом порядке версий. При наличии более новой установленной версии используй чистый снимок PC-1.

**PC-1 · первая версия**

```bash
apt install /root/old.deb
dpkg-query -W "$(dpkg-deb -f /root/old.deb Package)"
```

**В интерфейсе**  
В обычном графическом сеансе запусти браузер из меню. Добавь закладку «Проверка 27», открой сведения о версии и пути профиля через browser://version. Закрой все окна и фоновые процессы браузера штатно.

### Этап 2

Установите более новую версию из второго подготовленного .deb-пакета и проверьте, что профиль пользователя сохранился. 

**PC-1 · обновление поверх старой версии**

```bash
apt install /root/new.deb
dpkg-query -W "$(dpkg-deb -f /root/new.deb Package)"
apt-get check
```

**Что показать на защите**  
Войди тем же пользователем. Покажи новую версию, прежний путь профиля и сохранённую закладку. При пустом профиле сравни учётную запись и канал пакета.

Связанные темы — [Вопрос 16 · Жизненный цикл приложения](#t16) · [Вопрос 19 · Приёмка приложения](#t19)

[К оглавлению](#оглавление)

<a id="p19"></a>

## Комплекс 19 · Мониторинг atop и htop

atop записывает состояние системы на диск. htop показывает текущие процессы. Семь минут — 7 × 60 = 420 секунд.

### Этап 1

На SRV-1 установите atop и настройте сохранение показателей каждые семь минут. 

**SRV-1**

```bash
apt install -y atop
systemctl cat atop
grep -n LOGINTERVAL /etc/default/atop
```

Убедись, что служба использует /etc/default/atop и LOGINTERVAL. Если unit читает другой файл, исправь путь ниже. Если интервал прописан прямо в ExecStart, меняй его через systemctl edit atop с сохранением остальных аргументов.

**SRV-1 · стандартный файл Debian**

```bash
sed -i -E 's/^[# ]*LOGINTERVAL=.*/LOGINTERVAL=420/' /etc/default/atop
grep -q '^LOGINTERVAL=' /etc/default/atop || echo LOGINTERVAL=420 >> /etc/default/atop
systemctl enable --now atop
systemctl restart atop
grep LOGINTERVAL /etc/default/atop
systemctl status atop --no-pager
ls -lh /var/log/atop/
```

### Этап 2

Установите htop и найдите в нём процессы Apache. 

Для поиска нужен работающий Apache. Если его нет, установи apache2 на свободном порту 80 и запусти службу. Не запускай второй веб-сервер на занятом порту.

**SRV-1**

```bash
apt install -y htop
systemctl is-active apache2
pgrep -a apache2
htop
```

**В интерфейсе**  
Нажми F4, введи apache2 и нажми Enter. Видны PID и потребление ресурсов. F10 закрывает htop. После двух интервалов открой сегодняшний журнал и перелистни соседние записи клавишей t. Выход — q.

**SRV-1 · история**

```bash
atop -r "/var/log/atop/atop_$(date +%Y%m%d)"
```

**Что показать на защите**  
Покажи разницу в семь минут между соседними замерами и отфильтрованные процессы. Если журнал пуст, проверь journalctl -u atop и фактическую командную строку службы.

Связанные темы — [Вопрос 14 · Нагрузка и процессы](#t14)

[К оглавлению](#оглавление)

<a id="p20"></a>

## Комплекс 20 · Два ПК через Ansible

Выполни «Общую подготовку Ansible» в разделе «Подготовка стенда». В hosts.ini у pc1 и pc2 заданы разные pcname и login. Один playbook читает переменные текущего узла. Используй ПК, ещё не введённые в домен.

### Этап 1

На SRV-2 через Ansible задайте PC-1 имя компьютера, создайте пользователя и установите Firefox ESR. 

**SRV-2 · настройка первого ПК**

```bash
cd /root/lab
cat > clients.yml <<'EOF'
- hosts: clients
  become: true
  tasks:
    - ansible.builtin.hostname:
        name: "{{ pcname }}"
    - ansible.builtin.lineinfile:
        path: /etc/hosts
        regexp: '^127\.0\.1\.1\s'
        line: "127.0.1.1 {{ pcname }}"
    - ansible.builtin.user:
        name: "{{ login }}"
        create_home: true
        shell: /bin/bash
        state: present
    - ansible.builtin.apt:
        name: firefox-esr
        state: present
        update_cache: true
        cache_valid_time: 3600
EOF
ansible-playbook -i hosts.ini clients.yml --limit pc1 -kK
```

### Этап 2

Примените настройку к PC-2, задав ему другое имя и отдельную учётную запись. 

**SRV-2 · второй ПК и проверка**

```bash
cd /root/lab
ansible-playbook -i hosts.ini clients.yml --limit pc2 -kK
ansible -i hosts.ini clients -m shell -a 'hostname; id {{ login }}; dpkg-query -W firefox-esr' -k
```

При разных паролях проверь машины отдельно. Новые записи созданы без заданного пароля. Если нужен интерактивный вход, на каждом ПК локально задай пароль через passwd student1 или passwd student2. Не храни пароль в YAML.

**Что показать на защите**  
Покажи пары pc-1 и student1, pc-2 и student2, а также версию Firefox. Повтори playbook для каждой машины и проверь отсутствие дубликатов.

Связанные темы — [Вопрос 09 · Inventory и playbook](#t09) · [Вопрос 17 · Ansible на рабочих местах](#t17) · [Подготовка · Подготовка стенда](#p00)

[К оглавлению](#оглавление)

<a id="p21"></a>

## Комплекс 21 · DHCP и резервация адреса

Сеть 10.20.20.0/28 включает адреса узлов .1–.14. Шлюз занимает .1, PC-1 получает .5 по MAC. Пул .7–.14 оставляет адрес .6 для PC-2. В сегменте должен работать только один DHCP-сервер.

### Этап 1

На RTR-1 установите DHCP-сервер, чтобы PC-1 автоматически получал сетевые настройки. 

**RTR-1**

```bash
ip -br a
apt install -y isc-dhcp-server
nano /etc/default/isc-dhcp-server
```

**В интерфейсе**  
Укажи INTERFACESv4="v200", если на v200 уже есть 10.20.20.1/28. Иначе подставь фактический LAN-интерфейс. Ошибка запуска до создания конфигурации возможна.

**RTR-1 · базовая выдача**

```bash
cp -an /etc/dhcp/dhcpd.conf /etc/dhcp/dhcpd.conf.orig
cat > /etc/dhcp/dhcpd.conf <<'EOF'
default-lease-time 600;
max-lease-time 7200;
option domain-name "campus.test";
option domain-name-servers 10.20.10.10;
subnet 10.20.20.0 netmask 255.255.255.240 {
  range 10.20.20.7 10.20.20.14;
  option routers 10.20.20.1;
}
EOF
dhcpd -t -cf /etc/dhcp/dhcpd.conf && systemctl restart isc-dhcp-server
```

**PC-1 · найди MAC нужного интерфейса**

```bash
ip -br link
```

**В интерфейсе**  
На PC-1 открой настройки проводного подключения → IPv4 → Автоматически (DHCP). Убери вручную заданные адреса и DNS. Переподключись и проверь выдачу из пула. Запиши текущий MAC порта вида 52:54:00:12:34:56.

### Этап 2

Закрепите за PC-1 адрес 10.20.20.5 и передавайте ему DNS-сервер 10.20.10.10. 

Замени MAC в блоке на фактический адрес. Добавь host только один раз. При повторном редактировании меняй существующую запись через nano.

**RTR-1**

```bash
cat >> /etc/dhcp/dhcpd.conf <<'EOF'
host pc1 {
  hardware ethernet 52:54:00:12:34:56;
  fixed-address 10.20.20.5;
}
EOF
dhcpd -t -cf /etc/dhcp/dhcpd.conf && systemctl restart isc-dhcp-server
systemctl enable isc-dhcp-server
journalctl -u isc-dhcp-server -n 12 --no-pager
```

**PC-1 · после переподключения профиля**

```bash
ip -4 -br a
ip route
cat /etc/resolv.conf
nmcli device show | grep -E 'IP4.(ADDRESS|GATEWAY|DNS)'
```

**Что показать на защите**  
Покажи 10.20.20.5/28, default via 10.20.20.1 и DNS 10.20.10.10. Для клиента без NetworkManager последнюю команду пропусти. Если остался адрес пула, сравни MAC из DHCPREQUEST с записью host.

Связанные темы — [Вопрос 25 · DHCP и DNS](#t25) · [Комплекс 26 · VLAN в Open vSwitch](#p26) · [Комплекс 03 · Вход в домен и Firefox ESR](#p03)

[К оглавлению](#оглавление)

<a id="p22"></a>

## Комплекс 22 · ClamAV и карантин

Служба freshclam обновляет базы, clamscan проверяет файлы. Сначала выполни проверку без изменения данных. В примере домашний каталог /home/student1, замени его на фактический.

### Этап 1

Установите ClamAV на PC-1 и проверьте папку пользователя на вредоносные файлы. 

**PC-1**

```bash
apt install -y clamav clamav-freshclam
systemctl enable --now clamav-freshclam
journalctl -u clamav-freshclam -n 15 --no-pager
ls -lh /var/lib/clamav/
```

Дождись загрузки баз main и daily. Не запускай одновременно вторую копию freshclam. Убедись, что у ВМ достаточно памяти для загрузки баз.

**PC-1 · только отчёт**

```bash
clamscan -r -i --log=/var/log/clamav/campus-scan.log /home/student1
echo "Код проверки $?"
```

### Этап 2

Настройте регулярное обновление антивирусных баз и перемещение обнаруженных файлов в карантин. 

**PC-1 · расписание обновлений**

```bash
grep -E '^Checks' /etc/clamav/freshclam.conf
systemctl is-enabled clamav-freshclam
install -d -m 700 -o root -g root /var/quarantine
```

Параметр Checks задаёт число проверок обновлений в сутки. При необходимости задай Checks 12 в /etc/clamav/freshclam.conf и перезапусти systemctl restart clamav-freshclam. Проверь найденные пути и наличие резервной копии. Следующий блок перемещает обнаруженные файлы из домашней папки.

**PC-1 · повторное сканирование с карантином**

```bash
clamscan -r -i --move=/var/quarantine --log=/var/log/clamav/campus-quarantine.log /home/student1
ls -la /var/quarantine
```

**Что показать на защите**  
Покажи дату баз, активную службу и сводку. Код 0 означает отсутствие находок, 1 — обнаружение, 2 — ошибку. Пустой карантин при нуле находок ожидаем. Не используй автоматическое удаление.

Связанные темы — [Вопрос 24 · Защита рабочей станции](#t24) · [Вопрос 06 · Тестирование обновлений](#t06)

[К оглавлению](#оглавление)

<a id="p23"></a>

## Комплекс 23 · dnsmasq и cron через Ansible

Используй inventory из подготовки. На SRV-1 порт 53 должен быть доступен для dnsmasq. Если там работает другой DNS, сначала согласуй схему. Перезапуск в 08:00 идёт по местному времени SRV-1.

### Этап 1

С помощью Ansible установите dnsmasq на SRV-1 и запустите службу. 

**SRV-1 · предварительно**

```bash
ss -luntp 'sport = :53'
timedatectl
```

**SRV-2**

```bash
cd /root/lab
cat > dns.yml <<'EOF'
- hosts: srv1
  become: true
  tasks:
    - ansible.builtin.apt:
        name: [dnsmasq, cron]
        state: present
        update_cache: true
        cache_valid_time: 3600
    - ansible.builtin.service:
        name: "{{ item }}"
        state: started
        enabled: true
      loop: [dnsmasq, cron]
EOF
ansible-playbook -i hosts.ini dns.yml -kK
```

### Этап 2

Добавьте на SRV-1 ежедневный перезапуск dnsmasq в 08:00. 

**SRV-2 · добавь задачу один раз**

```bash
cd /root/lab
cat >> dns.yml <<'EOF'
    - ansible.builtin.cron:
        name: Campus daily dnsmasq
        user: root
        minute: '0'
        hour: '8'
        job: /usr/bin/systemctl restart dnsmasq
EOF
ansible-playbook -i hosts.ini dns.yml -kK
```

**SRV-1**

```bash
dnsmasq --test
systemctl is-active dnsmasq cron
crontab -l
journalctl -u dnsmasq --since today --no-pager
```

**Что показать на защите**  
Покажи активные службы и единственную строку 0 8 * * * в crontab root. После 08:00 проверь время фактического перезапуска в журнале. Установка dnsmasq сама по себе не создаёт зону CAMPUS.TEST.

Связанные темы — [Вопрос 09 · Inventory и playbook](#t09) · [Вопрос 25 · DHCP и DNS](#t25) · [Подготовка · Подготовка стенда](#p00)

[К оглавлению](#оглавление)

<a id="p24"></a>

## Комплекс 24 · Профиль RDP в Remmina

Если сервер из № 16 уже работает, повторная установка не нужна. Убедись, что разрешён адрес PC-1 и пользователь не занят в локальном графическом сеансе.

### Этап 1

На SRV-1 установите xrdp, а на PC-1 — Remmina с RDP-плагином. Подключитесь к рабочему столу SRV-1. 

**SRV-1**

```bash
apt install -y xrdp xorgxrdp xfce4 dbus-x11
adduser xrdp ssl-cert
id deskuser || adduser deskuser
printf 'exec startxfce4\n' > /home/deskuser/.xsession
chown deskuser:deskuser /home/deskuser/.xsession
systemctl enable --now xrdp
systemctl restart xrdp
ss -ltnp 'sport = :3389'
```

**PC-1 · root**

```bash
apt install -y remmina remmina-plugin-rdp
```

**В интерфейсе**  
На PC-1 под обычной записью запусти Remmina. Через быстрое подключение выбери RDP и укажи 10.20.10.10:3389. Сверь сертификат с сервером, войди через Xorg как deskuser и заверши сеанс через меню XFCE.

### Этап 2

Сохраните профиль подключения и проверьте повторный вход под обычной учётной записью Linux. 

**В интерфейсе**  
Нажми «+» → новый профиль. Имя «Учебный SRV-1», протокол RDP, сервер 10.20.10.10:3389, пользователь deskuser, домен пустой для локальной записи. Сохрани без пароля. Закрой Remmina и повторно открой профиль двойным щелчком.

**Внутри удалённого рабочего стола**

```bash
hostname
whoami
echo "$XDG_SESSION_TYPE"
```

**Что показать на защите**  
Покажи список профилей и результат команд на SRV-1. Если в Remmina нет RDP, полностью перезапусти приложение после установки плагина.

Связанные темы — [Вопрос 02 · Удалённые рабочие столы](#t02) · [Вопрос 28 · SSH и графический доступ](#t28) · [Комплекс 16 · Доступ к xrdp только с PC-1](#p16)

[К оглавлению](#оглавление)

<a id="p25"></a>

## Комплекс 25 · Передача файлов по SFTP

SFTP использует SSH. Для этого билета разрешён transferuser. В № 08 допускается только netuser, поэтому используй другой снимок для № 25. Пример заменяет учебный файл 00-campus.conf.

### Этап 1

На SRV-1 создайте пользователя transferuser и обеспечьте ему SSH-доступ через порт 2222. На PC-1 установите FileZilla и подключитесь к SRV-1 по SFTP. 

**SRV-1 · консоль**

```bash
apt install -y openssh-server
id transferuser || adduser transferuser
install -d -o transferuser -g transferuser -m 750 /home/transferuser/inbox
cat > /etc/ssh/sshd_config.d/00-campus.conf <<'EOF'
Port 2222
AllowUsers transferuser
EOF
systemctl enable --now ssh
/usr/sbin/sshd -t && systemctl restart ssh
/usr/sbin/sshd -T | grep -E '^(port |allowusers |subsystem )'
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Проверь, что sshd слушает 2222 и разрешён доступ с PC-1. Для входа с паролем должна действовать разрешающая политика, иначе используй назначенный ключ. Если сервер ещё не был настроен, сверь Include и фильтр в № 08.

**PC-1 · root**

```bash
apt install -y filezilla
```

**PC-1 · обычный пользователь**

```bash
mkdir -p ~/returned
echo 'Campus SFTP 27' > ~/campus.txt
filezilla
```

### Этап 2

Передайте тестовый файл в домашнюю папку пользователя, скачайте его обратно и сохраните профиль подключения. 

**В интерфейсе**  
Файл → Менеджер сайтов → Новый сайт → «SRV-1». Протокол SFTP, хост 10.20.10.10, порт 2222, тип входа «Запросить пароль», логин transferuser. Сохрани и подключись. Сверь отпечаток ключа. Слева выбери campus.txt, справа открой /home/transferuser/inbox. Загрузи файл, затем скачай его в локальный каталог returned.

**PC-1 · тот же пользователь**

```bash
sha256sum ~/campus.txt ~/returned/campus.txt
cmp ~/campus.txt ~/returned/campus.txt && echo 'Файлы совпадают'
```

**Что показать на защите**  
Покажи сохранённый профиль без пароля, удалённый каталог и одинаковые контрольные суммы. Если соединение есть, но запись запрещена, проверь владельца inbox.

Связанные темы — [Вопрос 28 · SSH и графический доступ](#t28) · [Вопрос 23 · Минимальные привилегии](#t23) · [Комплекс 08 · SSH на порту 2222](#p08)

[К оглавлению](#оглавление)

<a id="p26"></a>

## Комплекс 26 · VLAN в Open vSwitch

Вариант с OVS на RTR-1. Допустим, ens4 ведёт к SRV-1, ens5 — к PC-1, ens6 — отдельный trunk к соседнему коммутатору. Маршрутизацию выполняют внутренние интерфейсы v100, v200 и v999. Имена сначала сверь со схемой PNETLab.

> **Важно**  
> Делай из локальной консоли. Не подключай к мосту WAN и порт текущего удалённого управления. Физические access-порты должны быть без IP. Если адреса уже назначены, перенеси их в настройки внутренних интерфейсов. Убери автоматический DHCP с портов моста.

### Этап 1

На RTR-1 установите Open vSwitch и подключите SRV-1 и PC-1 к разным VLAN: 100 и 200. 

**RTR-1**

```bash
apt install -y openvswitch-switch
systemctl enable --now openvswitch-switch
ip -br a
ovs-vsctl show
```

**RTR-1 · только после сверки портов**

```bash
ovs-vsctl --may-exist add-br br-campus
ovs-vsctl --may-exist add-port br-campus ens4 -- set port ens4 vlan_mode=access tag=100
ovs-vsctl --may-exist add-port br-campus ens5 -- set port ens5 vlan_mode=access tag=200
for n in 100 200; do
  ovs-vsctl --may-exist add-port br-campus v$n -- set interface v$n type=internal -- set port v$n tag=$n
done
for d in br-campus ens4 ens5 v100 v200; do ip link set "$d" up; done
ip addr replace 10.20.10.1/24 dev v100
ip addr replace 10.20.20.1/28 dev v200
```

На SRV-1 задай 10.20.10.10/24 со шлюзом 10.20.10.1, на PC-1 — 10.20.20.5/28 со шлюзом 10.20.20.1. Конечные узлы отправляют кадры без тегов. Если требуется связь между сегментами, включи forwarding и настрой правила согласно заданию.

### Этап 2

Добавьте VLAN 999 для управления и проверьте связь устройств в своих сегментах. 

**RTR-1 · управление**

```bash
ovs-vsctl --may-exist add-port br-campus v999 -- set interface v999 type=internal -- set port v999 tag=999
ip link set v999 up
ip addr replace 10.20.99.1/29 dev v999
```

**RTR-1 · только если есть отдельный trunk ens6**

```bash
ovs-vsctl --may-exist add-port br-campus ens6 -- set port ens6 vlan_mode=trunk trunks=100,200,999
ip link set ens6 up
```

На другом конце trunk разреши те же VLAN. Если в схеме есть отдельный SW1 вместо встроенного моста на RTR-1, на SW1 создай мост и два access-порта по примеру выше без адресов шлюзов. Порт к RTR-1 сделай trunk с VLAN 100,200,999. На RTR-1 в таком варианте к br-campus подключай только trunk, а внутренние порты v100, v200 и v999 оставь на RTR-1. Не дублируй адреса.

**RTR-1 · результат**

```bash
ovs-vsctl show
ip -br addr
ping -c 3 -I v100 10.20.10.10
ping -c 3 -I v200 10.20.20.5
```

**Что показать на защите**  
С SRV-1 проверь ping 10.20.10.1, с PC-1 — ping 10.20.20.1. Для проверки управления подключи узел 10.20.99.2/29 в VLAN 999 и проверь ping 10.20.99.1. OVS хранит порты в своей базе, а заданные через ip адреса нужно отдельно сохранить в сетевых профилях.

Связанные темы — [Вопрос 10 · Коммутация и VLAN](#t10) · [Вопрос 25 · DHCP и DNS](#t25) · [Комплекс 21 · DHCP и резервация адреса](#p21)

[К оглавлению](#оглавление)

<a id="p27"></a>

## Комплекс 27 · Семь копий rsnapshot

rsnapshot хранит поколения daily.0–daily.6. Самое свежее — daily.0. Неизменившиеся файлы экономят место благодаря жёстким ссылкам. В бланке нужен локальный каталог без дополнительного диска.

### Этап 1

На SRV-1 установите rsnapshot и настройте резервное копирование каталога /etc в /var/backups/rsnapshot. 

**SRV-1 · отдельный конфиг для билета**

```bash
apt install -y rsnapshot cron rsync
install -d -m 700 /var/backups/rsnapshot
cp -an /etc/rsnapshot.conf /etc/rsnapshot.conf.orig
printf '%b\n' 'config_version\t1.2' 'snapshot_root\t/var/backups/rsnapshot/' 'cmd_cp\t/bin/cp' 'cmd_rm\t/bin/rm' 'cmd_rsync\t/usr/bin/rsync' 'retain\tdaily\t7' 'backup\t/etc/\tlocalhost/' > /etc/rsnapshot.conf
rsnapshot configtest
rsnapshot -t daily
```

Программа требует табуляции между полями. Здесь их создаёт printf. После Syntax OK проверь тестовый вывод. Для наглядного восстановления создадим безвредный файл с двумя разными версиями.

**SRV-1 · первая копия**

```bash
echo 'version 1' > /etc/campus-recovery.txt
rsnapshot daily
cat /var/backups/rsnapshot/daily.0/localhost/etc/campus-recovery.txt
```

### Этап 2

Настройте ежедневное создание копий с хранением семи поколений и восстановите один файл из предыдущей копии. 

**SRV-1 · запуск ежедневно в 02:00**

```bash
echo '0 2 * * * root /usr/bin/rsnapshot daily' > /etc/cron.d/campus-snapshot
chmod 644 /etc/cron.d/campus-snapshot
systemctl enable --now cron
echo 'version 2' > /etc/campus-recovery.txt
rsnapshot daily
ls -l /var/backups/rsnapshot/
```

**SRV-1 · восстановление в отдельную папку**

```bash
mkdir -p /root/restore
cp -a /var/backups/rsnapshot/daily.1/localhost/etc/campus-recovery.txt /root/restore/
cat /root/restore/campus-recovery.txt
cat /etc/campus-recovery.txt
```

**Что показать на защите**  
Покажи version 1 в восстановленной копии и version 2 в рабочей. Семь поколений накопятся за семь запусков. Проверь отсутствие второго активного задания в /etc/cron.d/rsnapshot. Копии на том же диске не защитят от его поломки.

Связанные темы — [Вопрос 21 · RAID и резервные копии](#t21)

[К оглавлению](#оглавление)

<a id="p28"></a>

## Комплекс 28 · Перенос профиля с rsync

Сначала создадим защищённый архив с числовыми владельцами на PC-1. Передадим его через rsync по SSH в закрытый каталог обычной записи на PC-2. Затем создадим пользователя и распакуем данные с правами root. Этот вариант не требует удалённого входа root.

### Этап 1

Перенесите домашнюю папку пользователя с PC-1 на PC-2 с помощью rsync. 

Пример для student1, получатель netuser с доступом SSH на PC-2 по порту 22. Освободи место под архив и распаковку. Заверши сеанс student1 и проверь, что каталог на PC-2 ещё не существует.

**PC-2 · root**

```bash
apt install -y rsync openssh-server acl attr
systemctl enable --now ssh
id netuser || adduser netuser
install -d -o netuser -g "$(id -gn netuser)" -m 700 /home/netuser/migration
ls -ld /home/student1
```

**PC-1 · root**

```bash
apt install -y rsync openssh-client acl attr
id student1
stat -c '%u %g %a %n' /home/student1
umask 077
tar --acls --xattrs --numeric-owner -cpf /root/student1.tar -C /home student1
sha256sum /root/student1.tar
rsync -avP -e 'ssh -p 22' /root/student1.tar netuser@10.20.20.6:/home/netuser/migration/
```

### Этап 2

Создайте на PC-2 пользователя с теми же UID и GID и проверьте, что он может открыть перенесённые файлы. 

Сравни контрольную сумму. В примере UID и GID равны 1101. Замени числа на вывод id с PC-1. Проверь, что логин, UID, группа и папка свободны. Если нужная группа уже существует с корректным GID, используй её без groupadd. При конфликте с другим владельцем остановись и согласуй идентификаторы.

**PC-2 · проверка до создания**

```bash
sha256sum /home/netuser/migration/student1.tar
getent passwd student1
getent passwd 1101
getent group 1101
tar -tf /home/netuser/migration/student1.tar | head
```

**PC-2 · при свободных идентификаторах и проверенном архиве**

```bash
groupadd -g 1101 student1
useradd -M -u 1101 -g 1101 -d /home/student1 -s /bin/bash student1
tar --acls --xattrs --same-owner --numeric-owner -xpf /home/netuser/migration/student1.tar -C /home
passwd student1
```

**PC-2 · проверка**

```bash
id student1
stat -c '%u %g %a %n' /home/student1
runuser -u student1 -- ls -la /home/student1
```

**Что показать на защите**  
Войди как student1, открой перенесённый документ и сохрани копию. Сравни UID, GID и права на обоих ПК. При необходимости восстанови дополнительные группы. После приёмки убери временные архивы по правилам хранения данных.

Связанные темы — [Вопрос 07 · Перенос домашнего каталога](#t07) · [Вопрос 13 · Пользовательское состояние](#t13)

[К оглавлению](#оглавление)

<a id="p29"></a>

## Комплекс 29 · Свой центр сертификации и HTTPS

Для этого билета web.campus.test должен вести на SRV-1, где слушает Nginx. В № 01 это имя ведёт на EDGE-1. Проверь, что не осталась временная запись в hosts. Работай на отдельном снимке без Apache на 80.

> **Важно**  
> Ключ центра остаётся на SRV-1 в защищённом каталоге. Клиенту передаётся только campus-ca.crt. Не загружай ключи в GitHub. Блок генерации выполняй один раз, чтобы не заменить действующий центр.

### Этап 1

На SRV-1 установите Nginx и создайте внутренний центр сертификации. Выпустите сертификат для web.campus.test. 

**SRV-1 · учебный центр**

```bash
apt install -y nginx openssl
install -d -m 700 /root/campus-ca
cd /root/campus-ca
umask 077
openssl req -x509 -newkey rsa:3072 -sha256 -days 365 -keyout ca.key -out campus-ca.crt -subj '/CN=Campus Lab CA' -addext 'basicConstraints=critical,CA:TRUE' -addext 'keyUsage=critical,keyCertSign,cRLSign'
```

Введи и сохрани пароль ключа центра. Имя сайта должно присутствовать в subjectAltName. Время на клиенте и сервере проверь до выпуска. Сертификат сайта действует 30 дней.

**SRV-1 · запрос и подпись**

```bash
cd /root/campus-ca
openssl req -new -newkey rsa:2048 -nodes -keyout web.key -out web.csr -subj '/CN=web.campus.test'
cat > web.ext <<'EOF'
basicConstraints=critical,CA:FALSE
keyUsage=critical,digitalSignature,keyEncipherment
extendedKeyUsage=serverAuth
subjectAltName=DNS:web.campus.test
EOF
openssl x509 -req -in web.csr -CA campus-ca.crt -CAkey ca.key -CAcreateserial -out web.crt -days 30 -sha256 -extfile web.ext
```

**SRV-1 · проверка и установка**

```bash
cd /root/campus-ca
openssl verify -CAfile campus-ca.crt -verify_hostname web.campus.test web.crt
openssl x509 -in web.crt -noout -dates -ext subjectAltName
install -m 600 web.key /etc/ssl/private/campus-web.key
install -m 644 web.crt /etc/ssl/certs/campus-web.crt
install -m 644 campus-ca.crt /var/www/html/campus-ca.crt
openssl x509 -in campus-ca.crt -noout -fingerprint -sha256
```

### Этап 2

Включите HTTPS для сайта и добавьте корневой сертификат центра в доверенные сертификаты браузера на PC-1. 

**SRV-1 · виртуальный сайт**

```bash
cat > /etc/nginx/sites-available/campus-tls <<'EOF'
server {
    listen 443 ssl;
    server_name web.campus.test;
    ssl_certificate /etc/ssl/certs/campus-web.crt;
    ssl_certificate_key /etc/ssl/private/campus-web.key;
    root /var/www/html;
    index index.html index.nginx-debian.html;
}
EOF
chmod 644 /etc/nginx/sites-available/campus-tls
ln -sfn /etc/nginx/sites-available/campus-tls /etc/nginx/sites-enabled/campus-tls
nginx -t && systemctl restart nginx
```

На чистой установке Nginx стандартный сайт на 80 отдаёт публичный сертификат из /var/www/html. Если его нет, передай этот .crt через доверенный общий каталог. При отсутствии DNS добавь на PC-1 через nano /etc/hosts строку 10.20.10.10 web.campus.test. Не оставляй дублирующие записи.

**PC-1 · обычный пользователь**

```bash
cd "$HOME"
getent hosts web.campus.test
curl -fS http://10.20.10.10/campus-ca.crt -o campus-ca.crt
openssl x509 -in campus-ca.crt -noout -fingerprint -sha256
```

> **Важно**  
> Сверь отпечаток SHA-256 с экраном сервера. При расхождении не импортируй файл. Доверяй учебному центру только в профиле лаборатории.

**PC-1 · независимо от доверия браузера**

```bash
curl --cacert "$HOME/campus-ca.crt" -I https://web.campus.test
```

**В интерфейсе**  
В Firefox ESR открой Настройки → Приватность и защита → Сертификаты → Просмотр сертификатов → Центры сертификации → Импортировать. Выбери campus-ca.crt, разреши идентификацию сайтов. Перезапусти Firefox и открой https://web.campus.test именно по имени.

**Что показать на защите**  
Покажи страницу без предупреждений, издателя Campus Lab CA, имя и срок действия. Успех curl с --cacert подтверждает цепочку для этой команды. Доверие в Firefox проверяется отдельно.

Связанные темы — [Вопрос 27 · Сертификаты и HTTPS](#t27) · [Комплекс 03 · Вход в домен и Firefox ESR](#p03)

[К оглавлению](#оглавление)

<a id="p30"></a>

## Комплекс 30 · Защита SSH через fail2ban

На SRV-1 нужен работающий SSH на TCP 2222, как в № 08. На SRV-2 подготовь inventory по стартовой странице. PC-1 и SRV-2 должны обращаться с разных адресов. Оставь консоль сервера доступной для проверки.

### Этап 1

На SRV-2 установите Ansible и через playbook разверните fail2ban на SRV-1. 

**SRV-2 · установка через Ansible**

```bash
cd /root/lab
cat > protect.yml <<'EOF'
- hosts: srv1
  become: true
  tasks:
    - ansible.builtin.apt:
        name: [fail2ban, python3-systemd, nftables]
        state: present
        update_cache: true
        cache_valid_time: 3600
    - ansible.builtin.service:
        name: fail2ban
        state: started
        enabled: true
EOF
ansible-playbook -i hosts.ini protect.yml -kK
```

### Этап 2

Защитите SSH на SRV-1: после трёх неверных входов блокируйте адрес на одну минуту. Проверьте блокировку с PC-1. 

На чистом стенде создаём jail.local. Правило sshd смотрит системный журнал и блокирует источник на 60 секунд при трёх ошибках в пределах десяти минут. MaxAuthTries в SSH считает ошибки внутри одного соединения, а fail2ban учитывает события в журнале.

**SRV-2 · допиши задачи один раз**

```bash
cd /root/lab
cat >> protect.yml <<'EOF'
    - ansible.builtin.copy:
        dest: /etc/fail2ban/jail.local
        mode: '0644'
        content: |
          [sshd]
          enabled = true
          filter = sshd
          backend = systemd
          port = 2222
          maxretry = 3
          findtime = 600
          bantime = 60
          banaction = nftables-multiport
      notify: Перезапустить защиту
    - ansible.builtin.command: fail2ban-client -t
      changed_when: false
  handlers:
    - name: Перезапустить защиту
      ansible.builtin.service:
        name: fail2ban
        state: restarted
EOF
ansible-playbook -i hosts.ini protect.yml -kK
```

**SRV-1 · параметры до контрольного теста**

```bash
fail2ban-client status sshd
fail2ban-client get sshd maxretry
fail2ban-client get sshd bantime
```

Для проверки используй тестовый вход с PC-1 на своём стенде по SSH на порт 2222. Сразу после трёх зарегистрированных отказов проверь состояние с локальной консоли SRV-1. Учитывай только события, которые действительно попали в журнал sshd.

**SRV-1 · во время блокировки и через минуту**

```bash
fail2ban-client status sshd
journalctl -u ssh --since '5 minutes ago' --no-pager
tail -n 25 /var/log/fail2ban.log
```

**Что показать на защите**  
Покажи адрес PC-1 в Banned IP list и его исчезновение примерно через минуту. В журнале ожидаются Ban и Unban. Если счётчик нулевой, сверь порт, backend, адрес источника и журнал службы.

Связанные темы — [Вопрос 24 · Защита рабочей станции](#t24) · [Вопрос 28 · SSH и графический доступ](#t28) · [Комплекс 08 · SSH на порту 2222](#p08) · [Подготовка · Подготовка стенда](#p00)

[К оглавлению](#оглавление)

<a id="t01"></a>

## Вопрос 01 · Запуск программ в Linux

> Какие причины могут мешать приложению запускаться в Linux? Объясните, как различаются ошибки архитектуры, библиотек, прав доступа и пользовательского профиля.

**Краткий ответ**

Начни с запуска из терминала от имени того, у кого возникла проблема. Первая строка ошибки подскажет, какой слой проверять.

**Как это работает**

Exec format error часто указывает на чужую архитектуру или повреждённый файл. Сравни file /путь/к/программе с uname -m. Если загрузчик сообщает о недостающей .so, проверь зависимости через apt-cache depends и установи подходящий пакет. ldd применяй только к доверенному файлу.

**На практике**

Permission denied бывает при отсутствии права исполнения, доступа к одному из каталогов или при noexec. Проверь namei -l и findmnt. Если у другого пользователя всё работает, проверь владельца и настройки в ~/.config. Сохрани резервную копию профиля перед тестом с чистыми настройками.

[К оглавлению](#оглавление)

<a id="t02"></a>

## Вопрос 02 · Удалённые рабочие столы

> Что предоставляет служба удалённых рабочих столов? Сравните удалённую сессию, удалённое управление отдельным компьютером и локальный вход.

**Краткий ответ**

Служба удалённых рабочих столов передаёт изображение сеанса клиенту и принимает нажатия клавиш и движения мыши. Само приложение работает на сервере и использует его ресурсы.

**Как это работает**

В отдельной RDP-сессии пользователь получает свой рабочий стол. При совместном управлении оператор видит тот же экран, что и человек за компьютером. При локальном входе клавиатура и монитор подключены непосредственно к узлу.

**На практике**

Для параллельной работы сотрудников подходят отдельные сеансы. Чтобы показать коллеге, где нажать кнопку в его окне, удобнее совместное управление с согласия пользователя.

[К оглавлению](#оглавление)

<a id="t03"></a>

## Вопрос 03 · ISO, диск и эталон

> Объясните различия ISO-образа установочного носителя, образа виртуального диска и эталонного образа системы. Какие сведения важно зафиксировать при подготовке эталона?

**Краткий ответ**

ISO хранит содержимое установочного носителя. Образ диска, например qcow2, хранит виртуальные блоки диска с разделами, загрузчиком и данными. Эталон — проверенная конфигурация для тиражирования, которая сама может храниться в qcow2.

**Как это работает**

При подготовке эталона зафиксируй версию ОС, архитектуру, режим загрузки UEFI или BIOS, разметку, драйверы, приложения, дату и контрольную сумму. Запиши порядок развертывания и восстановления.

**На практике**

Перед клонированием исключи личные данные и секреты. При первом запуске каждой копии назначь уникальные имя, machine-id и ключи SSH. Проверь на одном ПК загрузку, вход и сеть.

[К оглавлению](#оглавление)

<a id="t04"></a>

## Вопрос 04 · Доменная и локальная запись

> Чем импорт доменных пользователей отличается от создания локальных учётных записей? Какие службы и параметры клиента необходимы для доменного входа?

**Краткий ответ**

Локальная учётная запись действует на одном ПК. Доменную запись администратор создаёт в общем каталоге AD, в том числе массовым импортом из CSV. Пароль и членство в группах управляются централизованно.

**Как это работает**

Клиент через DNS находит контроллер, с помощью Kerberos подтверждает личность, а через LDAP получает сведения из каталога. В Linux SSSD связывает домен с NSS для поиска пользователей и с PAM для входа. Для Kerberos важны точные часы.

**На практике**

Если id видит пользователя, но вход невозможен, проверь политику доступа, PAM и возможность создать домашний каталог. Успешный ping до контроллера сам по себе доменный вход не проверяет.

[К оглавлению](#оглавление)

<a id="t05"></a>

## Вопрос 05 · Шифрование LUKS

> Как шифрование LUKS защищает данные на выключенном устройстве? Чем ключ восстановления отличается от пароля входа пользователя?

**Краткий ответ**

LUKS хранит на диске зашифрованные данные. Для открытия тома система использует ключ тома, доступ к которому защищают ключевые слоты. Без подходящего секрета снятый с выключенного компьютера диск нельзя просто подключить и прочитать.

**Как это работает**

Резервная парольная фраза или ключевой файл может открыть другой слот того же тома. Пароль пользователя обычно проверяется уже после открытия тома и даёт доступ к сеансу ОС.

**На практике**

Ключ восстановления хранят отдельно и проверяют заранее. После разблокировки данные доступны системе в рамках её прав. От удаления файлов и поломки диска всё равно нужна копия.

[К оглавлению](#оглавление)

<a id="t06"></a>

## Вопрос 06 · Тестирование обновлений

> Зачем организации разделяют обновления на тестовую и рабочую группы? Что нужно проверить до установки обновления и как планируют возврат?

**Краткий ответ**

Сначала обновляют несколько типичных ПК, чтобы выявить несовместимости до массовой установки. Рабочая группа получает обновление после проверки критичных программ на тестовой.

**Как это работает**

До начала запиши версии, проверь источник, свободное место, зависимости, изменения конфигурации и планируемые удаления. Выбери окно обслуживания, создай резервную копию данных и снимок системы.

**На практике**

Заранее определи условие возврата, например невозможность войти или открыть внутренний портал. После отката повтори те же тесты. Новые файлы, созданные после снимка, сохрани отдельно.

[К оглавлению](#оглавление)

<a id="t07"></a>

## Вопрос 07 · Перенос домашнего каталога

> Почему при переносе домашнего каталога важно учитывать UID, GID, права и дополнительные атрибуты? Чем перенос учётной записи отличается от переноса её файлов?

**Краткий ответ**

Файловая система хранит числовые UID владельца и GID группы. Одинаковый логин на двух машинах может относиться к разным UID, поэтому после обычного копирования файлы иногда открываются чужому пользователю.

**Как это работает**

Учётная запись включает идентификаторы, группы, оболочку, путь домой и параметры входа. Файлы содержат документы, настройки, скрытые каталоги, ссылки, права, ACL и расширенные атрибуты. Перенос одной части не создаёт другую.

**На практике**

Сверь id и stat на обоих ПК. При переносе с правами администратора rsync -aHAX --numeric-ids сохраняет в том числе жёсткие ссылки, ACL и атрибуты, если обе файловые системы их поддерживают. Проверь чтение и запись в сеансе владельца.

[К оглавлению](#оглавление)

<a id="t08"></a>

## Вопрос 08 · Образы и контейнеры

> Объясните различие образа и контейнера. Для чего контейнерному приложению нужны сеть, постоянное хранилище и проверка готовности?

**Краткий ответ**

Образ — шаблон с программой и зависимостями. Контейнер — запущенный или остановленный экземпляр образа со своими настройками и записываемым слоем. Из одного образа можно создать несколько независимых экземпляров.

**Как это работает**

Сеть Compose даёт приложению возможность обратиться к БД по имени сервиса. Публикация 8080:80 означает, что клиент приходит на порт 8080 узла, а внутри контейнера запрос принимает порт 80.

**На практике**

Именованный том хранит данные отдельно от экземпляра. Healthcheck показывает, готова ли БД принимать запросы. Процесс уже может идти, пока база ещё восстанавливает таблицы.

[К оглавлению](#оглавление)

<a id="t09"></a>

## Вопрос 09 · Inventory и playbook

> Что такое Inventory, playbook и идемпотентность в Ansible? Почему повторный запуск автоматизации не должен создавать новые дубликаты пользователей и настроек?

**Краткий ответ**

Inventory описывает узлы, группы и параметры подключения. Playbook — файл YAML, в котором перечислены целевые узлы и задачи. Модуль выполняет конкретную операцию, например установку пакета.

**Как это работает**

Идемпотентность означает, что повторное применение с теми же входными данными сохраняет желаемое состояние. Модуль user с state: present проверяет наличие записи, а безусловная команда добавления может завершиться ошибкой.

**На практике**

Проверь второй запуск. Если ничего не изменилось, для обычных задач состояния ожидается changed=0 и failed=0. Безусловный перезапуск службы даст изменение даже при прежнем конфиге, поэтому его часто вызывают обработчиком.

[К оглавлению](#оглавление)

<a id="t10"></a>

## Вопрос 10 · Коммутация и VLAN

> Для чего применяют виртуальные коммутаторы и VLAN? Чем разделение широковещательных доменов помогает управлять доступом между рабочими местами?

**Краткий ответ**

Виртуальный коммутатор пересылает Ethernet-кадры между портами по MAC-адресам. VLAN делит один коммутатор на отдельные широковещательные домены. Например, ARP-запрос клиента из VLAN 200 остаётся в этом VLAN.

**Как это работает**

Порт access относит обычные кадры к одному VLAN. Trunk переносит несколько VLAN с тегами 802.1Q. Внутреннему порту OVS можно назначить IP шлюза конкретного сегмента.

**На практике**

Для связи между VLAN нужна маршрутизация. На границе сегментов задают правила доступа, например разрешают клиентам HTTPS к серверу и ограничивают доступ к управлению. Один тег VLAN такого правила не создаёт.

[К оглавлению](#оглавление)

<a id="t11"></a>

## Вопрос 11 · Маршрутизация и OSPF

> Сравните статическую и динамическую маршрутизацию. Что такое соседство OSPF, метрика и сходимость маршрутов?

**Краткий ответ**

Статический маршрут задаёт администратор. Он удобен для простой сети с одним выходом. При динамической маршрутизации устройства обмениваются сведениями и пересчитывают пути после изменений.

**Как это работает**

OSPF обнаруживает соседей сообщениями Hello. При согласованных параметрах маршрутизаторы синхронизируют сведения о связях. Метрика пути складывается из стоимости его участков, предпочтителен меньший итог.

**На практике**

Сходимость — время и процесс перехода к согласованным маршрутам после изменения топологии. Например, после обрыва канала устройства обнаружат отказ, распространят обновление и при наличии запаса выберут обход.

[К оглавлению](#оглавление)

<a id="t12"></a>

## Вопрос 12 · Жизненный цикл компьютера

> Опишите этапы жизненного цикла компьютера и сравните ручную установку, развертывание из образа, сетевую загрузку и автоматизированную настройку. Какие сведения нужно собрать до выбора метода?

**Краткий ответ**

Сначала собирают требования, выбирают оборудование и ставят его на учёт. Затем устанавливают ОС, настраивают доступ, проверяют и передают ПК пользователю. Далее идут поддержка, обновления, замена, безопасное удаление данных и списание.

**Как это работает**

Ручная установка удобна для одного нестандартного ПК. Эталон ускоряет подготовку одинаковых моделей. PXE позволяет загрузить установщик по сети. Автоматизация применяет единые настройки и подходит также для последующих изменений. Эти методы можно сочетать.

**На практике**

Уточни количество и модели ПК, совместимость драйверов, UEFI, объём данных, лицензии, доступность сети, требования к шифрованию и допустимый простой. До массового запуска проверь один образец.

[К оглавлению](#оглавление)

<a id="t13"></a>

## Вопрос 13 · Пользовательское состояние

> Что называют виртуализацией пользовательского состояния? Чем централизованный домашний каталог отличается от переноса файлов вручную между компьютерами?

**Краткий ответ**

Виртуализация состояния отделяет документы и настройки пользователя от конкретного компьютера. При входе с другого ПК система подключает нужные ресурсы или синхронизирует профиль.

**Как это работает**

Централизованный домашний каталог хранит рабочую версию на сервере. Права и резервные копии проще контролировать в одном месте, но доступ зависит от сервера, сети и согласованности UID. Параллельная работа некоторых программ с одним профилем может вызвать конфликт.

**На практике**

При ручном переносе остаются отдельные копии. Если изменить обе, придётся выбирать актуальную. Для разовой замены ПК подходит rsync, для постоянной работы с разных мест удобен общий каталог.

[К оглавлению](#оглавление)

<a id="t14"></a>

## Вопрос 14 · Нагрузка и процессы

> Какие показатели помогают оценить состояние клиентского компьютера? Как связать высокую загрузку ресурса с конкретным приложением?

**Краткий ответ**

Проверь загрузку ядер, очередь задач, доступную память, подкачку, задержки диска, свободное место и трафик. Сравни с обычной нагрузкой в тот же период. Высокое использование памяти под кэш само по себе не означает нехватку.

**Как это работает**

В htop отсортируй процессы по CPU или памяти, запиши PID и пользователя. В atop посмотри дисковые операции и историю на время жалобы. Команда ps -fp PID покажет командную строку процесса.

**На практике**

Если окно зависает при низкой загрузке CPU, проверь ожидание диска и подкачку. Затем повтори действие и сопоставь время задержки с журналом конкретного приложения.

[К оглавлению](#оглавление)

<a id="t15"></a>

## Вопрос 15 · Файлы, печать и время

> Чем сетевой файловый ресурс отличается от домашнего каталога на клиенте? Для чего рабочему месту нужны CUPS и синхронизация времени?

**Краткий ответ**

Локальный домашний каталог лежит на диске клиента и обычно доступен без сети. Сетевой ресурс хранится на сервере и может быть общим или личным. Домашний каталог тоже можно разместить на сетевом ресурсе.

**Как это работает**

CUPS принимает задания, ведёт очередь, выбирает принтер и передаёт данные, например по IPP. Выбор принтера по умолчанию определяет, куда уйдёт задание без явного указания очереди.

**На практике**

Синхронизация часов нужна для Kerberos, проверки сроков сертификатов и сопоставления журналов. Часовой пояс меняет отображение времени, а NTP корректирует сами часы.

[К оглавлению](#оглавление)

<a id="t16"></a>

## Вопрос 16 · Жизненный цикл приложения

> Какие этапы включает жизненный цикл приложения на рабочем месте? Что следует учитывать при установке, обновлении, удалении и возврате к предыдущей версии?

**Краткий ответ**

Путь приложения проходит от заявки и выбора версии до установки, проверки, обновления и удаления. До установки оцени источник, подпись, лицензию, архитектуру, зависимости и совместимость с рабочими файлами.

**Как это работает**

Обновление проверь на тестовом ПК с копией профиля. Открой старый документ и сохрани копию. Заранее сохрани старый пакет, совместимые зависимости и данные, поскольку новая версия может изменить формат профиля.

**На практике**

В Debian remove обычно оставляет системные конфигурационные файлы пакета, purge удаляет и их. Пользовательские файлы в домашнем каталоге требуют отдельного решения. После возврата проверь и версию, и документы.

[К оглавлению](#оглавление)

<a id="t17"></a>

## Вопрос 17 · Ansible на рабочих местах

> Как Ansible использует Inventory и удалённый доступ для настройки рабочего места? Что означает идемпотентная установка приложения?

**Краткий ответ**

Управляющий узел читает из inventory адрес, порт SSH и пользователя. По SSH он запускает модули на целевом ПК. Для большинства модулей Linux нужен Python, для установки пакетов обычно используют become и sudo.

**Как это работает**

Задача apt со state: present устанавливает приложение, если его нет. Повторный запуск оставляет имеющуюся установку. Для одинаковой версии на всех ПК её нужно явно зафиксировать и обеспечить доступность в репозитории.

**На практике**

Сначала проверь ansible.builtin.ping, затем примени playbook к одному узлу через --limit. Повтори запуск, проверь вывод и открой приложение в пользовательском сеансе.

[К оглавлению](#оглавление)

<a id="t18"></a>

## Вопрос 18 · Zero Touch Installation

> Чем Zero Touch Installation отличается от установки, требующей ручного ввода основных параметров? Какие данные должны быть подготовлены до запуска такой установки?

**Краткий ответ**

При обычной установке оператор на каждом ПК выбирает язык, диск, сеть и учётную запись. В Zero Touch Installation эти решения заранее записаны в конфигурацию, после старта установка проходит без диалогов.

**Как это работает**

Подготовь загрузочную среду, источник ОС, правила выбора целевого диска, разметку, локаль, имена узлов, сеть, пакеты, драйверы, политику учётных записей и защищённую доставку секретов.

**На практике**

Особенно опасна ошибка выбора диска. Сначала проверь сценарий на пустой тестовой ВМ, затем убедись, что машина загружается с диска и повторная сетевая загрузка не стирает систему.

[К оглавлению](#оглавление)

<a id="t19"></a>

## Вопрос 19 · Приёмка приложения

> Какие проверки нужно выполнить после установки настольного приложения? Почему важно учитывать источник пакета, зависимости и учётную запись, под которой запускается программа?

**Краткий ответ**

Убедись, что установлена согласованная версия из доверенного источника и все зависимости разрешены. Сравни apt-cache policy с dpkg-query, проверь apt-get check и наличие ярлыка.

**Как это работает**

Войди обычным пользователем. Запусти программу через меню, открой тестовый документ, сохрани копию, закрой и открой её снова. Проверь ассоциации файлов, язык, доступ к сети и сохранение настроек после повторного входа.

**На практике**

Запуск от root скрывает ошибки прав и может оставить файлы профиля владельцу root. Если программа не стартует, повтори запуск из терминала того же пользователя и запиши сообщение.

[К оглавлению](#оглавление)

<a id="t20"></a>

## Вопрос 20 · Инкапсуляция GRE

> Объясните инкапсуляцию GRE и различие внешнего и внутреннего пакета. Обеспечивает ли GRE шифрование передаваемых данных?

**Краткий ответ**

GRE добавляет к исходному пакету заголовок GRE и внешний IP-заголовок. Внешние адреса нужны промежуточным маршрутизаторам, внутренние сохраняют фактических отправителя и получателя. На дальнем конце оболочку снимают.

**Как это работает**

При запросе SRV-1 к SRV-2 внутри идут 10.20.10.10 → 10.30.10.10, снаружи 172.20.1.2 → 172.20.2.2. Адреса 10.255.0.1 и .2 принадлежат интерфейсам туннеля и служат следующими узлами.

**На практике**

GRE использует IP-протокол 47 и сам не шифрует трафик. Для конфиденциальности нужен защищённый транспорт, например IPsec. Дополнительные заголовки уменьшают доступный MTU.

[К оглавлению](#оглавление)

<a id="t21"></a>

## Вопрос 21 · RAID и резервные копии

> Чем RAID отличается от резервной копии? Сравните полное, инкрементное и дифференциальное копирование пользовательских данных.

**Краткий ответ**

RAID объединяет диски. Некоторые уровни позволяют пережить отказ накопителя, но удаление файла сразу отражается на массиве. Копия хранит прежнее состояние и должна быть доступна отдельно от исходного устройства.

**Как это работает**

Полная копия содержит всё выбранное. Инкрементная хранит изменения с последнего соответствующего резервирования. Дифференциальная хранит все изменения с последней полной копии.

**На практике**

Если полная копия была в воскресенье, то для восстановления за среду при инкрементной схеме нужны воскресенье и три приращения. При дифференциальной хватит воскресенья и среды. Проверяй восстановление в отдельную папку.

[К оглавлению](#оглавление)

<a id="t22"></a>

## Вопрос 22 · Инвентаризация

> Какие сведения входят в инвентарную запись компьютера? Объясните, зачем администратору получать данные о системе автоматически и сохранять их по каждому узлу.

**Краткий ответ**

Запиши инвентарный и серийный номера, имя, модель, CPU, объём памяти и дисков, MAC, IP, версию ОС, программы, владельца или подразделение, место и время проверки.

**Как это работает**

Автосбор через Ansible уменьшает ошибки переписывания. Факты ansible_facts дают сведения об узле. Отдельная запись для каждого ПК позволяет сравнить версии, найти пропущенные обновления и проследить изменения.

**На практике**

IP может измениться по DHCP, поэтому привязывай историю к устойчивому идентификатору. При замене ПК зафиксируй новый серийный номер и повтори сбор. Пароли в отчёт не включай.

[К оглавлению](#оглавление)

<a id="t23"></a>

## Вопрос 23 · Минимальные привилегии

> Объясните принцип наименьших привилегий. Сравните обычные права Linux, ACL и профили AppArmor или SELinux как средства ограничения доступа.

**Краткий ответ**

Давай пользователю или службе ровно те действия, ресурсы и срок доступа, которые нужны для задачи. Например, веб-серверу обычно достаточно читать статические страницы и записывать журнал.

**Как это работает**

Права rwx относятся к владельцу, группе и остальным. ACL позволяют уточнить права для отдельных пользователей и групп. Для каталога x означает возможность прохода, а w вместе с x позволяет менять состав записей.

**На практике**

AppArmor ограничивает процесс профилем с правилами путей и операций. SELinux применяет политику на основе меток и типов. Даже при разрешении обычными правами обязательная политика может запретить доступ.

[К оглавлению](#оглавление)

<a id="t24"></a>

## Вопрос 24 · Защита рабочей станции

> Чем защита конечной точки отличается от фильтрации трафика на маршрутизаторе? Какие события должны попадать в журнал безопасности рабочей станции?

**Краткий ответ**

Маршрутизатор контролирует проходящий трафик по адресам, протоколам и портам. Он не наблюдает все локальные действия. На ПК можно контролировать запуск процессов, файлы, съёмные носители, права и состояние обновлений.

**Как это работает**

Регистрируй успешные и неудачные входы, повышение прав, создание учётных записей, изменения защитных настроек, остановку служб, обнаружение угроз и карантин. Указывай время, узел, пользователя, источник и результат.

**На практике**

Например, при проблеме входа сопоставь время отказа SSH с журналом fail2ban. Настрой ограничение доступа к журналам и срок хранения. Сами пароли и закрытые ключи туда попадать не должны.

[К оглавлению](#оглавление)

<a id="t25"></a>

## Вопрос 25 · DHCP и DNS

> Как клиент получает адрес по DHCP? Объясните назначение аренды, резервации, DNS-сервера и записи имени узла.

**Краткий ответ**

При первом получении адреса клиент рассылает Discover. Сервер предлагает параметры в Offer, клиент выбирает предложение через Request, сервер подтверждает его сообщением ACK. Эти четыре шага называют DORA.

**Как это работает**

Аренда ограничивает срок использования адреса. Резервация связывает клиентский идентификатор или MAC с определённым адресом. В задании PC-1 получает 10.20.20.5, шлюз 10.20.20.1 и DNS 10.20.10.10.

**На практике**

DNS-сервер отвечает на запросы имён. Запись A связывает имя с IPv4, PTR служит для обратного поиска. Выдача адреса по DHCP сама по себе не гарантирует создание записи DNS.

[К оглавлению](#оглавление)

<a id="t26"></a>

## Вопрос 26 · Веб-доступ и прокси

> Сравните прямое подключение к веб-сайту, прямой прокси и обратный прокси. Где пользователь вводит данные при веб-аутентификации?

**Краткий ответ**

При прямом подключении браузер обращается к серверу сайта. Прямой прокси принимает запросы от клиента и выходит в сеть от его имени. Обратный прокси принимает запросы к опубликованным именам и выбирает внутренний сервер.

**Как это работает**

В комплексе 01 оба имени указывают на EDGE-1. По заголовку Host Nginx выбирает блок server_name и передаёт запрос по proxy_pass. Для web включена дополнительная проверка пользователя, для apps её нет.

**На практике**

При HTTP Basic браузер получает 401 и показывает окно логина и пароля. При форме входа данные вводят на странице приложения. Basic кодирует данные без шифрования, поэтому за пределами изолированной лаборатории нужен HTTPS.

[К оглавлению](#оглавление)

<a id="t27"></a>

## Вопрос 27 · Сертификаты и HTTPS

> Как связаны центр сертификации, сертификат веб-сервера и доверенное хранилище клиента? Какие причины могут вызвать предупреждение HTTPS?

**Краткий ответ**

Сервер создаёт пару ключей и запрос CSR. Центр сертификации подписывает сертификат, связывающий имя сайта с открытым ключом. Сервер доказывает владение закрытым ключом при установлении TLS-соединения.

**Как это работает**

Браузер строит цепочку до известного корневого сертификата, сверяет имя с SAN, срок действия и назначение. В доверенное хранилище клиента импортируют только публичный сертификат проверенного центра.

**На практике**

Причины предупреждения включают неизвестный центр, неполную цепочку, неверное время, истёкший срок или несовпадение имени. Если в SAN только web.campus.test, переход по IP вызовет ошибку даже при доверенном центре.

[К оглавлению](#оглавление)

<a id="t28"></a>

## Вопрос 28 · SSH и графический доступ

> Сравните удалённую командную сессию SSH и графический удалённый рабочий стол. Как ключевая аутентификация и ограничение прав снижают риск удалённого доступа?

**Краткий ответ**

SSH даёт командную оболочку, удалённое исполнение команд и передачу файлов по SFTP. RDP передаёт графический сеанс с окнами и вводом. Для администрирования службы удобен SSH, для работы в графическом редакторе — RDP.

**Как это работает**

При ключевом входе открытый ключ размещают у разрешённого пользователя на сервере. Закрытый ключ остаётся у клиента и подписывает данные сеанса. Его защищают парольной фразой. Отпечаток ключа самого сервера сверяют отдельно.

**На практике**

Ограничь список пользователей, адреса источников и доступные команды sudo. Проверяй новую сессию до закрытия старой. Перенос SSH на порт 2222 сам по себе не решает задачу контроля доступа.

[К оглавлению](#оглавление)

<a id="t29"></a>

## Вопрос 29 · Готовность рабочего места

> Какие проверки подтверждают готовность клиентского компьютера к работе в организации? Как связаны адресация, учётная запись, приложение, сертификат и инвентарная запись?

**Краткий ответ**

Иди по пути пользователя. Проверь адрес, маску, шлюз, DNS и часы. Войди штатной учётной записью, открой домашний каталог, внутренний сайт по имени, документ и принтер.

**Как это работает**

Каждый шаг зависит от предыдущего. Ошибка DNS мешает обнаружить контроллер и сайт, неверные часы влияют на Kerberos и TLS, а отсутствие прав может помешать сохранению документа даже при рабочем приложении.

**На практике**

Зафиксируй имя, IP, идентификатор устройства, версии ПО, результат тестов и дату в инвентарной записи. Критерий сдачи — пользователь после перезапуска повторяет рабочий сценарий без прав администратора.

[К оглавлению](#оглавление)

<a id="t30"></a>

## Вопрос 30 · Загрузка по PXE

> Опишите последовательность сетевой загрузки клиента. Для чего в PXE-среде нужны DHCP, TFTP и источник загрузочных файлов?

**Краткий ответ**

Прошивка UEFI или BIOS запускает сетевую карту. Клиент получает параметры сети через DHCP и сведения о загрузочном сервере и файле через DHCP либо ProxyDHCP. Файл выбирают под архитектуру и режим загрузки.

**Как это работает**

В классическом PXE небольшой загрузчик передаётся по TFTP. Он читает конфигурацию, загружает ядро и initrd. Установщик получает пакеты или образ из источника, например по HTTP или NFS.

**На практике**

Если адрес не получен, начни с VLAN и DHCP. При наличии адреса и тайм-ауте проверь доступность TFTP и путь к файлу. Если появился установщик, но нет пакетов, проверь URL репозитория и маршрутизацию.

[К оглавлению](#оглавление)