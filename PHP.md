Откройте файл **php.ini**:
```shell
sudo nano /etc/php/7.3/fpm/php.ini
```


Найдите директивы и внесите изменения:
```
post_max_size = 64M
memory_limit = 256M
max_execution_time = 300
upload_max_filesize = 32M 
date.timezone = Europe/Moscow 
```
Часовые пояса: https://www.php.net/manual/en/timezones.php

**post_max_size** - Устанавливает максимально допустимый размер данных, отправляемых методом POST. Это значение также влияет на загрузку файлов. Для загрузки больших файлов это значение должно быть больше значения директивы [upload_max_filesize](https://www.php.net/manual/ru/ini.core.php#ini.upload-max-filesize). В сущности, [memory_limit](https://www.php.net/manual/ru/ini.core.php#ini.memory-limit) должна быть больше чем post_max_size. Если используется int, значение измеряется байтами. Вы также можете использовать сокращённую запись, которая описана в [этом разделе FAQ](https://www.php.net/manual/ru/faq.using.php#faq.using.shorthandbytes). Если размер POST-данных больше чем post_max_size, [суперглобальные переменные](https://www.php.net/manual/ru/language.variables.superglobals.php) [$_POST](https://www.php.net/manual/ru/reserved.variables.post.php) и [$_FILES](https://www.php.net/manual/ru/reserved.variables.files.php) будут пустыми.

**upload_max_filesize int** - Максимальный размер закачиваемого файла.

**memory_limit** - memory_limit int
Эта директива задаёт максимальный объем памяти в байтах, который разрешается использовать скрипту. Это помогает предотвратить ситуацию, при которой плохо написанный скрипт съедает всю доступную память сервера. Для того, чтобы убрать ограничения, установите значение этой директивы в -1.
