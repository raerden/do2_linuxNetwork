# Part 7. NAT


Установка веб-сервера Apache общедоступным \
/etc/apache2/ports.conf на ws22 и r1 измени строку Listen 80 на Listen 0.0.0.0:80

![apache2](images/part7/1.png)

Запуск веб-сервера Apache 

`service apache2 start`

![apache2](images/part7/2.png)

`netstat -tlnp | grep :80` - проверить что порт 80 прослушивается

## настройка firewall.sh

`nano /etc/firewall.sh`

Запрещающее правило на форвардинг \
`iptables --policy FORWARD DROP`

запуск firewall \
`chmod +x /etc/firewall.sh` \
`/etc/firewall.sh` 

![firewall](images/part7/3.png)

Проверка связи \
ws22 -> r1 `ping 10.100.0.11`

![firewall](images/part7/4.png)

r1-> ws22 `ping 10.20.0.20`

![firewall](images/part7/5.png)

Правило: \
`iptables -P FORWARD DROP` \
запрещает все виды пакетов

## Разрешить маршрутизацию всех пакетов протокола ICMP.

Последующее правило:\
`iptables -A FORWARD -p icmp -j ACCEPT` \
создает исключение для пакетов ICMP

![firewall](images/part7/6.png)

Проверка связи \
ws22 -> r1 `ping 10.100.0.11`

![firewall](images/part7/7.png)

`iptables -A FORWARD -p icmp -j ACCEPT` \
-A FORWARD - добавляет правило в конец цепочки FORWARD. \
-p icmp - правило применяется только к пакетам протокола ICMP. \
-j ACCEPT - такие пакеты разрешается пересылать.

## Включение SNAT. маскирование всех локальных IP на адрес роутера r2

Разрешаем все tcp пакеты \
`iptables -A FORWARD -p tcp -j ACCEPT` \

Правило: \
`iptables -t nat -A POSTROUTING -s 10.20.0.0/26 -o enp0s8 -j SNAT --to-source 10.100.0.12`

**-t nat** - указывает что работает с таблицей NAT (network address translation), где хранятся правила для изменения адресов \
**-A POSTROUTING** - добавляет правило в цепочку POSTROUTING, которая применяется к пакетам после того, как будет принято решение о маршрутизации, прямо перед их отправкой из интерфейса \
**-s 10.20.0.0/26** - указывает источник (source) пакетов — вашу внутреннюю сеть. Все пакеты из этого диапазона будут обработаны \
**-o enp0s8** - определяет выходной (output) интерфейс. Пакеты, уходящие через этот интерфейс, будут замаскированы. enp0s8 смотрит в сторону r1 \
**SNAT --to-source 10.100.0.12** - маскирование источника для пакетов из сети 10.20.0.0/26. Замена IP внутреннего источника на IP роутера 10.100.0.12

## Включение DNAT на порту 8080

`iptables -t nat -A PREROUTING -i enp0s8 -p tcp --dport 8080 -j DNAT --to-destination 10.20.0.20:80`

**-A PREROUTING** - обработать пакет перед роутингом во внутреннюю сеть
**-p tcp --dport 8080** - запрос по протоколу tcp на порт 8080 
**-j DNAT --to-destination 10.20.0.20:80** - направить на машину 10.20.0.20 и порт 80

![firewall](images/part7/8.png)

## Проверки tcp соединений с сервером apache2

r1 - ws22 `telnet 10.100.0.12 8080` - выполняем запрос на адрес роутера r1 и порт 8080. Он будет перенаправлен на 10.20.0.20:80

![firewall](images/part7/9.png)

ws22 - r1 `telnet 10.10.0.1 80` - выполняем запрос на адрес роутера r1, порт 80. Router r2 заменит IP с внутреннего запроса 10.20.0.20 на свой адрес 10.100.0.12

![firewall](images/part7/10.png)