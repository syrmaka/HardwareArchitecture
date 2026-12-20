# Практическая работа: BIOS/UEFI (Lenovo ThinkPad T480)

**Среда выполнения:** Lenovo BIOS Simulator Center, ThinkPad T480 (20L5, 20L6), Text Mode.  
**Папка со скриншотами:** `screens/`.

---

## Задача 1. Включение аппаратной виртуализации (Intel VT-x / AMD-V)

**Цель:** Научиться находить и активировать поддержку виртуализации — обязательное условие для работы VMware, Hyper-V и VirtualBox.

**Ход выполнения:**
1. Выбрано устройство: `ThinkPad T480 (20L5,20L6)`.
2. Переход: `Security → Virtualization`.
3. Проверена опция `Intel (R) Virtualization Technology`.

**Результат:**
- Текущее состояние: `Enabled`.
- Точный путь: `Security → Virtualization → Intel (R) Virtualization Technology`.
- `Intel (R) VT-d Feature` — `Disabled` (не требуется для базовых ВМ).

**Критерий готовности:** путь к настройке зафиксирован; виртуализация нужна для запуска виртуальных машин (VMware, Hyper-V, VirtualBox).

**Скриншот:**
![Задача 1 — Virtualization settings](screens/zadacha1_virtualization.png)

---

## Задача 2. Проверка статуса TPM и его связь с BitLocker

**Цель:** Понять, где находится TPM и почему без него не работает шифрование диска Windows.

**Ход выполнения:**
1. Переход: `Security → Security Chip`.
2. Проверены параметры чипа безопасности.

**Результат:**
- `Security Chip Type`: `TPM 2.0`.
- `Security Chip`: `Enabled`.
- `Physical Presence for Clear`: `Enabled`.
- Путь: `Security → Security Chip`.

**Связь с BitLocker:** при отключении TPM автоматическая разблокировка системного диска BitLocker станет невозможной — потребуется ввод 48-значного пароля восстановления (Recovery Key).

**Критерий готовности:** путь к TPM известен; объяснено, что произойдёт с BitLocker при отключении TPM.

**Скриншот:**
![Задача 2 — Security Chip settings](screens/zadacha2_security_chip.png)

---

## Задача 3. Настройка поведения при потере питания (After Power Loss)

**Цель:** Отработать настройку, критически важную для серверов и удалённых рабочих станций.

**Ход выполнения:**
1. Переход: `Config → Power`.
2. Найдена опция `Power On with AC Attach` (аналог After Power Loss для ноутбуков ThinkPad).
3. Зафиксировано значение по умолчанию: `Disabled`.
4. Изменено на `Enabled`.

**Результат:**
- Путь: `Config → Power → Power On with AC Attach`.
- Итоговое состояние: `Enabled`.

**Сценарий для удалённого сервера:** выбирается режим `Power On` (на ноутбуке — `Power On with AC Attach → Enabled`), чтобы после восстановления питания устройство автоматически включалось.

**Критерий готовности:** разница между режимами (Power Off / Power On / Last State) понятна; для «сервера в удалённой стойке» выбран Power On.

**Скриншот:**
![Задача 3 — Power settings](screens/zadacha3_power_ac_attach.png)

---

## Задача 4. Отключение Secure Boot и проверка последствий

**Цель:** Понять, что происходит при отключении Secure Boot и когда это может понадобиться.

**Ход выполнения:**
1. Переход: `Security → Secure Boot`.
2. Состояние переключено на `Disabled`.
3. Зафиксированы статусы `Platform Mode` и `Secure Boot Mode`.
4. Состояние возвращено на `Enabled`.

**Результат:**
- Путь: `Security → Secure Boot → Secure Boot`.
- `Platform Mode`: `User Mode`.
- `Secure Boot Mode`: `Standard Mode`.
- Итоговое состояние: `Enabled`.

**Ситуации для отключения Secure Boot:**
1. Загрузка с неподписанного USB-устройства.
2. Установка некоторых дистрибутивов Linux.

**Критерий готовности:** названы две ситуации, когда требуется отключить Secure Boot.

**Скриншоты:**
![Задача 4 — Secure Boot disabled](screens/zadacha4_secure_boot_disabled.png)
![Задача 4 — Secure Boot enabled](screens/zadacha4_secure_boot_enabled.png)

