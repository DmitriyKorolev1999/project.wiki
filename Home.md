
# Документация
* ## 1.Требование к системе
* ### ОС - строго Ubuntu 14.04lts
* ### vCPU - не меньше 2 ядер
* ### RAM - рекомендуется 1гб
* ### 1гб свободного места на диске
* ### Apache2.4, mysql-server, mysql-client, phpmyadmin, php5.5
## 2.Инструкция по установке
* ### установить систему контроля версия git ($sudo apt-get install git)
* ### установить apache2, mysql-server, mysql-client, phpmyadmin, php5.5
* ### настроить phpmyadmin для apache и php
* ### в папке проекта инициализировать пустой репозиторий ($git init)
* ### выкачать свежую версию проекта с гитхаба($git pull https://github.com/DmitriyKorolev1999/project)
* ### перезагрузите Apache2
## 3.Описание api
* ### регистрация - post запрос вида {username: str, password1:str, password2:str} save_user.php
* ### авторизация - post запрос вида {username: str, password:str} check_user.php
* ### добавление таска - post запрос вида {addMessage: str} на del.php
* ### получение всех тасков - пустой post запрос на add_all.php