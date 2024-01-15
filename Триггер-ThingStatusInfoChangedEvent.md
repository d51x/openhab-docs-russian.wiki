Для правил существует триггер, который срабатывает когда любой Thing меняет статус.

Через UI его выбрать нельзя, но его можно прописать через yaml.

Создаем новое правило.

Сразу переходим на вкладку code.

Видим `triggers: {}` и заменяем на

```yaml
triggers:
  - id: "1"
    label: A Thing Changes Status
    description: Triggers when any Thing changes status
    configuration:
      types: ThingStatusInfoChangedEvent
      payload: ""
      topic: openhab/things/**
      source: ""
    type: core.GenericEventTrigger
```

Получаем

![image](https://github.com/d51x/openhab-docs-russian/assets/10882718/044f5fb4-01cb-4bbc-917d-e479bdf83561)

Далее в скриптах будет доступен объект `event`

