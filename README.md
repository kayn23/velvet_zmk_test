# Velvet ZMK

## Переключение языка в macOS

Английскую раскладку Dvorak задаёт прошивка Velvet. В macOS для английского используется источник ввода **ABC**, а для русского — **Russian**.

| Действие на клавише смены языка | Результат |
| --- | --- |
| Короткое нажатие на слое `BASE` | Velvet включает `DVORAK` и отправляет `F18`. Karabiner выбирает **ABC**. |
| Короткое нажатие на слое `DVORAK` | Velvet возвращается на `BASE` и отправляет `F19`. Karabiner выбирает **Russian**. |
| Удержание на 650 мс | Velvet переключает только слой `BASE` ↔ `DVORAK`. Источник ввода macOS остаётся прежним. |

Если слой и источник ввода разошлись, удержи клавишу один раз, чтобы подстроить слой под текущий язык macOS.

## Настройка Karabiner-Elements

1. В **Системные настройки → Клавиатура → Ввод текста → Изменить** добавь **ABC** и **Russian**. В **All Input Sources** отключи **Automatically switch to a document’s input source**, чтобы macOS не меняла язык при переходе между документами.
2. Установи [Karabiner-Elements](https://karabiner-elements.pqrs.org/) и выдай разрешения, которые приложение запросит при первом запуске.
3. Из корня репозитория скопируй [файл правила](karabiner/velvet-input-sources.json) в каталог Karabiner.

   ```sh
   mkdir -p ~/.config/karabiner/assets/complex_modifications
   cp karabiner/velvet-input-sources.json ~/.config/karabiner/assets/complex_modifications/
   ```

4. Открой **Karabiner-Elements → Complex Modifications → Add predefined rule** и нажми **Enable** рядом с **Velvet: F18 selects English, F19 selects Russian**.
5. В **Devices** проверь, что для **velvet left** включено **Modify events**.
6. После прошивки проверь оба действия в текстовом поле. При коротком нажатии индикатор ввода должен переключаться между **ABC** и **Russian**, а при удержании — оставаться прежним.

### Если нужен другой источник ввода

1. Добавь нужную раскладку в macOS и выбери её в меню ввода. В **Karabiner-EventViewer → Variables** скопируй значение `input_source.input_source_id`. [Документация Karabiner](https://karabiner-elements.pqrs.org/docs/json/complex-modifications-manipulator-definition/to/select-input-source/)
2. Перед включением правила измени скопированный JSON в каталоге Karabiner. Если правило уже включено, открой его через **Complex Modifications → Edit**. В блоке `select_input_source` замени значение `input_source_id` для `f18` (английский слой) или `f19` (русский слой).
3. Укажи идентификатор как регулярное выражение с точным совпадением. Например, для **U.S.** с идентификатором `com.apple.keylayout.US` значение в JSON выглядит так:

   ```json
   "input_source_id": "^com\\.apple\\.keylayout\\.US$"
   ```
