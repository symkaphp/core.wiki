# INSTALL to v1.0.0

## Начало работы с существующим бандлом.
1. Создаем веб-приложение symfony 4.4.* ([установка symfony](https://symfony.com/doc/4.4/setup.html))

```console
symfony new --version=4.4 --full my-new-project`
```

2. Переходим в папку проекта и создаем папку symka

```console
cd my-new-project
mkdir symka
```
3.  Переходим в папку symka и клонируем репозиторий

```console
cd symka
git clone git@github.com:symkaphp/core.git
```

### Настройка
1. Добавляем пространство имен в автозагрузчик. Добавляем в файл composer.json
```json
 "autoload": {
        "psr-4": {
            "App\\": "src/",
            "Symka\\Core\\": "symka/core/src/"
        }
    },
    "autoload-dev": {
        "psr-4": {
            "App\\Tests\\": "tests/",
            "Symka\\Tests\\": "symka/core/tests/"
        }
    },
```
2. Запускаем инстал композера для активации автозагрузки