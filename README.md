# Zammad MCP Server

MCP-сервер для интеграции [Zammad](https://zammad.org/) с Claude Code. Позволяет управлять тикетами, пользователями и организациями прямо из CLI.

## Подключение к Claude Code

Добавьте в `~/.claude.json` (глобально) или в `.mcp.json` проекта:

```json
{
  "mcpServers": {
    "zammad": {
      "type": "http",
      "url": "http://docker:8001/mcp/"
    }
  }
}
```

## Доступные инструменты

### Тикеты
| Инструмент | Описание |
|---|---|
| `zammad_search_tickets` | Поиск тикетов по запросу и фильтрам |
| `zammad_get_ticket` | Получить тикет по ID |
| `zammad_create_ticket` | Создать новый тикет |
| `zammad_update_ticket` | Обновить существующий тикет |
| `zammad_get_ticket_stats` | Статистика по тикетам |

### Сообщения и вложения
| Инструмент | Описание |
|---|---|
| `zammad_add_article` | Добавить сообщение к тикету |
| `zammad_get_article_attachments` | Список вложений статьи |
| `zammad_download_attachment` | Скачать вложение |
| `zammad_delete_attachment` | Удалить вложение |

### Теги
| Инструмент | Описание |
|---|---|
| `zammad_add_ticket_tag` | Добавить тег к тикету |
| `zammad_remove_ticket_tag` | Удалить тег с тикета |

### Пользователи
| Инструмент | Описание |
|---|---|
| `zammad_get_current_user` | Текущий авторизованный пользователь |
| `zammad_get_user` | Получить пользователя по ID |
| `zammad_search_users` | Поиск пользователей |
| `zammad_create_user` | Создать пользователя |

### Организации
| Инструмент | Описание |
|---|---|
| `zammad_get_organization` | Получить организацию по ID |
| `zammad_search_organizations` | Поиск организаций |

### Справочники
| Инструмент | Описание |
|---|---|
| `zammad_list_groups` | Список групп |
| `zammad_list_ticket_priorities` | Список приоритетов тикетов |
| `zammad_list_ticket_states` | Список состояний тикетов |

## Примеры использования

```
> найди все открытые тикеты с приоритетом high
> создай тикет "Не работает почта" в группе Users
> покажи статистику по тикетам
> добавь комментарий к тикету #123
```

## Разрешения

По умолчанию Claude Code будет запрашивать подтверждение при вызове каждого инструмента. Чтобы разрешить вызов без подтверждения, добавьте в `.claude/settings.local.json`:

```json
{
  "permissions": {
    "allow": [
      "mcp__zammad__zammad_search_tickets",
      "mcp__zammad__zammad_get_ticket"
    ]
  }
}
```
