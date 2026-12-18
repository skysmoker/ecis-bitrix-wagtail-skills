# git-skills — скиллы OpenCode для проекта «Портал СНГ»

Каталог скиллов (навыков) для OpenCode, общий на разных компьютерах.
В репозитории только текст — секретов (паролей, ключей) здесь нет.

## Содержимое

| Папка | Назначение |
|---|---|
| `ecis-bitrix-wagtail/` | Перенос и синхронизация данных `e-cis.info` (Bitrix) → `new.e-cis.info` (Wagtail): новости (iblock 2), направления сотрудничества (iblock 7), информация (iblock 9, `/page/`) |

## Как установить на другом компьютере

Скилл в OpenCode — это папка с файлом `SKILL.md` (и вложенными `references/`, `scripts/`).

1. Клонировать репозиторий:

   ```powershell
   git clone https://github.com/skysmoker/ecis-bitrix-wagtail-skills.git "$HOME\git-skills"
   ```

2. Скопировать нужные скиллы в глобальную папку скиллов OpenCode:

   ```powershell
   New-Item -ItemType Directory -Force -Path "$HOME\.config\opencode\skills" | Out-Null
   Copy-Item -Path "$HOME\git-skills\ecis-bitrix-wagtail" -Destination "$HOME\.config\opencode\skills" -Recurse -Force
   ```

3. Проверить: в новой сессии OpenCode скилл должен быть виден в списке доступных; попросите «загрузи скилл ecis-bitrix-wagtail».

Перезапуск OpenCode не нужен — он следит за папкой `skills` сам (при странностях — `/reload`).

## Что нужно на новой машине, кроме скилла

Скилл — только инструкции. Для реальной работы понадобятся:

- рабочая папка `migration/` с локальными скриптами (`_*.py`, `_wg.ps1`, PHP-выгрузки, импортёры);
- переменная окружения `PLINK_PW` с паролем SSH (в скилл и этот репозиторий **не** входит);
- PuTTY (`plink.exe`, `pscp.exe`);
- доступ через Tailscale к серверу Wagtail (`portal`).

Подробности — в `ecis-bitrix-wagtail/SKILL.md`.

## Обновление скилла

Скилл правится в этом репозитории, затем изменения копируются в `~/.config/opencode/skills/`.

```powershell
git add .
git commit -m "Краткое описание изменений на русском"
git push
```

На другом компьютере — `git pull`, затем повторный `Copy-Item` из шага 2.
