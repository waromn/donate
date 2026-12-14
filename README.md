## Опубликовано (15.12.2026)

| Хостинг | URL | Как выложено |
|---|---|---|
| GitHub Pages | https://waromn.github.io/donate/ | репозиторий waromn/donate, ветка main, Pages включён через API |
| Netlify | https://donate-waromn.netlify.app/ | Netlify CLI, проект donate-waromn; SSO-защита отключена |
| Cloudflare Pages | https://donate-waromn.pages.dev/ | wrangler, проект donate-waromn |

Аккаунты (обе — через GitHub OAuth, на mail el.nebrey@gmail.com): Netlify — team «waromn's team»; Cloudflare — аккаунт d6d08f75c1e309a9c69deb0e4f9572f2.
# Лендинг с кошельком для пожертвований

## Файл

`index.html` — один самодостаточный файл (HTML + CSS + JS + QR в base64).
Внешних зависимостей нет: можно открыть двойным кликом или положить на любой хостинг.

Открыть локально: `C:\Users\omn\Documents\deepseek-harness\default-workspace\donate\index.html`

## Что внутри

- шапка «Поддержите разработку CAM» и три факта о проекте;
- 5 кошельков: BTC (segwit и legacy), ETH/USDT-ERC20, USDT TRC-20, LTC;
- у каждого — QR-код, адрес, кнопка «Копировать», ссылка в эксплорере;
- «Как перевести» и блок «Безопасность»;
- **сид-фразы в файле нет** — только публичные адреса.

## Как редактировать

Тексты и адреса — в `C:\Users\omn\wallet\addresses.txt` (адреса) и `index.html` (тексты).
Если поменяешь адрес — поменяй и QR: пересобери через `D:\gerb-scratch\make-landing.py`
(он берёт адреса и QR из `C:\Users\omn\wallet\`).

## Как опубликовать (варианты)

| Способ | Что нужно |
|---|---|
| **GitHub Pages** | репозиторий `donate` → Settings → Pages → Branch `main` / root; получится `https://<user>.github.io/donate/` |
| **Netlify Drop** | открыть `app.netlify.com/drop` и перетащить папку `donate` — живёт сразу |
| **Cloudflare Pages** | Direct Upload папки `donate` |
| Свой сервер | скопировать `index.html` в `nc_files`-подобную папку веб-сервера |

Перед публикацией: проверить, что нет приватных путей и сида (в этом файле — только адреса).

## Проверка

- рендер проверен в Edge (1280×2600) — скриншот `D:\gerb-scratch\donate-preview-tall.png`;
- все 5 адресов в файле совпадают с `C:\Users\omn\wallet\addresses.txt`;
- слов сида в HTML нет (проверено скриптом).

