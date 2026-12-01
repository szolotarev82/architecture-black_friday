# pymongo-api

## Как запустить

Поменяйте рабочую директорию на sharding-repl-cache.

Запускаем mongodb и приложение

```shell
docker compose up -d
```

Инициализируем mongodb

```shell
./scripts/mongo-init.sh
```

Количество документов в каждом шарде отображается в выводе скрипта в самом конце.

## Как проверить

- Откройте в браузере http://localhost:8080
- Для вызова API через Swagger используйте имя коллекции helloDoc
- По окончании тестирования выполните docker compose down -v