---

## Задача 5. Настройка порядка загрузки через Fast Boot

**Цель:** Понять, как Fast Boot влияет на доступ к меню загрузки и USB-устройствам.

**Ход выполнения:**
1. Переход: `Startup → Boot Mode` (на ThinkPad T480 отдельного пункта Fast Boot нет; функцию выполняет Boot Mode).
2. Зафиксировано исходное значение: `Quick` (быстрая загрузка).
3. Переключено на `Diagnostics` (полная инициализация/диагностика).
4. Возвращено на `Quick`.

**Результат:**
- Путь: `Startup → Boot Mode`.
- Варианты: `Quick` / `Diagnostics`.
- `Boot Device List F12 Option`: `Enabled`.

**Причина проблемы с флешкой:** при включённом Fast Boot (`Quick`) система пропускает инициализацию части USB-устройств, поэтому загрузочная флешка может не отображаться в Boot Menu.

**Критерий готовности:** объяснено, почему при включённом Fast Boot компьютер иногда «не видит» загрузочную флешку.

**Скриншоты:**
![Задача 5 — Boot Mode Diagnostics](screens/zadacha5_boot_mode_diagnostics.png)
![Задача 5 — Boot Mode Quick](screens/zadacha5_boot_mode_quick.png)

---

## Задача 6. Установка пароля на включение (Power-On Password)

**Цель:** Отработать установку пароля, который запрашивается до загрузки ОС — базовый уровень физической безопасности.

**Ход выполнения:**
1. Переход: `Security → Password → Power-On Password`.
2. Вызвано окно установки: `Enter New Password, Confirm New Password`.
3. В симуляторе ввод пароля не поддерживается (`Emulator No Support...`) — зафиксирован факт наличия механизма; в реальном BIOS пароль `Boot1234` вводится дважды и сохраняется по F10.

**Результат:**
- Путь: `Security → Password → Power-On Password`.
- Ограничение симулятора: реальный ввод пароля недоступен.

**Разница между паролями:**
- **Power-On Password** — запрашивается при каждом включении устройства (физическая защита).
- **Supervisor Password** — запрашивается при входе в BIOS Setup (защита настроек).

**Критерий готовности:** разница между Power-On Password и Supervisor Password известна.

**Скриншот:**
![Задача 6 — Power-On Password prompt](screens/zadacha6_power_on_password.png)

---

## Задача 7. Настройка SATA Controller Mode для установки ОС

**Цель:** Понять, как режим контроллера влияет на видимость диска при установке Windows.

**Ход выполнения:**
1. Переход: `Config → Storage → Controller Mode`.
2. Исходное состояние: `AHCI mode`.
3. Переключено на `RST mode` (аналог RAID / Intel RST).
4. Возвращено на `AHCI mode`.

**Результат:**
- Путь: `Config → Storage → Controller Mode`.
- Варианты: `AHCI mode`, `RST mode`.
- Итоговое состояние: `AHCI mode`.

**Причина отказа загрузки Windows:** при установке ОС запоминается режим контроллера и ставится соответствующий драйвер. Смена режима в BIOS приводит к несоответствию драйвера → синий экран `INACCESSIBLE_BOOT_DEVICE` или потеря загрузочного диска.

**Критерий готовности:** объяснено, почему при смене режима SATA установленная Windows может перестать загружаться.

**Скриншоты:**
![Задача 7 — Controller Mode RST](screens/zadacha7_controller_mode_rst.png)
![Задача 7 — Controller Mode AHCI](screens/zadacha7_controller_mode_ahci.png)

---

## Задача 8. Просмотр и очистка системного журнала событий (Event Log)

**Цель:** Научиться диагностировать проблемы через встроенный журнал UEFI.

**Ход выполнения:**
1. Проверена вкладка `Main` (System Summary).
2. Выполнена прокрутка меню `Main` в поисках пункта `BIOS Event log` / `System Event Log`.
3. **Не удалось выполнить:** в используемой версии симулятора ThinkPad T480 пункт журнала событий отсутствует — кнопки/раздела для просмотра и очистки нет (ограничение упрощённого симулятора).

**Зафиксированный путь для реального устройства:** `Main → BIOS Event log`.

**Типы событий, фиксируемые в журнале:**
- ошибки POST;
- изменения конфигурации BIOS;
- события питания/загрузки;
- смена паролей.

