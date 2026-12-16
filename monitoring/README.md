# Мониторинг учебной VM

На VM запустите стек из каталога monitoring:

    sudo docker compose config -q
    sudo docker compose up -d

На управляющем компьютере откройте SSH-туннель:

    ssh -N -o ExitOnForwardFailure=yes -L 127.0.0.1:9090:127.0.0.1:9090 -L 127.0.0.1:3000:127.0.0.1:3000 devops

Prometheus Targets доступен на http://127.0.0.1:9090/targets.
Grafana доступна на http://127.0.0.1:3000. Импортируйте dashboard.json.

Для остановки стека с сохранением томов выполните sudo docker compose down.
