Если Vagrant и giger установлены на Windows, то установка зависимостей гигера через gulp и npm невозможно из-за отсутствия поддержки симлинков в NTFS. Чтобы обойти это ограничение можно так:

Соединиться с giger через SSH (например при помощи [putty](http://www.putty.org/), нужно скачать и запустить putty.exe).

Потом перейти в папку с темой:

`cd /var/www/giger/wp-content/themes`

Теперь нужно перенести папку темы в папку tmp

`mv /var/www/giger/wp-content/themes/giger /tmp/`

`cd /tmp/giger/`

установить зависимости:

`bower install`

`npm install`

потом перенести тему обратно, будут появляться ошибки линковки, их нужно игнорировать

`cd /tmp/`

`mv /tmp/giger /var/www/giger/wp-content/themes/`

`cd /var/www/giger/wp-content/themes/giger`

После этого можно запускать разные команды gulp.