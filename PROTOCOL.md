# Техническая база (публичный reverse engineering)

## Источники и степень подтверждения
1. https://github.com/theabstractpyro/fardriver-reverse-engineering/blob/main/analysis/FARDRIVER_BLE_REALTIME_PROTOCOL.md — отчёт, декомпиляция MotorNet6, Legacy capture 72300 firmware 55. Авторы сообщают о 3947 корректных кадрах из 3949 уведомлений. New в данном дампе отсутствует.
2. https://raw.githubusercontent.com/theabstractpyro/fardriver-reverse-engineering/main/analysis/data/btsnoop_att.jsonl — реальный HCI/ATT дамп 2024-09-23. В тестах использованы 7 опубликованных RX-векторов (строки 42,48,49,52,58,63,69 при нумерации с нуля). Полный дамп в архив не включён.
3. https://github.com/theabstractpyro/fardriver-dashboard/blob/main/js/protocol/fardriver.js — сопоставление проверок, signed motor temperature, регистров и статусов.
4. https://github.com/jackhumbert/fardriver-controllers — независимая карта UART регистров, CRC и команды.
5. https://github.com/bobecek79/ESP32-Fardriver-BLE-Reader/blob/main/FardriverBLE.ino — независимый пример New CRC 0x7F3C и BLE, поля напряжения/тока/оборотoв/температур. Для отдельных контроллеров UUID могут отличаться.
6. https://github.com/magicmicros/EKSR_Instrument — пример дисплея ND96530; не подтверждает универсальность протокола.
7. https://endless-sphere.com/sphere/threads/fardriver-controller-serial-protocol-reverse-engineering.121825/ — обсуждение. https://endless-sphere.com/sphere/threads/fardriver-ble-communication.128344/ — страница при запросе недоступна для чтения; не использована как источник точных смещений.
8. https://github.com/capacitor-community/bluetooth-le — API нативного BLE.

## GATT
FFE0 / FFEC с суффиксом -0000-1000-8000-00805f9b34fb (полный UUID см. protocol.js). На 72300 Notify, Read, Write Without Response. После подключения проверить сервис и свойство Notify. CCCD управляется BLE-плагином. Адрес может меняться при включении.

## Кадры
16 байт: [AA][index][data ×12][check ×2]. Legacy: BE, сумма первых 14 байтов в BE16. New: (index & C0)==80, LE, CRC reflected polynomial A001, seed 7F3C, вычисляется на байтах 0–13, младший байт в 14, старший в 15. Это не обычный Modbus seed FFFF. New index & 7F → таблица ADDR. Индексы вне известных регистров не декодируются. Пакеты прошивки, флэш-данные и команды не трактуются как телеметрия. Реализация написана по описанным фактам, не является копией чужой программы.

### Поля, нулевые смещения полного кадра
| Поле | Legacy | New (адрес) |
|---|---|---|
| Raw RPM | ID 0, i16 BE 6 | E2, i16 LE 8 |
| Faults | ID 0, b8, b9 & 7F | E2, b4, b5 & 7F |
| Brake | ID 0, b9 & 80 | E2, b5 & 80 |
| Gear | ID 0, b4 & 3 | E2, b2 & 3 |
| Modulation | ID 1, b6/128 | E2, b6/128 |
| Voltage | ID 1, i16 BE 2 /10 | E8, u16 LE 2 /10 (отчёт; decoder репозитория использует signed; для обычных напряжений совпадает) |
| Battery current | ID 1, i16 BE 4 /4 | E8, i16 LE 6 /4 |
| Phase A | ID 2, 1.953125 sqrt(BE24 at 2) | EE, 1.953125 sqrt(BE24 at 6) |
| Phase C | ID 2, 1.953125 sqrt(BE24 at 9) | EE, same at 9 |
| MOS temp | ID 4, signed b4 | D6, i16 LE 12 |
| Motor temp | ID 13, signed b2 (по JS decoder) | F4, i16 LE 2 |
| SOC | ID 10, b10 | F4, b5 |
| Pole pairs | ID 8, b10 | 12, b6 |
| Firmware | ID 13, b10 | 82, b11 |
| Global flags | ID 15, BE16 6,8,10,12 | D6, LE16 4,6,8,10 |
| Motor stop state | ID 15, BE16 4 | FA, LE16 6 |
| Distance | не подтверждён | 69: LE16 10 low, 7C: LE16 12 high; combined/10 km |

Ошибки: 15 бит, bit0 hall, 1 throttle, 2 current protect restart, 3 phase current surge, 4 voltage fault, 5 anti-theft, 6 motor overtemp, 7 controller overtemp, 8 phase overflow, 9 phase zero, 10 phase short/lost, 11 line current zero, 12 MOS high, 13 MOS low, 14 MOE current protect. Voltage зависит от Global2 bit15, phase от Global1 bit11. Brake отдельно; это не автоматически ошибка. Некоторые значения зависят от прошивки, поэтому не являются диагностикой производителя.

## Опрос
Legacy command: AA cmd complement(cmd) sub a b sum8 complement(sum8). В опубликованном дампе: INIT AA 13 EC 07 5F 5F 6E 91; periodic AA 13 EC 07 09 5F 18 E7, примерно 1.2 с. Поток наблюдался ещё до первого INIT. Поэтому необходимость опроса не установлена для всех моделей; опционально. Не отправляются часы, записи регистров, авторизация и любые другие команды.

## Что ещё не доказано
Не найдено публичного дампа именно ND72260 Mini в проверенных источниках. Полная карта всех параметров и вариантов протокола неизвестна. Raw RPM не всегда ERPM; коррекция FarDriver ×4/pairs подтверждена автором на определённом моторе, не универсальна. New тесты проекта синтетические, не аппаратные. До получения BLE дампа Mini и сопоставления с официальным приложением это экспериментальный read-only клиент.
