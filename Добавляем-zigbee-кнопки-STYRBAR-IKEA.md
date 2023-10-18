### STYRBAR Wireless Dimmer E2001

![image](https://github.com/d51x/openhab-docs-russian/assets/10882718/50ecf226-41c1-4bb3-a0cf-7ab7d7ba8910)

Кнопку будем добавлять через MQTT, а в качестве zigbee шлюза используется [Homed-zigbee](https://wiki.homed.dev/page/ZigBee)

**Сначала создадим MQTT Thing:**

![styrbar_1](https://github.com/d51x/openhab-docs-russian/assets/10882718/82a13fe7-3f9b-405c-9d57-94e8bfc59bf4)

**Создадим каналы:**

_**1. Канал Battery Level**_

Уровень заряда батарейки в процентах

Тип канала: `Number`

MQTT State Topic: `homed/fd/zigbee/Styrbar_1`

Incoming Value Transformations: `JSONPATH:$.battery`

_**2. Канал Last Seen**_

Время (unixtime), когда последний раз устройство было видно шлюзом

Тип канала: `Number`

MQTT State Topic: `homed/status/zigbee`

Incoming Value Transformations: `JSONPATH:$.devices.[?(@.name=="Styrbar_1")].lastSeen`

_**3. Канал Button Left Event**_

Событие, когда левая кнопка (стрелка влево) была коротко нажата `click`, долго нажата `hold` или отпущена `release`

Тип канала: `Trigger`

MQTT State Topic: `homed/fd/zigbee/Styrbar_1`

Incoming Value Transformations: 

`JSONPATH:$.action∩JINJA:{{  value == "leftClick" ? "click" :  (value == "leftRelease" ? "release" : (value == "leftHold") ? "hold" : "") }}`

В данном случае применена цепочка трансформаций через символ "**∩**"

Первая часть трансформации _**JSONPATH**_ извлекается свойство `action` из json вида ` {"action":"leftClick","battery":100,"linkQuality":160}`

Вторая часть трансформации _**JINJA**_ проверяет, что пришло в свойстве `action`.

Согласно правилам трансформации _**JINJA**_ значение содержится в зарезервированном слове `value`.

Если в `value` пришло `leftClick`, то в канал триггера мы возвратим значение `click`.

Если в `value` пришло `leftHold`, то в канал триггера мы возвратим значение `hold`.

Если в `value` пришло `leftRelease`, то в канал триггера мы возвратим значение `release`.

Делается это для унификации значений в триггерах.

Для всех триггеров кнопок я делаю названия значений унифицированными - `pressed`, `click`, `hold`, `release`

_**4. Канал Button Right Event**_

Событие, когда правая кнопка (стрелка вправо) была коротко нажата `click`, долго нажата `hold` или отпущена `release`

Тип канала: `Trigger`

MQTT State Topic: `homed/fd/zigbee/Styrbar_1`

Incoming Value Transformations: 

`JSONPATH:$.action∩JINJA:{{  value == "rightClick" ? "click" :  (value == "rightRelease" ? "release" : (value == "rightHold") ? "hold" : "") }}`

_**5. Канал Button Up Event**_

Событие, когда верхняя кнопка была коротко нажата `click`, долго нажата `hold` или отпущена `release`

Тип канала: `Trigger`

MQTT State Topic: `homed/fd/zigbee/Styrbar_1`

Incoming Value Transformations: 

`JSONPATH:$.action∩JINJA:{{  value == "on" ? "click" :  (value == "stopLevel" ? "release" : (value == "moveLevelUp") ? "hold" : "") }}`

_**6. Канал Button Down Event**_

Событие, когда нижняя кнопка была коротко нажата `click`, долго нажата `hold` или отпущена `release`

Тип канала: `Trigger`

MQTT State Topic: `homed/fd/zigbee/Styrbar_1`

Incoming Value Transformations: 

`JSONPATH:$.action∩JINJA:{{  value == "off" ? "click" :  (value == "stopLevel" ? "release" : (value == "moveLevelDown") ? "hold" : "") }}`

#### Использование в правилах

В правилах будем использовать триггеры.

Например, включить свет можно при сработке триггера нажатия верхней кнопки (короткое нажатие)

В блоке When нажимаем Add Trigger и выбираем Thing Event.

Ищем и выбираем thing для StyrBar, который создавали выше.

Оставляем выбранным пункт `a trigger channel fired`

Выбираем канал (Channel) `buttonUpEvent (Button Up Event)`

![image](https://github.com/d51x/openhab-docs-russian/assets/10882718/0227f6cd-cbe0-40f1-b20f-c9479ebb380e)

В поле `event` пишем `click`

![image](https://github.com/d51x/openhab-docs-russian/assets/10882718/a35efee3-0074-41bc-907c-7e82586cca1d)

Это означает, кто триггер канала будет фильтровать знаение и сработает тогда, когда в нем появится значение `click`.

Далее настраиваем необходимые действия.
