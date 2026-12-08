## 9. Контейнеризация

- **Способ установки Docker Engine и версия:** установлен из официального репозитория Docker. Версия: `29.9.2`.
- **Участники группы docker:** пользователь `devops`.
- **Расположение проекта на сервере:** `~/app`.
- **Расположение файла .env и его права:** `~/app/.env`, права `600`.
- **Публикуемые порты и адреса:** приложение — `127.0.0.1:5000:5000`. Порт СУБД `5432` не публикуется.
- **Именованные тома:** `app_db_data` (данные PostgreSQL).
- **Конфигурация обратного прокси-сервера:** Nginx, `location /app/` -> `proxy_pass http://127.0.0.1:5000/;`.

## 10. Ansible

- **Расположение проекта:** `ansible/` в репозитории `devops-course-2026` (в файловой системе WSL, `~/devops-course-2026/ansible`).
- **Управляющий и управляемый узлы:** управляющий узел — WSL (Ubuntu, Ansible `2.20.1`); управляемый узел — VM `devops-vm` (`192.168.56.101`, Ubuntu Server `26.04.1 LTS`, SSH на порту `22`).
- **Inventory:** `ansible/inventory/bootstrap.ini` (первичная настройка), `ansible/inventory/prod.ini` (основная эксплуатация по умолчанию через `ansible.cfg`).
- **Учётные записи bootstrap и prod:** первичный запуск — `student` (пароль и sudo-пароль задаются интерактивно); последующие неинтерактивные запуски — `devops` по SSH-ключу `~/.ssh/devops_vm` с `NOPASSWD:ALL`. Пароли и закрытый ключ в репозитории не хранятся.
- **Роли и их ответственность:**
  - `base` — проверка платформы, базовые пакеты (`python3-debian`, `python3-requests` и др.), официальный репозиторий Docker и служба `docker`;
  - `ssh` — пользователь `devops`, установка открытого ключа, `sudoers` (`NOPASSWD:ALL`), hardening SSH (`00-ansible-hardening.conf`), правила UFW (`22`, `80`);
  - `nginx` — установка Nginx, шаблон reverse proxy (`devops-ci-app.conf.j2`), отключение `default`, включение ресурса, проверка `nginx -t` и перезагрузка;
  - `app` — добавление `devops` в группу `docker`, загрузка GHCR-образа по SHA, запуск контейнера на `127.0.0.1:5000:5000`, проверка `uri` `/health`.
- **Образ GHCR:** `ghcr.io/xoston/devops-ci-app`
- **Полный SHA образа:** `f61ee3cdfc28c3d62531939e7841086ac954c8b5` (задан в `ansible/group_vars/all.yml`).
- **Порты и health endpoint:** контейнер слушает `127.0.0.1:5000:5000`, внешний трафик принимает Nginx на порту `80`; health endpoint — `/health` (`http://127.0.0.1:5000/health` локально и `http://192.168.56.101/health` через Nginx).
- **Первичный запуск (bootstrap):** `ansible-playbook -i inventory/bootstrap.ini site.yml --ask-pass --ask-become-pass` (на Ubuntu 26.04 с `sudo-rs` дополнительно `-e ansible_become_exe=/usr/bin/sudo.ws`).
- **Повторный (неинтерактивный) запуск:** `ansible-playbook site.yml` (из каталога `ansible/`).
- **Read-only аудит конфигурации:** `ansible-playbook verify.yml` (из каталога `ansible/`).
