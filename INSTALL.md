# INSTALL to v1.5.1 
[INSTALL CHENGE_LOG](https://github.com/symkaphp/core/wiki/INSTALL_CHANGE_LOG)

## Начало работы с существующим бандлом.
1. Создаем веб-приложение symfony 4.4.* ([установка symfony](https://symfony.com/doc/4.4/setup.html))

```console
symfony new --version=4.4 --full my-new-project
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

4. Добавляем бандл в автозагрузку composer.json

```json
...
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
...
```
5. Запусаем композер для инициализации автозагрузки бандла

```console
composer install
```

6. Добавляем бандл в проект. Добавляем в файл config/bundles.php

```php

use Symka\Core\SymkaCoreBundle;
return [
    ...
    SymkaCoreBundle::class => ['all' => true],
];

```
7.  Ставим бандл [Knp Paginator](https://github.com/KnpLabs/KnpPaginatorBundle)

```console
composer require knplabs/knp-paginator-bundle
```

8.  Для того, чтобы работали наши шаблоны, устанавливаем бандл templating

```console
composer require symfony/templating
```

9. Добавляем поддержку этого шаблонизатора в проект, редактируем файл config/packages/framework.yaml

```yml
framework:
  ...
  templating:
        engine: ['twig']
```
10.  Добавляем роуты бандла. Создаем фаил config/routes/symka_core.yaml c таким содержимым:

```yaml
symka_core:
  resource: "@SymkaCoreBundle/Resource/config/routes/all.xml"
```
11. [Добавить и настроить бандл миграций доктрины](https://symfony.com/doc/master/bundles/DoctrineMigrationsBundle/index.html)

12. Настраиваем окружение, если оно еще не настроено.
    Находим файл .env в корне веб-приложения симфони и сохраняем его с именем .env.local 
   Смотрим на значение переменной APP_ENV оно должно быть dev, Находим переменную DATABASE_URL и указываем параметры своей локальной базы
13. Если база еще не созана - запускаем команду

```console
php bin/console doctrine:database:create
```
14. Создаем и выполняем миграции

```console
php bin/console doctrine:migrations:diff
php bin/console doctrine:migrations:migrate
```

15. [Добавляем поддержку фикстур](https://symfony.com/doc/master/bundles/DoctrineFixturesBundle/index.html) 

***

Этот бандл не содержит верстки. Верстка находится в каталогах [основного проекта](https://github.com/symkaphp/symka). Верстку можно использовать из него. Для этого, где-то в отдельной папке, создаем проект, если его не было:
```console
composer create-project symka/symka-build
```
или если проект уже существует
```console
composer update
```
и скопировать папки public и templates

Запускаем сервер

```console
symfony server:start
```
