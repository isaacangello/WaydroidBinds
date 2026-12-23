# Waydroid Shared Folders

Aplicativo Linux para compartilhar pastas do host com o Android no Waydroid por bind mounts. Inclui uma interface gráfica em PySide6, ferramentas de diagnóstico de rede e configuração de firewall.

## Instalação

As releases publicadas no GitHub produzem pacotes `.deb`, `.rpm` e `.pkg.tar.zst` quando uma tag `v*` é enviada. A publicação no AUR também é feita pelo workflow quando o segredo de acesso ao AUR está configurado. O workflow atual **não gera pacote Flatpak**.

Para construir localmente:

```bash
# Debian/Ubuntu (na raiz do repositório)
cp -r packaging/debian debian && dpkg-buildpackage -b -us -uc

# Arch Linux
makepkg -f -p packaging/arch/PKGBUILD

# Executar diretamente do repositório
./waydroid-binds-gui
```

Após instalar um pacote, execute `waydroid-binds-gui` para abrir o painel.

## Requisitos

- [Waydroid](https://waydro.id/) instalado e inicializado para o usuário que usará os binds.
- Python 3 e PySide6 para executar a interface gráfica.
- `pkexec` ou `sudo` para as operações privilegiadas de montagem e firewall.

## Pastas compartilhadas

| Host | Android |
|---|---|
| `~/Downloads` | `/sdcard/Download` |
| `~/Documentos` | `/sdcard/Documents` |
| `~/Imagens` | `/sdcard/Pictures` |
| `~/videos` | `/sdcard/Movies` |
| `~/Waydroid/WhatsApp` | `/sdcard/Android/media/com.whatsapp/WhatsApp/Media` |

Ative todos os binds ou selecione apenas alguns pelo nome:

```bash
pkexec ./setup-waydroid-binds.sh
pkexec ./setup-waydroid-binds.sh Downloads Imagens
pkexec ./revert-waydroid-binds.sh
pkexec ./copy-existing-media.sh
```

O script cria as pastas de origem que faltarem e aplica `chmod 777` nelas para permitir escrita pelos aplicativos Android. Isso concede acesso de escrita a todos os usuários locais; revise essa escolha se o computador tiver múltiplos usuários não confiáveis.

## Persistência

Os binds selecionados são registrados em `/etc/waydroid-binds.conf`, com uma entrada por usuário (`usuario:Downloads,Imagens,...`). Um drop-in do `systemd` em `/etc/systemd/system/waydroid-container.service.d/` executa `apply-binds.sh` a cada início do container. O caminho da home de cada usuário é resolvido com `getent` em cada execução. A reversão remove a configuração do usuário atual e mantém as entradas de outros usuários.

A persistência do firewall usa um drop-in separado, que executa `setup-waydroid-firewall.sh boot`. Esses mecanismos não dependem de editar o hook distribuído pelo pacote Waydroid; blocos legados do projeto são removidos durante aplicação ou reversão.

## Rede e firewall

Verifique primeiro o estado atual; para aplicar ou reverter a configuração, use:

```bash
pkexec ./setup-waydroid-firewall.sh check
pkexec ./setup-waydroid-firewall.sh
pkexec ./setup-waydroid-firewall.sh revert
```

O script detecta `firewalld`, UFW, `nftables` ou `iptables`, habilita o encaminhamento IPv4, configura regras de forwarding/NAT e reinstala a configuração no início do container. **A aplicação pode alterar configurações globais do host:** define a política `iptables FORWARD` como `ACCEPT` e, com `firewalld`, adiciona `waydroid0` à zona `trusted`. Revise as regras existentes e o efeito sobre a segurança da máquina antes de aplicar. O modo `check` apenas diagnostica e não altera as regras.

## Interface gráfica

O painel `waydroid-binds-gui` tem quatro abas: Pastas compartilhadas, Rede / Firewall, Mídia do WhatsApp e Status. As operações privilegiadas solicitam autenticação por `pkexec`.

```bash
./waydroid-binds-gui              # abrir a interface
./waydroid-binds-gui --dry-run    # simular comandos sem executá-los
```

O repositório contém fontes de tradução pt-BR e inglês, mas a compilação e inclusão dos arquivos Qt `.qm` ainda não estão integradas ao empacotamento; consulte `PLAN_I18N.md` para o estado dessa pendência.

## Scripts

| Script | Função |
|---|---|
| `setup-waydroid-binds.sh` | Aplica os binds selecionados e configura persistência por usuário. |
| `apply-binds.sh` | Reaplica os binds registrados quando o container inicia. |
| `revert-waydroid-binds.sh` | Desmonta os binds do usuário atual e remove sua configuração persistente. |
| `copy-existing-media.sh` | Copia mídias existentes do WhatsApp para a pasta compartilhada. |
| `setup-waydroid-firewall.sh` | Diagnostica, configura, reaplica no início do container ou reverte regras de rede. |

## Desenvolvimento

O workflow de CI executa ShellCheck, Ruff, compilação dos módulos Python, Actionlint e um smoke test da GUI em modo offscreen. O workflow de release empacota os formatos listados acima para tags `v*`.

## Referência

- [Documentação oficial do Waydroid — Shared Folder](https://docs.waydro.id/faq/setting-up-a-shared-folder)
- Método base: `mount --bind <origem> <destino>` na pasta de mídia do Waydroid do usuário.
