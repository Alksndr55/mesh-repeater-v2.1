# Mesh Repeater v2.1

**[Скачать комплект v2.1.02 · ZIP](https://github.com/Alksndr55/mesh-repeater-v2.1/releases/download/v2.1.02/Mesh_Repeater_v2.1.02_KiCad.zip)** · [Релиз](https://github.com/Alksndr55/mesh-repeater-v2.1/releases/tag/v2.1.02)

В архиве находятся исходники KiCad, инструкции и Boardview с NexusBV для Windows.

Двухплатный солнечный LoRa-репитер. Рабочие платы POWER v2.1.02, LOGIC и SHIELD v2.1.01.

| POWER | LOGIC |
|---|---|
| <img src="media/power-v2.1.02.jpg" width="420" alt="POWER v2.1.02"> | <img src="media/logic-v2.1.01.jpg" width="420" alt="LOGIC v2.1.01"> |

POWER отвечает за солнечный заряд и питание, LOGIC — за контроллер и радио. Между платами устанавливается экран SHIELD. Цель проекта — экономное питание и работа в холодном климате. Используются CN3722, TPS63070 и INA226. Радио HT-RA62 и внешняя память подключены к отдельным аппаратным SPI. Распиновка отличается от FakeTec. Прошивку для неё планирует разработать Никита в meshcore-rs.

## Файлы проекта

- [POWER](design/MeshRepeater2_Power/MeshRepeater2_Power.kicad_pro) · [LOGIC](design/MeshRepeater2_Logic/MeshRepeater2_Logic.kicad_pro) · [SHIELD](design/MeshRepeater2_Shield/MeshRepeater2_Shield.kicad_pro)
- [Общая инструкция R04](docs/Mesh_Repeater_v2.1.02_Assembly_R04.pdf) · [POWER](docs/Mesh_Repeater_v2.1.02_Assembly_POWER_R04.pdf) · [LOGIC](docs/Mesh_Repeater_v2.1.02_Assembly_LOGIC_R03.pdf)
- [Установка экрана](docs/Mesh_Repeater_v2.1.02_Stack_R03.pdf) · [схема POWER](docs/Mesh_Repeater_v2.1.02_Power_R03.pdf) · [схема LOGIC](docs/Mesh_Repeater_v2.1.01_Logic_R03.pdf)
- [Варианты аккумуляторов](docs/Mesh_Repeater_v2.1.02_Variants_R03.csv) · [перечни деталей](bom/) · [расчёты батарей](battery/README_RU.md)

В инструкции выберите свой аккумулятор. На POWER штатно ставят пять конденсаторов C14, C54, C55, C67 и C68 по 22 мкФ. Перед подключением USB снимите J11 на POWER.

## Статус

Рабочие аппаратные ревизии. Расчётные параметры и работу на реальных аккумуляторах необходимо подтвердить стендовыми испытаниями. Откройте проекты в KiCad 10. Модели деталей и локальные библиотеки находятся рядом с проектами.

[Лицензия](LICENSE.md) · [Сторонние материалы](THIRD_PARTY_NOTICES.md) · Designed by @Alksndritm
