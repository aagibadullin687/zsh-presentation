# Настройка zsh. Специфика по сравнению с bash

## Описание

Доклад о настройке оболочки zsh: конфигурационные файлы, промпт, автодополнение, плагины и опции setopt. Сравнение с bash на конкретных примерах.

Шаблон презентации: [yamadharma/academic-presentation-markdown-template](https://github.com/yamadharma/academic-presentation-markdown-template)

## Структура проекта

```
.
├── README.md                           # описание проекта
├── conspect.md                         # конспект доклада
├── package.json                        # метаданные проекта
├── speech.docx                         # текст выступления (~8 минут)
├── zsh_presentation.pptx               # презентация (скомпилированная)
└── presentation/
    ├── presentation.qmd                # исходник презентации (Quarto Markdown)
    ├── _quarto.yml                     # конфигурация Quarto (beamer + revealjs)
    ├── Makefile                        # сборка: make → quarto render
    ├── image/                          # изображения для слайдов
    └── _resources/
        ├── image/
        │   └── logo_rudn.png           # логотип РУДН
        └── tex/
            └── beamer.tex              # настройки LaTeX-темы
```

## Сборка презентации

Требуется [Quarto](https://quarto.org/) и LaTeX (для PDF).

```bash
cd presentation
make          # собрать PDF и HTML
make clean    # удалить _output
make cleanall # удалить _output и .quarto
```

Результаты сборки появятся в `presentation/_output/`:

- `presentation.pdf` — PDF через beamer
- `presentation.html` — HTML через reveal.js

## Содержание презентации

| № | Тема | Содержание |
|---|------|------------|
| 1 | Титульный | Название, автор |
| 2 | Чем bash неудобен | Сравнение: автодополнение, подсказки, промпт |
| 3 | Конфигурационные файлы | Таблица: .bashrc/.zshrc, .bash_profile/.zprofile |
| 4 | .zshrc — основной файл | Пример: промпт, алиасы, история |
| 5 | Автодополнение | Tab-меню, контекстное дополнение, код настройки |
| 6 | Промпт: zsh vs bash | Таблица синтаксиса (%n vs \u, цвета) |
| 7 | Плагины | Реальный конфиг Oh My Zsh с плагинами |
| 8 | Полезные опции setopt | Таблица опций с аналогами в bash |
| 9 | Миграция bash → zsh | 5 шагов перехода |
| 10 | Что запомнить | Конкретные выводы |

## Источники

- [Документация Zsh](https://zsh.sourceforge.io/Doc/)
- [Oh My Zsh](https://ohmyz.sh/)
- [zsh-autosuggestions](https://github.com/zsh-users/zsh-autosuggestions)
- [zsh-syntax-highlighting](https://github.com/zsh-users/zsh-syntax-highlighting)
- [Bash Reference Manual](https://www.gnu.org/software/bash/manual/)

## Автор

АМ
