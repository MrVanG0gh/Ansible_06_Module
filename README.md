## Домашнее задание к занятию 6 «Создание собственных модулей» - `Иншаков Владимир`

### Подготовка к выполнению
1. Создайте пустой публичный репозиторий в своём любом проекте: my_own_collection.
2. Скачайте репозиторий Ansible: git clone https://github.com/ansible/ansible.git по любому, удобному вам пути.
3. Зайдите в директорию Ansible: cd ansible.
4. Создайте виртуальное окружение: python3 -m venv venv.
5. Активируйте виртуальное окружение: . venv/bin/activate. Дальнейшие действия производятся только в виртуальном окружении.
6. Установите зависимости pip install -r requirements.txt.
7. Запустите настройку окружения . hacking/env-setup.
8. Если все шаги прошли успешно — выйдите из виртуального окружения deactivate.
 Ваше окружение настроено. Чтобы запустить его, нужно находиться в директории ansible и выполнить конструкцию . venv/bin/activate && . hacking/env-setup.

### Основная часть

Ваша цель — написать собственный module, который вы можете использовать в своей role через playbook. Всё это должно быть собрано в виде collection и отправлено в ваш репозиторий.

**Шаг 1.** В виртуальном окружении создайте новый `my_own_module.py` файл.

+ Файл создан и готов к наполнению содержимым.

**Шаг 2.** Наполните его содержимым.

+ Использовал приведенный код в своем проекте.

**Шаг 3.** Заполните файл в соответствии с требованиями Ansible так, чтобы он выполнял основную задачу: module должен создавать текстовый файл на удалённом хосте по пути, определённом в параметре `path`, с содержимым, определённым в параметре `content`.

+ Добавил код, относящийся непосредственно к записи в файл. Ссылка на файл `my_own_module.py`

**Шаг 4.** Проверьте module на исполняемость локально.

+ Запускаем локально приложение при помощи python и передаем в него аргументы.

**Шаг 5.** Напишите single task playbook и используйте module в нём.

![Screen01.png](https://github.com/MrVanG0gh/Ansible_06_Module/blob/main/Screens/Screen01.png)

**Шаг 6.** Проверьте через playbook на идемпотентность.

+ Все работает, как и следует из определения термина: если файла изначально нет - он создается, если нужный файл присутствует, то никаких изменений не вносится.

**Шаг 7.** Выйдите из виртуального окружения.

+ Выход осуществляется при помощи `deactivate`

**Шаг 8.** Инициализируйте новую collection: `ansible-galaxy collection init my_own_namespace.yandex_cloud_elk`.

+ Инициализация collection:   `ansible-galaxy collection init my_own_namespace.yandex_cloud_elk`
 
![Screen02.png](https://github.com/MrVanG0gh/Ansible_06_Module/blob/main/Screens/Screen02.png)

**Шаг 9.** В эту collection перенесите свой module в соответствующую директорию.

**Шаг 10.** Single task playbook преобразуйте в single task role и перенесите в collection. У role должны быть default всех параметров module.

**Шаг 11.** Создайте playbook для использования этой role.

![Screen03.png](https://github.com/MrVanG0gh/Ansible_06_Module/blob/main/Screens/Screen03.png)

**Шаг 12.** Заполните всю документацию по collection, выложите в свой репозиторий, поставьте тег `1.0.0` на этот коммит.

Коллекция дополнена документацией.

**Шаг 13.** Создайте .tar.gz этой collection: `ansible-galaxy collection build` в корневой директории collection.

![Screen04.png](https://github.com/MrVanG0gh/Ansible_06_Module/blob/main/Screens/Screen04.png)

**Шаг 14.** Создайте ещё одну директорию любого наименования, перенесите туда single task playbook и архив c collection.

**Шаг 15.** Установите collection из локального архива: `ansible-galaxy collection install <archivename>.tar.gz`.

![Screen04.png](https://github.com/MrVanG0gh/Ansible_06_Module/blob/main/Screens/Screen04.png)

**Шаг 16.** Запустите playbook, убедитесь, что он работает.

**Шаг 17.** В ответ необходимо прислать ссылки на collection и tar.gz архив, а также скриншоты выполнения пунктов 4, 6, 15 и 16.
