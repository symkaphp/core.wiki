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
composer install
```

4. Добавляем бандл в проект. Добавляем в файл config/bundles.php

```php

use Symka\Core\SymkaCoreBundle;
return [
    ...
    SymkaCoreBundle::class => ['all' => true],
];

```
5.  Для того, чтобы работали наши шаблоны, устанавливаем бандл templating

```console
composer require symfony/templating
```

6. Добавляем поддержку этого шаблонизатора в проект, редактируем файл config/packages/framework.yaml

```yml
framework:
  ...
  templating:
        engine: ['twig']
```

7.  Запускаем сервер

```console
symfony server:start
```
