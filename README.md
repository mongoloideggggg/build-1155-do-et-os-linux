# 1155 do ET OS

Linux super leve com interface XFCE, feito para rodar em PCs antigos com **1 GB de RAM** e em **pendrives de 4 GB ou mais**.

> **O sistema foi criado pelo Claude (Anthropic).**
> **O 1155 do ET OS foi feito para o canal 1155 do ET e para a comunidade pcista.**

---

## O que é

O 1155 do ET OS é um Debian 12 (bookworm) de **32 bits (i386)** com desktop XFCE enxuto, pensado para máquinas da época do Pentium 4 e qualquer PC x86 com BIOS/MBR. As imagens são geradas automaticamente pelo GitHub Actions e publicadas na aba **Releases**.

**Características**
- Base: Debian 12 i386, kernel `686` (roda em x86 de 32 ou 64 bits)
- Desktop: XFCE + LightDM com login automático
- **Menu de boot (GRUB) e tela de boot personalizados** com a arte do 1155 do ET
- Boot por **BIOS/MBR**, sem precisar de UEFI
- Economia de RAM e de pendrive: zram, `/tmp` em RAM, `noatime` e journal volátil
- Português do Brasil, teclado `br`, fuso de São Paulo
- Wi-Fi: firmware Intel, Realtek e Atheros incluídos
- **Instalador para HD ou SSD** na versão live (modo texto, leve)
- `neofetch` personalizado com a foto e o nome do sistema
- Wallpaper do 1155 do ET
- Navegador: Firefox ESR

## Requisitos

| | Mínimo |
|---|---|
| Memória RAM | 1 GB |
| Pendrive (versão instalada, `.img.xz`) | **4 GB ou mais** |
| Pendrive (versão live, `.iso`) | 1 GB ou mais |
| Processador | x86 (Pentium 4 ou mais novo), 32 ou 64 bits |
| Boot | BIOS/MBR (UEFI com modo legado/CSM também serve) |

> A versão instalada usa cerca de 3,5 GB, por isso cabe em um pendrive de 4 GB. Em pendrives maiores ela também funciona, mas o espaço que sobra não é aproveitado automaticamente.

## Como baixar

Não precisa compilar nada. As imagens prontas ficam na aba **Releases** deste repositório (coluna da direita na página principal):

1. Abra a aba **Releases** e escolha a versão mais recente.
2. Baixe o arquivo que você quer:
   - **`1155-do-et-os-i386.img.xz`**: sistema **instalado no pendrive** (4 GB ou mais). Suas configurações ficam salvas.
   - **`1155-do-et-os-i386.iso`**: versão **live**, para testar sem instalar nada. Funciona com o **Ventoy** e em máquinas virtuais.
3. Se quiser, baixe também o `.sha256` para conferir se o download veio inteiro.

> As versões são pré-lançamentos de teste. Se algo não funcionar no seu PC, conta nos comentários ou nas issues.

## Como gravar no pendrive

**Versão instalada (`.img.xz`)** — grava o pendrive inteiro (**todos os dados dele serão apagados**):

- **balenaEtcher:** abre o `.img.xz` direto, sem descompactar.
- **Rufus:** descompacte antes com o 7-Zip e grave o `.img` em modo **MBR / BIOS**.
- **Linux:** `xzcat 1155-do-et-os-i386.img.xz | sudo dd of=/dev/sdX bs=4M status=progress conv=fsync` (troque `/dev/sdX` pelo seu pendrive).

**Versão live (`.iso`):**

- **Ventoy:** copie a `.iso` para o pendrive com Ventoy e escolha no menu ao iniciar.
- **balenaEtcher ou Rufus:** grave a `.iso` no pendrive (modo imagem ISO).

Depois, na BIOS do PC, coloque o pendrive para iniciar primeiro (modo USB-HDD).

## Instalar no HD ou SSD

A versão live (`.iso`) traz um instalador. Ele instala o sistema em um **disco inteiro**:

1. Inicie o PC pela ISO (pelo Ventoy ou por um pendrive gravado com ela).
2. Na área de trabalho, abra o ícone **"Instalar 1155 do ET OS"**.
3. Escolha o disco, confirme digitando `APAGAR`, informe o nome do computador e a senha.
4. Espere a cópia terminar, remova o pendrive/ISO e reinicie.

**Importante**
- **Todo o conteúdo do disco escolhido é apagado** (inclusive Windows ou outro Linux). Não há instalação ao lado de outro sistema (dual boot).
- O disco precisa ter **4 GB ou mais** e **no máximo 2 TB**. O boot é BIOS/MBR.
- A senha escolhida vale para o usuário `user` e para o `root`.
- O instalador é uma versão de teste: faça backup antes de usar num PC com dados importantes.

## Usuários e senhas padrão

| Usuário | Senha |
|---------|-------|
| `user`  | `user` |
| `root`  | `root` |

**Troque as senhas depois do primeiro boot** (`passwd`).

## Dicas

- Se a tela ficar preta ou estranha, escolha a opção **"video seguro / nomodeset"** no menu de boot.
- Para ver o uso de memória: `free -h`.
- Com pouca RAM, evite muitas abas no navegador.
- A versão live não guarda suas alterações depois de desligar.

## Compilar você mesmo (opcional)

Só precisa disso se quiser modificar o sistema. As imagens são geradas pelo GitHub Actions:

1. Faça um fork ou clone deste repositório.
2. Confira que existem estes arquivos:
   ```
   .github/workflows/main.yml
   assets/foto.jpg
   assets/neofetch.conf
   assets/wallpaper.jpg
   assets/boot.png
   assets/grub.png
   ```
3. Abra a aba **Actions**, escolha **build-1155-do-et-os** e clique em **Run workflow**.
4. Ao terminar, a imagem e a ISO são publicadas na aba **Releases** do seu repositório.

## Estrutura do repositório

```
.github/workflows/main.yml   # workflow que gera a imagem e a ISO
assets/foto.jpg              # foto exibida no neofetch
assets/neofetch.conf         # configuração do neofetch
assets/wallpaper.jpg         # papel de parede
assets/boot.png              # tela de boot (Plymouth), 1024x768
assets/grub.png              # fundo do menu GRUB, 1024x768
```

## Planos futuros

- Versão com **LXQt**
- Instalação lado a lado com outros sistemas (dual boot)
- Versões **armv7** e **arm64**
- Mais personalização visual (tema do XFCE, tela de login)

## Créditos

- Sistema e scripts de build criados pelo **Claude**, da Anthropic.
- Feito para o canal **1155 do ET** e para a **comunidade pcista**.
- Baseado no [Debian](https://www.debian.org/) e no [XFCE](https://www.xfce.org/). Cada pacote segue a sua própria licença.
