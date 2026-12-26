# Домашнее задание: Вычислительные мощности. Балансировщики нагрузки

## Object Storage
Создан бакет `vika-netology-2026-12-26` с публичной картинкой `picture.jpg`.

![bucket](https://github.com/ryltsevavikyla-coder/15.2/blob/main/Screenshot%202026-12-26%20190658.png)

## Instance Group
Создана группа ВМ `lamp-group` с шаблоном LAMP (2 реплики).

## Network Load Balancer
Создан балансировщик `lamp-nlb` с IP `89.169.146.80`.

![nlb](https://github.com/ryltsevavikyla-coder/15.2/blob/main/Screenshot%202026-12-26%20191240.png)

## Целевая группа
Подключена целевая группа `lamp-tg` с 2 здоровыми целями.

![tg](https://github.com/ryltsevavikyla-coder/15.2/blob/main/Screenshot%202026-12-26%20191304.png)
