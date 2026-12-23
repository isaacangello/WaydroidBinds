# Internacionalização (i18n) — estado e pendências

Revisado em 2026-12-07. A internacionalização da GUI está parcialmente implementada: o código contém o gerenciador e os catálogos fonte, mas o fluxo atual não produz nem instala os arquivos Qt compilados necessários para carregá-los.

## Implementado

- `gui/main_window.py` usa `self.tr()` com contextos para strings da interface.
- `gui/main.py` inicializa `TranslationsManager` antes de criar a janela.
- `gui/translations_manager.py` escolhe português para locales iniciados por `pt` e inglês para os demais; tenta carregar traduções embutidas ou arquivos `.qm` no diretório `gui/`.
- Os catálogos fonte estão em `gui/translations/waydroid-binds_pt.ts` e `gui/translations/waydroid-binds_en.ts`.
- `gui/translations/translations.qrc` lista os dois arquivos `.qm` esperados. O `pkgdesc` do `packaging/arch/PKGBUILD` está em inglês.

## Pendências para ativar as traduções nos pacotes

1. Compilar os catálogos `.ts` para `.qm` com `pyside6-lrelease`.
2. Tornar os recursos acessíveis no programa: compilar/incluir o `.qrc` e carregar o módulo de recursos, ou instalar os `.qm` no caminho de arquivos que `TranslationsManager` procura. Hoje o `.qrc` não é compilado nem importado pelo código, e o caminho de fallback do gerenciador (`gui/*.qm`) difere do diretório dos catálogos (`gui/translations/`).
3. Incluir as etapas e arquivos no CI e em todos os pacotes, depois validar os pacotes com locale `pt_BR` e com outro locale (fallback inglês).

Até essas etapas serem concluídas e verificadas, não considerar a tradução funcional nas instalações distribuídas. As mensagens dos scripts de linha de comando não estão cobertas por este plano.
