# Домашнее задание к занятию «Система мониторинга Zabbix»

**Студент:** Рустам Расулов

---

## Задание 1. Установка Zabbix Server с веб-интерфейсом

### 1. Скриншот авторизации в админке Zabbix

![Авторизация в панели управления Zabbix](путь/к/вашему/скриншоту.png)

### 2. Использованные команды для установки

#### Установка PostgreSQL
```bash
apt update
apt install postgresql -y
systemctl status postgresql
```

#### Подключение репозитория Zabbix 8.0 LTS и установка компонентов (Server, Frontend, Agent)
```bash
wget https://zabbix.com
dpkg -i zabbix-release_latest_8.0+ubuntu26.04_all.deb
apt update
apt install zabbix-server-pgsql zabbix-frontend-php php8.6-pgsql zabbix-apache-conf zabbix-sql-scripts zabbix-agent -y
```

#### Создание пользователя, базы данных и импорт схемы PostgreSQL
```bash
sudo -u postgres createuser --pwprompt zabbix
sudo -u postgres createdb -O zabbix zabbix
zcat /usr/share/zabbix/sql-scripts/postgresql/server.sql.gz | sudo -u zabbix psql zabbix
```

#### Настройка конфигурации Zabbix Server и запуск служб
```bash
sed -i 's/# DBPassword=/DBPassword=<пароль_от_БД>/' /etc/zabbix/zabbix_server.conf
systemctl restart zabbix-server zabbix-agent apache2
systemctl enable zabbix-server zabbix-agent apache2
```
