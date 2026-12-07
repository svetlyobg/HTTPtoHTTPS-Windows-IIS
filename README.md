# HTTPtoHTTPS-Windows-IIS

![License](https://img.shields.io/github/license/svetlyobg/HTTPtoHTTPS-Windows-IIS)
![GitHub repo size](https://img.shields.io/github/repo-size/svetlyobg/HTTPtoHTTPS-Windows-IIS)
![GitHub top language](https://img.shields.io/github/languages/top/svetlyobg/HTTPtoHTTPS-Windows-IIS)
![GitHub language count](https://img.shields.io/github/languages/count/svetlyobg/HTTPtoHTTPS-Windows-IIS)
![GitHub pull requests](https://img.shields.io/github/issues-pr/svetlyobg/HTTPtoHTTPS-Windows-IIS)
![GitHub issues](https://img.shields.io/github/issues/svetlyobg/HTTPtoHTTPS-Windows-IIS)
![Twitter Follow](https://img.shields.io/twitter/follow/svkosev?style=social)

[Български](#български) · [English](#english)

---

## Български

### Какво прави

Ръководство за настройка на входящо правило (Inbound Rule) в **IIS URL Rewrite** на Windows Server, което пренасочва автоматично всички HTTP заявки към HTTPS с постоянен редирект **301 (Permanent)**.

### Изисквания

- Windows Server с инсталиран **IIS (Internet Information Services)**
- Инсталиран модул **IIS URL Rewrite**
- Конфигуриран валиден HTTPS binding и SSL/TLS сертификат за сайта

### Настройка на правилото

Отворете **IIS Manager** → изберете сайта → **URL Rewrite** → **Add Rule(s)...** → **Blank rule** (Inbound rule) и въведете следните параметри:

#### 1. Име и Match URL

| Параметър | Стойност |
| --- | --- |
| Name | `http to https` |
| Requested URL | `Matches the Pattern` |
| Using | `Regular Expressions` |
| Pattern | `(.*)` |
| Ignore case | Включено (Checked) |

#### 2. Conditions

- **Logical grouping:** `Match All`
- **Track capture groups across conditions:** Изключено (Unchecked)

| Input | Type | Pattern |
| --- | --- | --- |
| `{HTTPS}` | `Matches the Pattern` | `^OFF$` |

![Редактиране на входящо правило в IIS URL Rewrite](01-Edit-Inbound-Rule.jpg)

#### 3. Action

| Параметър | Стойност |
| --- | --- |
| Action type | `Redirect` |
| Redirect URL | `https://example.org/{R:1}` |
| Append query string | Включено (Checked) |
| Redirect type | `Permanent (301)` |

![Настройка на Action в IIS URL Rewrite](02-Server-Variables.jpg)

### Важно

- Заменете `example.org` в `Redirect URL` с вашия реален домейн.
- Постоянният редирект `Permanent (301)` се кешира от браузърите. Уверете се, че HTTPS достъпът работи коректно преди да активирате правилото (или тествайте първо с `Temporary (307)` / `Found (302)`).

### Лиценз

Този проект е лицензиран под [MIT License](LICENSE).

---

## English

### Overview

A configuration guide for setting up an **IIS URL Rewrite** inbound rule on Windows Server to automatically redirect all HTTP requests to HTTPS using a **301 Permanent** redirect.

### Requirements

- Windows Server with **IIS (Internet Information Services)** installed
- **IIS URL Rewrite** module installed
- A valid HTTPS binding and SSL/TLS certificate configured for the site

### Rule Configuration

Open **IIS Manager** → select your site → **URL Rewrite** → **Add Rule(s)...** → **Blank rule** (Inbound rule) and configure the following settings:

#### 1. Name and Match URL

| Setting | Value |
| --- | --- |
| Name | `http to https` |
| Requested URL | `Matches the Pattern` |
| Using | `Regular Expressions` |
| Pattern | `(.*)` |
| Ignore case | Checked |

#### 2. Conditions

- **Logical grouping:** `Match All`
- **Track capture groups across conditions:** Unchecked

| Input | Type | Pattern |
| --- | --- | --- |
| `{HTTPS}` | `Matches the Pattern` | `^OFF$` |

![Edit Inbound Rule in IIS URL Rewrite](01-Edit-Inbound-Rule.jpg)

#### 3. Action

| Setting | Value |
| --- | --- |
| Action type | `Redirect` |
| Redirect URL | `https://example.org/{R:1}` |
| Append query string | Checked |
| Redirect type | `Permanent (301)` |

![Action configuration in IIS URL Rewrite](02-Server-Variables.jpg)

### Notes

- Replace `example.org` in `Redirect URL` with your actual domain name.
- `Permanent (301)` redirects are cached by browsers. Verify that HTTPS works properly before enabling the rule (or test with `Temporary (307)` / `Found (302)` first).

### License

This project is licensed under the [MIT License](LICENSE).
