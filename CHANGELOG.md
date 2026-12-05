# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
Версии сверены с git-тегами и релизами на GitHub.

## [Unreleased]

### Fixed
- Рендеринг исходящих сообщений в `src/channel.ts` и корректный вызов плагина в `index.ts` после слияния channel-архитектуры (2026-12-04)
- Social preview карточка 1200×630 (2026-11-26)

## [1.1.0] - 2026-10-27

### Added
- Публикация npm-пакета `@ruslanstrogov/max-openclaw` в GitHub Packages (`npm.pkg.github.com`, CI-workflow)
- Техническая документация: API reference, архитектура, deployment guide
- `SECURITY.md`, шаблоны issue/PR, Git Workflow и ветка `develop`
- Cross-links на org-репозитории KremenkiLan и PlayBayStreaming в «Related Projects»
- CONTRIBUTING.md, social preview

### Changed
- README приведён к стилю `max-hermes`: блок «Опенсорс», русский флаг в футере

## [1.0.0] - 2026-06-20

### Added
- Первый релиз: канал MAX для OpenClaw (`createChatChannelPlugin`)
- DM-политики безопасности: pairing, allowlist, open, disabled
- Групповые чаты с политиками на группу
- Исходящие текст и медиа (изображения, файлы, аудио) через MAX upload API
- Inline keyboard и callback-кнопки
- Индикатор «Печатает...» через heartbeat
- Проверка подписи webhook (HMAC-SHA256)
- Конфиг-адаптер для setup-flow OpenClaw
- TypeScript + компиляция в JS (`dist`), CI, авторелизы, unit-тесты (Vitest)