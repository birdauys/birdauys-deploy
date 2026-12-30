# birdauys-deploy

Сначала прочитай общие правила: `../birdauys-docs/AGENTS.md`.
Нет такой папки: https://github.com/birdauys/birdauys-docs/blob/main/AGENTS.md

## Особенности
- Каждый PR здесь меняет работающий сервер. В описании пиши, что изменится и как откатить.
- Секреты только через Sealed Secrets, в открытом виде никогда.
- Версии образов в `envs/test` обновляет робот, в `envs/prod` человек через PR.
