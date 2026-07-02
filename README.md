Сервер XAMPP, перед запуском может понадобиться произвести некоторые настройки

//////////////////////////////////
C:\xampp\apache\conf\extra <- путь к файлу httpd-xampp.conf куда надо добавить настройку виртуального хоста

# Виртуальный хост (MVC)
<VirtualHost *:80>
    DocumentRoot "C:/xampp/htdocs/sites/mvc"
    ServerName MVC
</VirtualHost>

//////////////////////////////////
C:\WINDOWS\System32\drivers\etc <- путь к файлу hosts куда надо добавить строку 127.0.0.1 MVC
