OpenHAB можно установить и на TV Box.

Очень желательно, чтобы RAM было не менее 2-х Gb.

**Что для этого нужно?**

Убедиться, что на TV Box можно установить armbian.

А далее установка OpenHAB по [официальной документации](https://www.openhab.org/docs/installation/linux.html)

**Примеры приставок:**
- Tronsmart Vega S95 (meta): CPU Amlogic s905, RAM 2 Gb 
  
  Приставка очень старая, продавалась в конце 2015 - начале 2016. Значительно шустрее Raspberry Pi 3B и значительно холоднее.
  
  У приставки есть клоны UGOS AM1 / RUBOX LITE 2 подробнее на [4pda](https://4pda.to/forum/index.php?showtopic=709773)

- VONTAR X3 Amlogic S905X3, RAM 2/4 Gb 

  Пример лота на aliexpress: https://aliexpress.ru/item/1005002487665766.html

  В марте-апреле 2022 со скидками выходила в 2500 руб

- С процессорами RK3318/RK3328

  Обсуждение на официальном форуме [armbian](https://forum.armbian.com/topic/26978-csc-armbian-for-rk3318rk3328-tv-box-boards/)


**PS Для процессоров Amlogiс образ armbian надо брать здесь https://github.com/ophub/amlogic-s9xxx-armbian**, но заявлено, что поддерживаются и другие процессоры RK**** и Allwinner