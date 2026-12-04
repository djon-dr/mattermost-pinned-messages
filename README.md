# Закреплённые сообщения для Mattermost 12.1.0

Патч добавляет лимит в пять закрепов на канал, стрелки для навигации по списку и кнопку, которая переключает панель между боковым и плавающим режимами.

## Сборка на Ubuntu 24.04

Понадобятся Git, Go 1.26.10 или новее, Node.js 24.11.1 и npm 11.6.2. Выполните команды на машине сборки. Путь PATCH должен указывать на скачанный файл патча.

```bash
sudo apt install git build-essential ca-certificates python3
PATCH="$HOME/Downloads/mattermost-12.1.0-pinned-messages.patch"
git clone --depth 1 --branch v12.1.0 https://github.com/mattermost/mattermost.git mattermost-src-12.1.0
cd mattermost-src-12.1.0
git apply --check "$PATCH" && git apply "$PATCH"
```

После успешного применения соберите сервер и клиент.

```bash
(cd server && go work init . ./public &&   go build -trimpath -o ../mattermost-patched ./cmd/mattermost)
(cd webapp && npm ci &&   NODE_OPTIONS=--max-old-space-size=4096 npm run build)
./mattermost-patched version
test -s webapp/channels/dist/index.html
```

## Установка

Для Team Edition 12.1.0 из tarball с systemd проверьте пути установки командой `systemctl show mattermost -p ExecStart -p WorkingDirectory -p User`. В стандартной установке каталог приложения — `/opt/mattermost`.

1. Сделайте резервную копию базы, конфигурации и файлов Mattermost. Сохраните текущие `bin/mattermost`, `client/`, `i18n/en.json` и `i18n/ru.json` для отката.
2. Остановите сервис командой `sudo systemctl stop mattermost`.
3. Установите `mattermost-patched` вместо `bin/mattermost`, замените каталог `client/` содержимым `webapp/channels/dist/`, скопируйте `server/i18n/{en,ru}.json` в установленный каталог `i18n/`. Сохраните права доступа и capabilities исходного бинарника, если они настроены.
4. Запустите сервис командой `sudo systemctl start mattermost` и проверьте закрепы в тестовом канале. Для отката остановите сервис, верните сохранённые файлы и запустите его снова.

Для APT или Docker соберите свой пакет или образ. Для Enterprise используйте сборку с соответствующими компонентами редакции.

[Документация Mattermost по установке из tarball](https://docs.mattermost.com/deployment-guide/server/linux/deploy-tar)  
[Документация по резервному копированию перед обновлением](https://docs.mattermost.com/administration-guide/upgrade/upgrading-mattermost-server)
