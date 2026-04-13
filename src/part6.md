# Part 6. Динамическая настройка IP с помощью DHCP

*DHCP
(Dynamic Host Configuration Protocol) — это сетевой протокол, позволяющий устройствам (компьютерам, смартфонам, роутерам) автоматически получать IP-адрес, маску подсети, шлюз по умолчанию и адреса DNS-серверов*

### 1)

## r2 /etc/dhcp/dhcpd.conf конфигурация службы DHCP

![DHCP](images/part6/1.png)

`dhcpd -t -cf /etc/dhcp/dhcpd.conf` - проверить корректность файла конфигурации dhcpd.conf

`systemctl restart isc-dhcp-server` - перезагрузить службу DHCP




### 2)

## ws21 netplan to dhcp

![DHCP](images/part6/2.png)

*DHCP выдала IP 10.20.0.2*

`dhclient -v enp0s8` - вручную запросить адрес DHCP на интерфейс


## ws22 ping to ws21 10.20.0.2

![DHCP](images/part6/3.png)


## ws11 macaddress

<span style="color:red">*в настройках VirtualBox также нужно установить мак адрес 1010101010ba*</span> \
иначе супервизор VirtualBox ждет ответа на свой мак адрес, а не тот что установлен в эмулируемой системе в netplan

![DHCP](images/part6/4.png)


## r1 dhcpd.conf привязка выдачи IP к MAC адресу

![DHCP](images/part6/5.png)

## ws11 получила DHCP адрес 10.10.0.7 по своему MAC 10.10.10.10.10.ba 

![DHCP](images/part6/8.png)



Хранение аренды IP адресов службы DHCP в файле \
`/var/lib/dhcp/dhclient.leases`

Отменить все аренды IP адресов \

`sudo rm /var/lib/dhcp/dhclient.leases`

## ws11 ping to ws22 10.20.0.20

![DHCP](images/part6/6.png)

## ws22 ping to ws11 10.10.0.7

![DHCP](images/part6/7.png)


## ws21 обновление IP-адреса

![DHCP](images/part6/9.png)

Использовал команду запроса нового IP адреса у службы DHCP \
`dhclient -v enp0s8`