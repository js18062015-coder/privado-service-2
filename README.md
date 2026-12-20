# RecompOS

Protótipo reproduzível de uma distribuição Linux x86_64 para jogos recompilados, baseada em Arch Linux e iniciada diretamente no RecompLauncher.

> Estado: protótipo alpha. A estrutura, os scripts e os serviços podem ser revisados sem baixar pacotes. A ISO deve ser compilada em Arch Linux x86_64 com internet e testada em VM e hardware antes de uso real.

## Requisitos mínimos de hardware

O alvo mínimo oficial do RecompOS para iniciar o sistema e executar recomps básicos é:

- Processador Intel Core i3 de 4ª geração, equivalente ou superior, com arquitetura x86_64 e suporte a SSE4.2.
- 8 GB de memória RAM.
- GPU compatível com Vulkan 1.1, com pelo menos 2 GB de VRAM dedicada ou memória gráfica disponível.
- 40 GB de armazenamento livre; SSD recomendado.
- Tela com resolução mínima de 1280 x 720.
- Controle USB/Bluetooth ou teclado e mouse.
- Inicialização UEFI ou BIOS legado.

Esses requisitos garantem apenas o funcionamento do sistema e de recomps leves. Cada recomp pode exigir CPU, GPU, memória, armazenamento ou recursos Vulkan superiores. GPUs integradas sem 2 GB dedicados podem funcionar quando disponibilizam memória compartilhada suficiente, mas não fazem parte da configuração mínima garantida.

## Objetivos da primeira versão

- ISO live inicializável por UEFI e BIOS, gerada com `archiso`.
- Sessão de console com login automático e RecompLauncher.
- RecompLauncher instalado pelo pacote Arch oficial da versão escolhida.
- Gamescope, GameMode, MangoHud, PipeWire, Bluetooth e suporte a controles.
- KDE Plasma como modo desktop de manutenção.
- Instalador gráfico Calamares, quando disponível no repositório configurado.
- Nenhum jogo, ROM, BIOS, chave, firmware proprietário externo ou arquivo protegido incluído.

## Modelo de segurança

A imagem usa uma conta live `recomp` com senha vazia somente na mídia live. O sudo sem senha serve exclusivamente para a sessão live e é removido da configuração do sistema instalado pelo Calamares. Antes de distribuir a ISO, confira esse comportamento no instalador.

Secure Boot não está configurado nesta versão. Para usá-lo, assine o carregador, o kernel e os módulos com chaves administradas por você.

## Compilação rápida

Em uma máquina Arch Linux x86_64 atualizada:

```bash
sudo pacman -Syu --needed archiso git curl jq
./scripts/fetch-recomplauncher.sh
sudo ./scripts/build-iso.sh
```

A ISO e seu SHA-256 serão gravados em `out/`.

Também é possível usar o workflow manual em `.github/workflows/build-iso.yml`. GitHub Actions não substitui testes locais e pode exigir ajustes caso a versão atual do ArchISO ou dos pacotes mude.

## Teste em QEMU

```bash
./scripts/test-qemu.sh out/RecompOS-*.iso
```

Para desempenho gráfico, áudio, suspensão, controles e Bluetooth, faça testes adicionais em hardware real.

## Fluxo de inicialização

1. A mídia live inicia no alvo gráfico.
2. SDDM autentica automaticamente o usuário `recomp`.
3. A sessão `RecompOS` executa `recompos-session`.
4. A sessão tenta iniciar `recomplauncher`; se falhar, abre o KDE Plasma.
5. O usuário pode selecionar `Plasma (Wayland)` na tela de login para manutenção.

## Fixação de versão

`scripts/fetch-recomplauncher.sh` consulta a release informada por `RECOMP_TAG` ou a release mais recente, baixa o pacote Arch x86_64 e registra URL, versão e SHA-256 em `vendor/manifest.env`. O build recusa continuar sem esse manifesto.

Exemplo:

```bash
RECOMP_TAG=v0.95.0-beta.2 ./scripts/fetch-recomplauncher.sh
```

Não confie apenas no nome do arquivo. Revise a origem e o checksum antes de publicar uma imagem.

## Limitações conhecidas

- Alvo inicial: PCs x86_64 com UEFI/BIOS e GPU AMD/Intel; Nvidia precisa de validação específica.
- O RecompLauncher ainda está em beta.
- O comando exato para abrir automaticamente o Big Picture não foi presumido. A sessão abre o launcher; ative Big Picture nas configurações do aplicativo até existir uma opção CLI documentada e estável.
- O Calamares pode não estar nos repositórios oficiais do Arch em determinado momento. O script verifica isso e orienta a configurar um repositório confiável ou remover o pacote do perfil.
- A ISO não foi compilada nem inicializada neste ambiente, pois a compilação requer internet e privilégios de montagem.

## Licenças e marcas

Os arquivos originais deste repositório estão sob GPL-3.0-or-later. O RecompLauncher é um projeto separado, distribuído sob GPLv3; preserve a licença e disponibilize o código-fonte correspondente ao redistribuir binários. RecompOS não é afiliado ao SteamOS, Valve ou aos autores do RecompLauncher. Revise nomes e marcas antes de uma publicação pública.