**Причина очистки:** перед передачей устройства другому сотруднику, чтобы удалить историю ошибок, изменений конфигурации и событий безопасности.

**Критерий готовности:** путь для реального BIOS известен; названа причина очистки журнала перед передачей устройства.

---

## Задача 9. Восстановление заводских настроек с сохранением пользовательских данных

**Цель:** Отработать разницу между `Load Factory Defaults` и `Reset System to Factory Defaults`.

**Ход выполнения:**
1. Переход: `Restart → Load Setup Defaults` (аналог `Load Factory Defaults`).
2. Подтверждено: `Yes` в окне `Setup Confirmation`.
3. Проверена вкладка `Security` на наличие `Reset System to Factory Defaults`.
4. **Не удалось выполнить полностью:** пункт `Reset System to Factory Defaults` в симуляторе T480 отсутствует — соответствующей кнопки/раздела нет (ограничение симулятора). Выполнена только первая часть задания (`Load Setup Defaults`).

**Разница:**
- **Load Setup Defaults / Load Factory Defaults** — сбрасывает только настройки BIOS к заводским; пользовательские данные и файлы ОС не затрагиваются. Используется при некорректной конфигурации BIOS.
- **Reset System to Factory Defaults** — полный сброс системы: удаление пользовательских данных, сброс паролей, отключение Absolute Persistence, возврат к состоянию «из коробки». Используется при передаче устройства другому владельцу или перед продажей.

**Критерий готовности:** объяснено, в каком случае используется Load Factory Defaults, а в каком — полный сброс системы.

---

## Задача 10. Полный сценарий: подготовка нового сотрудника (IT-администратор)

**Цель:** Закрепить все навыки в реалистичном рабочем сценарии.

**Ход выполнения (последовательно):**

| Шаг | Действие | Путь | Состояние |
|-----|----------|------|-----------|
| 1 | Включить виртуализацию | `Security → Virtualization → Intel(R) Virtualization Technology` | `Enabled` |
| 2 | Включить TPM | `Security → Security Chip → Security Chip` | `Enabled` |
| 3 | Установить Power-On Password | `Security → Password → Power-On Password` | Окно ввода вызвано (симулятор не поддерживает ввод) |
| 4 | Отключить Fast Boot | `Startup → Boot Mode` | `Diagnostics` (затем возвращено `Quick`) |
| 5 | After Power Loss → Power On | `Config → Power → Power On with AC Attach` | `Enabled` |
| 6 | Сохранить и выйти | `Restart → Exit Saving Changes` (F10) | Выполнено |

**Проверка после повторного входа:**
- `Security → Virtualization`: `Enabled`;
- `Security → Security Chip`: `Enabled`;
- `Config → Power → Power On with AC Attach`: `Enabled`;
- `Startup → Boot Mode`: возвращён `Quick`.

**Критерий готовности:** все шесть шагов выполнены без подсказок, настройки проверены после повторного входа.

---

## Итоговая таблица выполнения

| № | Задача | Статус | Примечание |
|---|--------|--------|------------|
| 1 | Виртуализация | Выполнено | `Security → Virtualization → Enabled` |
| 2 | TPM | Выполнено | `Security → Security Chip → TPM 2.0 Enabled` |
| 3 | After Power Loss | Выполнено | `Config → Power → Power On with AC Attach → Enabled` |
| 4 | Secure Boot | Выполнено | Переключение `Disabled ↔ Enabled`, статусы зафиксированы |
| 5 | Fast Boot | Выполнено | Аналог: `Startup → Boot Mode` (`Quick ↔ Diagnostics`) |
| 6 | Power-On Password | Выполнено | Путь найден; ввод пароля ограничен симулятором |
| 7 | SATA Controller Mode | Выполнено | `Config → Storage → Controller Mode` (`AHCI ↔ RST`) |
| 8 | Event Log | **Не выполнено** | Пункт/кнопка отсутствуют в симуляторе T480; путь для реального BIOS зафиксирован |
| 9 | Factory Defaults | **Частично не выполнено** | `Load Setup Defaults` выполнено; кнопка `Reset System to Factory Defaults` отсутствует в симуляторе |
| 10 | Полный сценарий | Выполнено | Все 6 шагов пройдены, настройки проверены |