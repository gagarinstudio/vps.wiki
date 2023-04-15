# Установка часового пояса

Проверьте содержимое /etc/timezone, чтобы увидеть название часового пояса. Если система сконфигурирована нормально, вы обнаружите, что файл zoneinfo, на который ссылается это имя, идентичен файлу /etc/localtime. Например, вы можете проверить это, запустив:

```shell
diff -s /etc/localtime /usr/share/zoneinfo/`cat /etc/timezone`
```

```shell
sudo dpkg-reconfigure tzdata
```
