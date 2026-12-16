# site-cicd

![Deploy static site](https://github.com/chmod-yourself/site-cicd/actions/workflows/deploy.yml/badge.svg)

Статический сайт для лабораторной работы №6 «Автоматизация развёртывания проекта с помощью GitHub Actions (CI/CD)» по дисциплине «Информатика».

Сайт: https://chmod-yourself.github.io/site-cicd/

## Файлы

- `index.html` — главная страница сайта.
- `style.css` — стили страницы.
- `.github/workflows/deploy.yml` — workflow: проверка HTML и CSS и автоматическая публикация на GitHub Pages.

## CI/CD

Workflow `Deploy static site` запускается при каждом push в ветвь `main`: проверяет HTML валидатором `html-validate` и CSS валидатором `csstree-validator`, затем публикует сайт на GitHub Pages.
