\# Установка и запуск ShoeStore



\## Требования



\- Windows 10 или Windows 11;

\- Docker Desktop с запущенным Linux Engine;

\- Docker Compose v2.



Python для запуска готовой сборки не требуется. PostgreSQL запускается отдельно в Docker и не входит в EXE.



\## Состав комплекта



\- `application/ShoeStore/` — полная сборка PyInstaller, включая `ShoeStore.exe`, `\_internal`, `data` и `resources`;

\- `deployment/` — файлы Docker Compose, схема базы и сервис проверки подключения;

\- `config.ini.example` — образец настроек приложения;

\- `README.md` — описание проекта.



\## Запуск PostgreSQL



1\. Откройте CMD в папке `deployment`.

2\. Создайте локальный файл `.env` из образца:



&#x20;  ```cmd

&#x20;  copy .env.example .env

&#x20;  ```



3\. Откройте `.env` и задайте локальный пароль в `POSTGRES\_PASSWORD`. Не передавайте этот файл вместе с архивом.

4\. Запустите базу:



&#x20;  ```cmd

&#x20;  docker compose config --quiet

&#x20;  docker compose up --build -d

&#x20;  docker compose ps

&#x20;  ```



&#x20;  Убедитесь, что сервис `db` находится в состоянии `healthy`.



5\. Только для новой пустой базы импортируйте схему:



&#x20;  ```cmd

&#x20;  docker compose cp docker\\shoe\_shop\_schema.sql db:/tmp/shoe\_shop\_schema.sql

&#x20;  docker compose exec -T db psql -v ON\_ERROR\_STOP=1 -U shoe\_user -d shoe\_shop\_db -f /tmp/shoe\_shop\_schema.sql

&#x20;  ```



&#x20;  Не импортируйте схему повторно в уже заполненную базу без проверки её состояния.



6\. Проверьте подключение:



&#x20;  ```cmd

&#x20;  docker compose run --rm db-check

&#x20;  ```



\## Настройка и запуск приложения



1\. В корне комплекта скопируйте образец конфигурации рядом с EXE:



&#x20;  ```cmd

&#x20;  copy config.ini.example application\\ShoeStore\\config.ini

&#x20;  ```



2\. Откройте `application\\ShoeStore\\config.ini` и задайте локальные параметры базы. Укажите `localhost`, порт `5433`, имя базы и пользователя из `.env`. Пароль должен совпадать с локальным `POSTGRES\_PASSWORD`.

3\. Запустите:



&#x20;  ```cmd

&#x20;  application\\ShoeStore\\ShoeStore.exe

&#x20;  ```



4\. Проверьте, что открылось окно магазина и загрузились каталог и изображения.



\## Остановка и восстановление



Откройте CMD в папке `deployment`:



```cmd

docker compose stop

```



Для повторного запуска:



```cmd

docker compose start

docker compose ps

docker compose run --rm db-check

```



PostgreSQL хранит данные в именованном томе `db\_data`. Не выполняйте `docker compose down -v`: эта команда удалит том с данными.



\## Диагностика



\- Если база не запускается, проверьте Docker Desktop и вывод `docker compose ps`.

\- Если `db-check` не подключается, проверьте настройки `.env` и состояние сервиса `db`.

\- Если приложение не подключается, проверьте `config.ini`, особенно адрес, порт и совпадение локального пароля.

\- Не включайте `.env`, локальный `config.ini`, резервные копии или пароли в ZIP-архив.

