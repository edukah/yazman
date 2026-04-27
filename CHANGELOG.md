# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] - 2026-04-27

Initial public release.

### Added
- Modular WYSIWYG rich text editor built on a dual `Paper` + DOM model.
- Format hierarchy: `Block`, `BlockEmbed`, `Container`, `Inline`, `InlineEmbed`, `Text`.
- Built-in formats: paragraph, headings, lists, blockquote, pre, hyperlink, image, figure, sup/sub, strong, em.
- Modules: toolbar, history (undo/redo), clipboard (plain-text paste), autosave (adapter pattern), dialog.
- Public API: `format()`, `insertNode()`, `deleteContent()`, `update()`, `setContent()`, `getContent()`, `focus()`, `isEmpty()`.
- Static API: `Yazman.autoInit()`, `Yazman.register()`, `Yazman.plugin()`.
- Event emitter (`on`, `off`, `emit`) with built-in `text-change`, `selection-change`, `focus`, `blur` events.
- Centralized `handleError()` with `onError` consumer callback.
- HTML `data-yazman-*` attribute configuration with type coercion.
- ESM bundle with TypeScript definitions and standalone CSS/SCSS.
