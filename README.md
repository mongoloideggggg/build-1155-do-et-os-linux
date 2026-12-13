# 1155 do ET OS

Linux super leve com interface XFCE, feito para rodar em PCs antigos, com apenas **1 GB de RAM**, a partir de um **pendrive de 4 GB**.

> **O sistema foi criado pelo Claude (Anthropic).**
> **O 1155 do ET OS foi feito para o canal 1155 do ET e para a comunidade pcista.**

---

## O que é

O 1155 do ET OS é um Debian 12 (bookworm) de **32 bits (i386)** com desktop XFCE enxuto, pensado para máquinas da época do Pentium 4 e qualquer PC x86 com BIOS/MBR. A imagem é gerada automaticamente pelo GitHub Actions.

**Características**
- Base: Debian 12 i386, kernel `686` (roda em Pentium 4 e em qualquer x86 de 32 ou 64 bits)
- Desktop: XFCE + LightDM com login automático
- Boot: **BIOS/MBR** (GRUB), sem precisar de UEFI
- Economia de RAM e de pendrive: zram, `/tmp` em RAM, `noatime` e journal volátil
- Idioma e teclado em português do Brasil, fuso de São Paulo
- Wi-Fi: firmware Intel, Realtek e Atheros incluídos
- `neofetch` personalizado com a foto e o nome do sistema
- Wallpaper do 1155 do ET no desktop
- Navegador: Firefox ESR

## Como baixar

Não precisa compilar nada. A imagem pronta fica na aba **Releases** deste repositório (coluna da direita na página principal):

1. Abra a aba **Releases** e escolha a versão mais recente.
2. Baixe o arquivo `1155-do-et-os-i386.img.xz`.
3. Se quiser, baixe também o `.sha256` para conferir se o download veio inteiro.

> As versões são pré-lançamentos de teste. Se algo não funcionar no seu PC, conta lá nos comentários ou nas issues.

## Como gravar no pendrive

A imagem tem 3,5 GB descompactada e **grava o pendrive inteiro** (todos os dados do pendrive serão apagados).

- **balenaEtcher:** abre o `.img.xz` direto, sem descompactar.
- **Rufus:** descompacte antes com o 7-Zip e grave o `.img` em modo **MBR / BIOS**.
- **Linux:** `xzcat 1155-do-et-os-i386.img.xz | sudo dd of=/dev/sdX bs=4M status=progress conv=fsync` (troque `/dev/sdX` pelo seu pendrive).

Depois, na BIOS do PC, coloque o pendrive para iniciar primeiro (modo USB-HDD).

> A imagem é um sistema instalado no pendrive, não uma ISO live. Ela **não funciona no Ventoy** diretamente.

## Compilar você mesmo (opcional)

Só precisa disso se quiser modificar o sistema. As imagens são geradas automaticamente pelo GitHub Actions:

1. Faça um fork ou clone deste repositório.
2. Confira que existem estes arquivos:
   ```
   .github/workflows/main.yml
   assets/foto.jpg
   assets/neofetch.conf
   assets/wallpaper.jpg
   ```
3. Abra a aba **Actions**, escolha **build-1155-do-et-os** e clique em **Run workflow**.
4. Ao terminar, a imagem é publicada na aba **Releases** do seu repositório (e uma cópia fica como artefato da execução).

## Usuários e senhas padrão

| Usuário | Senha |
|---------|-------|
| `user`  | `user` |
| `root`  | `root` |

**Troque as senhas depois do primeiro boot** (`passwd`).

## Dicas

- Se a tela ficar preta ou estranha, use a opção **"1155 do ET OS (video seguro / nomodeset)"** no menu do GRUB.
- Para ver o uso de memória: `free -h`.
- Com pouca RAM, evite muitas abas no navegador.

## Estrutura do repositório

```
.github/workflows/main.yml   # workflow que gera a imagem
assets/foto.jpg              # foto exibida no neofetch
assets/neofetch.conf         # configuração do neofetch
assets/wallpaper.jpg         # papel de parede
```

## Planos futuros

- Versões **armv7** e **arm64**
- ISO live para testar em VM ou no Ventoy
- Mais personalização visual (tela de boot, tema)

## Créditos

- Sistema e scripts de build criados pelo **Claude**, da Anthropic.
- Feito para o canal **1155 do ET** e para a **comunidade pcista**.
- Baseado no [Debian](https://www.debian.org/) e no [XFCE](https://www.xfce.org/). Cada pacote segue a sua própria licença.
