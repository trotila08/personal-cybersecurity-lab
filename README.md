# Personal Cybersecurity Lab

Учебная лаборатория с виртуальной Linux-машиной, изолированной сетью и удалённым доступом по SSH.

## Цель

- создать виртуальную машину с Ubuntu Server;
- настроить изолированную сеть между Windows и Ubuntu;
- определить IP-адрес виртуальной машины;
- проверить сетевую доступность командой `ping`;
- проверить удалённое подключение по SSH;
- настроить базовый межсетевой экран UFW;
- разрешить SSH только с Windows-хоста и запретить Telnet;
- сохранить результаты и скриншоты в GitHub.

## Конфигурация

| Компонент | Значение |
|---|---|
| Гипервизор | Oracle VirtualBox 7.2.16 |
| Гостевая ОС | Ubuntu Server 26.04.1 LTS |
| Имя VM | `cyberlab-ubuntu` |
| Пользователь | `cyberlab` |
| Оперативная память | 2048 МБ |
| Процессоры | 2 vCPU |
| Виртуальный диск | 25 ГБ |
| Сетевой режим | Host-only Adapter |
| IP Windows | `192.168.56.1/24` |
| IP Ubuntu | `192.168.56.101/24` |
| SSH-порт | TCP 22 |

## Схема сети

```text
Windows host (192.168.56.1)
          |
          | VirtualBox Host-Only Network
          |
Ubuntu VM (192.168.56.101)
```

Сеть Host-only позволяет Windows и Ubuntu обмениваться данными, но не предоставляет виртуальной машине прямой доступ во внешнюю сеть.

## Ход работы

### 1. Создание виртуальной машины

В Oracle VirtualBox создана VM `cyberlab-ubuntu` и установлена Ubuntu Server 26.04.1 LTS.

### 2. Настройка изолированной сети

Для первого сетевого адаптера выбран режим `Host-only Adapter` и интерфейс `VirtualBox Host-Only Ethernet Adapter`.

![Настройка Host-only Adapter](screenshots/00-virtualbox-host-only.jpg)

### 3. Проверка IP-адреса

В Ubuntu выполнена команда:

```bash
ip -br address
```

Интерфейс `enp0s3` получил адрес `192.168.56.101/24`.

![IP-адрес Ubuntu](screenshots/01-ip-address.png)

### 4. Проверка ping

В Windows PowerShell выполнена команда:

```powershell
ping 192.168.56.101
```

Получено 4 ответа из 4, потеря пакетов — 0%.

![Успешная проверка ping](screenshots/03-ping.png)

### 5. Установка и проверка SSH

В Ubuntu установлен и запущен OpenSSH Server:

```bash
sudo apt update
sudo apt install -y openssh-server
sudo systemctl enable --now ssh.service
systemctl is-active ssh.service
```

Подключение из Windows:

```powershell
ssh cyberlab@192.168.56.101
```

После подключения команда `hostname` вернула `cyberlab-ubuntu`.

![Успешное подключение по SSH](screenshots/02-ssh-login.png)

## 087 — Basic Firewall Setup

### 6. Базовая настройка UFW

Сначала проверено исходное состояние межсетевого экрана:

```bash
sudo ufw status verbose
```

UFW был установлен, но находился в состоянии `inactive`. Перед его включением добавлено правило, разрешающее SSH только с Windows-хоста `192.168.56.1`. Это предотвращает потерю удалённого доступа после активации firewall:

```bash
sudo ufw allow from 192.168.56.1 to any port 22 proto tcp comment 'SSH from Windows host'
```

Затем настроены политики по умолчанию: входящие подключения запрещены, а исходящие разрешены.

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw enable
```

Для демонстрации запрещённого соединения добавлена явная блокировка Telnet. Этот протокол использует TCP-порт 23 и не шифрует передаваемые данные.

```bash
sudo ufw deny 23/tcp comment 'Block Telnet'
sudo ufw status numbered
```

Итоговые правила:

1. TCP-порт 22 разрешён только для `192.168.56.1`;
2. TCP-порт 23 запрещён для IPv4;
3. TCP-порт 23 запрещён для IPv6;
4. остальные входящие соединения блокируются политикой `deny incoming`.

![Активные правила UFW](screenshots/04-ufw-rules.jpg)

### 7. Проверка разрешённого и запрещённого соединений

С Windows-хоста выполнена проверка TCP-портов:

```powershell
Test-NetConnection 192.168.56.101 -Port 22
Test-NetConnection 192.168.56.101 -Port 23
```

Порт 22 вернул `TcpTestSucceeded: True`, поэтому разрешённое SSH-соединение доступно. Порт 23 вернул `TcpTestSucceeded: False`, что соответствует запрещающему правилу UFW.

![Проверка портов 22 и 23](screenshots/05-ufw-port-tests.png)

После включения UFW также выполнен повторный вход по SSH. Команда `hostname` вернула `cyberlab-ubuntu`, поэтому удалённый доступ сохранился.

![SSH после включения UFW](screenshots/06-ssh-after-ufw.png)

## Результат

Виртуальная Linux-машина создана и подключена к изолированной Host-only сети. Связь между Windows и Ubuntu подтверждена с помощью `ping`, а удалённый вход — с помощью SSH. UFW активирован с политикой запрета входящих соединений: SSH разрешён только с Windows-хоста, а Telnet явно заблокирован. Доступность обоих портов проверена с помощью `Test-NetConnection`.

## Примечание по безопасности

Пароли, приватные SSH-ключи и другие секреты в репозитории не хранятся.
