# DevOps_zd8


###1. Сборка веб-приложения. Flask + Redis.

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



###2. Делаем мониторинг. Prometheus + Grafana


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




