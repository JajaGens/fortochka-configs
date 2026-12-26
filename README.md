# Настройки «Форточки» для Claude Code, Codex, ChatGPT и OpenCode

Готовые файлы, чтобы подключить программы для работы с кодом к [Форточке](https://fortochka-api.ru/) – API нейросетей с оплатой в рублях. VPN не нужен, ключ один на все программы.

| Программа | Файл | Какие модели работают |
| --- | --- | --- |
| Claude Code | [claude-code/settings.json](claude-code/settings.json) | Claude |
| Codex и приложение ChatGPT | [codex/config.toml](codex/config.toml) | GPT и другие, кроме Claude |
| OpenCode | [opencode/opencode.json](opencode/opencode.json) | DeepSeek, GPT, Kimi и другие, кроме Claude |

Сначала создайте ключ [в кабинете](https://fortochka-api.ru/account?tab=keys). Он начинается с `sk-`. Не публикуйте его и не отправляйте в чаты.

Если файл настроек у вас уже есть, сделайте копию и добавьте в него только нужный блок.

## Claude Code

1. Скопируйте содержимое [settings.json](claude-code/settings.json) в `~/.claude/settings.json`. В Windows это `%USERPROFILE%\.claude\settings.json`.
2. Замените `sk-ваш-ключ` на свой ключ.
3. Проверьте:

```bash
claude -p "Ответь одним словом: OK"
```

Адрес здесь без `/v1`: Claude Code добавляет его сам. Если программа пишет, что не знает модель, обновите ее командой `claude update`. [Подробная инструкция и ошибки](https://fortochka-api.ru/docs/claude-code)

## Codex

1. Скопируйте строки из [config.toml](codex/config.toml) в начало файла `~/.codex/config.toml`. В Windows это `%USERPROFILE%\.codex\config.toml`. Старые строки `model` и `model_provider` удалите.
2. Создайте рядом файл с именем `.env` и одной строкой, как в [env.example](codex/env.example). Вместо `sk-ваш-ключ` вставьте свой ключ.
3. Проверьте:

```bash
codex exec --skip-git-repo-check "Ответь одним словом: OK"
```

## Приложение ChatGPT

Провайдера можно добавить в самом приложении, без `config.toml`:

1. Откройте настройки, раздел «Поставщики моделей», и нажмите «Добавить».
2. Заполните поля:
   - Имя: `Fortochka`
   - Базовый URL: `https://api.fortochka-api.ru/v1`
   - Аутентификация: «Переменная среды»
   - Переменная среды с API-ключом: `FORTOCHKA_API_KEY`
3. Включите «Назначить текущим провайдером» и сохраните.
4. Положите ключ в файл `.env` из второго шага для Codex: в форму вписывается только имя переменной.
5. Полностью закройте ChatGPT и откройте снова.

Ошибка `Missing environment variable: FORTOCHKA_API_KEY` означает, что приложение не нашло этот файл или строку в нем.

В списке будут только модели GPT: его составляет приложение. Другую модель можно указать в `config.toml`, в строке `model`.

## OpenCode

1. Скопируйте [opencode.json](opencode/opencode.json) в `~/.config/opencode/opencode.json`. В Windows это `%USERPROFILE%\.config\opencode\opencode.json`.
2. Создайте рядом файл `fortochka-key` без расширения и вставьте в него только ключ.
3. Проверьте:

```bash
opencode run "Ответь одним словом: OK"
```

Настройки подходят для OpenCode 1 и 2. [Подробная инструкция и ошибки](https://fortochka-api.ru/docs/opencode)

## Если не работает

| Ответ | Что сделать |
| --- | --- |
| 401 | Проверьте, что ключ вставлен целиком и не отозван |
| 402 или 403 | Проверьте в кабинете баланс и ключ |
| 404 | Сверьте адрес: у Claude Code он без `/v1`, у остальных с `/v1` |

Цены и точные ID моделей есть [в каталоге](https://fortochka-api.ru/#catalog).

«Форточка» – независимый сервис. Она не связана с Anthropic, OpenAI и OpenCode.
