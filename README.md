# ansible_docker_service# Минимальный Ansible Playbook для сбора Docker Swarm сервисов

## Описание
Этот playbook собирает список сервисов Docker Swarm без установки каких-либо пакетов на хост-машину.

## Структура файлов
```
├── collect_docker_services.yml    # Основной playbook
├── inventory.yml                  # Инвентарь с настройками подключения
└── README_ANSIBLE.md              # Эта инструкция
```

## Использование

1. **Настройте инвентарь** (`inventory.yml`):
   - Укажите IP-адреса Docker Swarm нод
   - Настройте SSH доступ (ключи или пароль)
   - Пример уже настроен для manager-ноды

2. **Запустите playbook**:
   ```bash
   ansible-playbook -i inventory.yml collect_docker_services.yml
   ```

3. **Результат**:
   - CSV файл будет создан локально с именем `docker_services_<hostname>.csv`
   - Формат CSV: `Service Name,Mode,Replicas,Image,Ports`

## Требования
- Ansible установлен на машине, с которой запускается playbook
- SSH доступ к Docker Swarm нодам
- Пользователь на нодах имеет права на выполнение `docker service ls`

## Принцип работы
1. Playbook подключается к нодам через SSH
2. Выполняет команду `docker service ls` с форматированием в CSV
3. Сохраняет результат локально в CSV файл
4. Не устанавливает ничего на удаленные хосты

## Пример вывода CSV
```
Service Name,Mode,Replicas,Image,Ports
nginx,replicated,1/1,nginx:latest,*:80->80/tcp
redis,global,3/3,redis:alpine,
postgres,replicated,1/1,postgres:13,
```

## Настройка для разных окружений

Для production можно добавить:
- Переменные окружения в `group_vars/`
- Шифрование секретов с ansible-vault
- Проверку версии Docker перед выполнением
- Обработку ошибок подключения