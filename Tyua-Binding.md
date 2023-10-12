Возможность добавить устройства Tuya без перепрошивки

[Возможность принимать и отправлять IR-коды локально через IR-приемники Tuya без препрошивки](https://github.com/smarthomej/addons/tree/4.0.x/bundles/org.smarthomej.binding.tuya#type-ir-code)

Для того, чтобы установить биндинг Tuya, необходимо подключить дополнительный репозиторий
`https://github.com/smarthomej/addons`

На текущий момент (10.2023) существуют 2 версии биндинга:
- stable для OpenHAB 3.x  `https://download.smarthomej.org/addons.json`
- testing для OpenHAB 4.x `https://download.smarthomej.org/addons-snapshot.json`

Подключение дополнительного репозитория производится в настройках
`Settings -> Json 3rd Party Add-on Service`

![image](https://github.com/d51x/openhab-docs-russian/assets/10882718/8d7b31f3-dc7b-408d-9f53-b1d1f9ac8931)

Биндинг устанавливается из раздела **Other Addons**

![image](https://github.com/d51x/openhab-docs-russian/assets/10882718/f0582734-496d-4fa1-8f47-425cca94fafd)

После установки биндинга нужно создать Thing: SmartHome/J Tuya Binding

![image](https://github.com/d51x/openhab-docs-russian/assets/10882718/24e67dc7-9eca-4d0a-a813-4446bea65535)

Выбрать тип Tuya Cloud Project

![image](https://github.com/d51x/openhab-docs-russian/assets/10882718/853e73e5-f8c8-42fe-84b6-6a3603ed4132)

Заполнить все поля - логины, пароли, секретные ключи и т.д. Как получить необходимые данные описано [здесь](https://github.com/d51x/openhab-docs-russian/wiki/%D0%9A%D0%B0%D0%BA-%D0%BF%D0%BE%D0%BB%D1%83%D1%87%D0%B8%D1%82%D1%8C-Access-ID-%D0%B8-Secret-%D0%BE%D1%82-Tuya-Cloud-Account)

После чего все устройства, подключенные в приложении Tuya/SmartLife, автоматически появятся в Things Discovery.
