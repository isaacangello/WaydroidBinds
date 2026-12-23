# Waydroid Shared Folders — checkpoint

## Estado do projeto (revisado em 2026-12-07)

A versão mais recente registrada no `CHANGELOG.md` é `v1.6.0` (2026-11-16). O projeto é um aplicativo Linux em PySide6 e um conjunto de scripts para bind mounts, cópia de mídias e configuração de rede do Waydroid.

## Funcionalidades atuais

- GUI com quatro abas: Pastas compartilhadas, Rede / Firewall, Mídia do WhatsApp e Status; inclui `--dry-run`.
- Os cinco binds podem ser aplicados em conjunto ou selecionados individualmente:

| Host | Android |
|---|---|
| `~/Downloads` | `/sdcard/Download` |
| `~/Documentos` | `/sdcard/Documents` |
| `~/Imagens` | `/sdcard/Pictures` |
| `~/videos` | `/sdcard/Movies` |
| `~/Waydroid/WhatsApp` | `/sdcard/Android/media/com.whatsapp/WhatsApp/Media` |

- A configuração persistente dos binds fica em `/etc/waydroid-binds.conf`, com uma entrada por usuário. `apply-binds.sh` resolve as homes via `getent` e reaplica os mounts por meio de um drop-in `ExecStartPost` do serviço `waydroid-container`.
- O firewall usa um drop-in independente do `systemd`; o script oferece diagnóstico, aplicação, reversão e o modo `boot` para reaplicar regras.
- Aplicar os binds executa `chmod 777` nas pastas de origem. A configuração de firewall pode definir a política global `FORWARD` como `ACCEPT` e colocar `waydroid0` na zona `trusted` do `firewalld`; consulte os avisos do README antes de usar.

## Distribuição e validação automatizada

- As releases geram `.deb`, `.rpm` e `.pkg.tar.zst` para tags `v*`; o workflow atual não gera Flatpak. A publicação no AUR depende de um segredo configurado no GitHub.
- A CI contém verificações com ShellCheck, Ruff, `py_compile`, Actionlint e smoke test da GUI em modo offscreen. Isso descreve as verificações configuradas, não uma execução recente nem testes em um sistema Waydroid real.

## Pendências conhecidas

- A internacionalização tem catálogos fonte `.ts`, gerenciador Qt e arquivo `.qrc`, mas os arquivos `.qm` e as etapas de compilação/empacotamento não estão presentes no fluxo atual. Detalhes em `PLAN_I18N.md`.
- A cópia das mídias existentes do WhatsApp deve ser validada com atenção antes de depender dela; a lógica não foi testada durante esta revisão documental.
