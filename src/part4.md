# Part 4.1. Утилита iptables

**Создай файл /etc/firewall.sh, имитирующий файрвол, на ws1 и ws2:**

Правила в firewall.sh выполняются сверху вниз. И прерываются на первой строке удовлетворяющему условию \
Сначала открываем доступ на порты 22 и 80 

### ws1 firewall.sh

Вначале пишем <span style="color:red">**запрещающее**</span> правило. \
Следующее за ним, <span style="color:green">**разрешающее**</span>, правило не будет выполняться.

`nano /etc/firewall.sh` 

![firewall](images/part4/1.png)


### ws2 firewall.sh

Вначале пишем <span style="color:green">**разрешающее**</span> правило. \
Следующее за ним, <span style="color:red">**запрещающее**</span>, правило не будет выполняться.

![firewall](images/part4/2.png)


### Запуск firewall.sh

`chmod +x /etc/firewall.sh` \
`/etc/firewall.sh` 

![firewall](images/part4/3.png)

### PING обоих машин

![firewall](images/part4/4.png)


## 4.2. NMAP не отвечающей на PING машины ws1

`Host is up`

![firewall](images/part4/5.png)