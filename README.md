# NodeMonitor

Этот репозиторий служит только переходником. Весь исходный код, задачи и история разработки находятся в организации [NodesMonitor](https://github.com/NodesMonitor).

NodeMonitor — веб-панель для мониторинга Linux-серверов. Она показывает нагрузку, историю метрик и доступность сервисов, регистрирует сбои и отправляет уведомления в Telegram.

**Начать работу** можно с [инструкции по установке панели](https://github.com/NodesMonitor/panel#readme).

## Репозитории проекта

| Репозиторий | Что в нём находится |
| --- | --- |
| [panel](https://github.com/NodesMonitor/panel) | Установка и обновление панели, Docker Compose, Nginx, резервное копирование и восстановление |
| [frontend](https://github.com/NodesMonitor/frontend) | Веб-интерфейс, список серверов, графики и настройки |
| [backend](https://github.com/NodesMonitor/backend) | Учётные записи, доступ к проектам, регистрация серверов, инциденты и уведомления |
| [monitoring](https://github.com/NodesMonitor/monitoring) | Приём метрик, проверка доступности, расчёт статистики и передача данных в браузер |
| [agent](https://github.com/NodesMonitor/agent) | Сбор метрик на сервере, установка Agent и Helper, обновление и откат |

Ошибки и предложения оставляйте в Issues соответствующего репозитория.
