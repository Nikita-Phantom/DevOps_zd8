# DevOps_zd8


### 1. Сборка веб-приложения. Flask + Redis.

Создаем веб-приложение

<img width="767" height="324" alt="image" src="https://github.com/user-attachments/assets/de927ff6-adb9-45ee-856b-3e61c12df14a" />


Объявление зависимостей

<img width="738" height="153" alt="image" src="https://github.com/user-attachments/assets/77143e15-8b4a-4a49-a4ae-8e0ae78cac6a" />


Пишем dockerfile для flask

<img width="784" height="296" alt="image" src="https://github.com/user-attachments/assets/4287f0b8-3393-432e-afda-25ee62f8c8ab" />


Создаем compose.yml

<img width="682" height="194" alt="image" src="https://github.com/user-attachments/assets/54436e6d-003b-448c-bf68-0df7b5597b81" />


Запускаем контейнеры Flask и Redis

<img width="1920" height="906" alt="image" src="https://github.com/user-attachments/assets/2c17a654-601c-44b7-b76b-fccbcde7e71f" />

<img width="1920" height="712" alt="image" src="https://github.com/user-attachments/assets/0e1b5e81-1498-420e-8079-5b363ddf6ae2" />


Проверяем работу

<img width="1920" height="308" alt="image" src="https://github.com/user-attachments/assets/581bbdd4-ed77-49d3-9375-58772d0c2ad3" />

<img width="1920" height="171" alt="image" src="https://github.com/user-attachments/assets/dceb46c0-c432-4d66-a9cd-29c306f2a485" />



### 2. Делаем мониторинг. Prometheus + Grafana


Пишем compose.yaml для Prometheus и Grafana

<img width="793" height="596" alt="image" src="https://github.com/user-attachments/assets/debb665a-32dc-4c15-8eb0-6375af3400b3" />


Конфиг для prometheus

<img width="873" height="478" alt="image" src="https://github.com/user-attachments/assets/8c337b58-8357-41a3-bc2d-28b47f08e593" />


Конфиг для Grafana

<img width="874" height="236" alt="image" src="https://github.com/user-attachments/assets/4a0d7dd8-e53c-4dfa-a37b-0903a0e9c69a" />


Запускаем контейнеры

<img width="1920" height="651" alt="image" src="https://github.com/user-attachments/assets/322e7c93-9c68-47be-b1a9-e41d9a3c708c" />


Проверяем их работу

<img width="1920" height="149" alt="image" src="https://github.com/user-attachments/assets/9e7676cd-3d62-4c93-bae0-ba087864cd39" />

<img width="1920" height="993" alt="image" src="https://github.com/user-attachments/assets/ed815d5c-66a1-4a2b-b2fd-a208f23d9b4c" />


Смотрим метрику прометеуса

<img width="1920" height="989" alt="image" src="https://github.com/user-attachments/assets/9e86cda5-00c1-4bee-b730-e6fe3282ff27" />


Добавляем мониторинг Flask-приложения

<img width="1037" height="680" alt="image" src="https://github.com/user-attachments/assets/540a3da0-de84-445a-a57d-fb463d1207c2" />


<img width="1150" height="782" alt="image" src="https://github.com/user-attachments/assets/84834eda-0528-48ca-b804-91e9207ff1df" />


Пересобираем мониторинг

<img width="654" height="129" alt="image" src="https://github.com/user-attachments/assets/4b7c636e-9b4f-4b1a-be16-f0746c6b0cc5" />

<img width="1916" height="247" alt="image" src="https://github.com/user-attachments/assets/5f16af13-d693-457e-97ea-dab05c086dca" />


Проверяем работу

<img width="1920" height="788" alt="image" src="https://github.com/user-attachments/assets/7ea99536-475c-4593-b2d4-3954782d2bc9" />


Создаешь/импортируем Дашборд

<img width="1920" height="978" alt="image" src="https://github.com/user-attachments/assets/c907372e-54dc-406e-b5a2-ce4f50f1c5d5" />

<img width="1912" height="990" alt="image" src="https://github.com/user-attachments/assets/4211b2d8-8edd-4d9d-a92e-7ba3164d38ea" />



### Доп задание.

Добавляем в app.py ендпоинт для метрик

<img width="1209" height="660" alt="image" src="https://github.com/user-attachments/assets/a5053831-23ac-4aa1-98c4-7eeb6c3127ed" />


Пересобираем контейнер

<img width="1920" height="814" alt="image" src="https://github.com/user-attachments/assets/4cb61aeb-1d36-44e9-a53b-a346ddca6b53" />


Проверяем работу

<img width="768" height="169" alt="image" src="https://github.com/user-attachments/assets/b9a83130-ea5c-46fb-bcb8-62f5d6e621fd" />

<img width="1920" height="194" alt="image" src="https://github.com/user-attachments/assets/a5cf30e3-cb4a-4afd-830b-63ee36bb364a" />

<img width="1920" height="148" alt="image" src="https://github.com/user-attachments/assets/897f6bc8-e8e3-4856-bf7b-9d4f139936a6" />


Добавляем в прометеус цель

<img width="1239" height="956" alt="image" src="https://github.com/user-attachments/assets/f9dee321-a8f2-4dc1-9f29-d4a538705787" />


Перезапускаем контейнер

<img width="1541" height="183" alt="image" src="https://github.com/user-attachments/assets/05018066-e711-4754-a500-7828647dd88b" />



Добавил панель на дашборд

<img width="1920" height="977" alt="image" src="https://github.com/user-attachments/assets/708d39f9-5584-44c5-a125-c03f6d08a050" />

<img width="1920" height="958" alt="image" src="https://github.com/user-attachments/assets/12e3aee0-ba24-4a2d-b9d2-0682733eb3af" />
