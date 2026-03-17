# Stage3 Gentoo AMD64 systemd

Arquivo base do Gentoo Linux para instalação com systemd.

## Arquivos

| Arquivo | Descrição |
|---------|------------|
| `stage3-amd64-systemd-20260316T093103Z.tar.xz` | Sistema base do Gentoo (277MB) |
| `stage3-amd64-systemd-20260316T093103Z.tar.xz.asc` | Assinatura PGP |
| `stage3-amd64-systemd-20260316T093103Z.tar.xz.DIGESTS` | Hash SHA512 |

## Download do Stage3

⚠️ **Importante:** Devido ao limite de 100MB do GitHub, o arquivo `.tar.xz` principal não está incluso neste repositório.

**Opção 1 - GitHub Releases (Recomendado):**
1. Acesse a página do projeto no GitHub
2. Vá em **Releases** → **Create new release**
3. Faça upload do arquivo `stage3-amd64-systemd-20260316T093103Z.tar.xz`
4. Use o link do release no seu instalador

**Opção 2 - Download Direto:**
```bash
wget https://distfiles.gentoo.org/releases/amd64/autobuilds/20260316T093103Z/stage3-amd64-systemd-20260316T093103Z.tar.xz
```

## Como o Calamares Usa Este Arquivo

O Calamares usa o stage3 do Gentoo como **sistema base** para instalação. O processo funciona assim:

### 1. Extração
O Calamares extrai o conteúdo do `stage3.tar.xz` para o diretório de instalação (ex: `/mnt/gentoo`):

```bash
tar xpf stage3-amd64-systemd-20260316T093103Z.tar.xz -C /mnt/gentoo
```

### 2. Configuração Pós-Extrração
Após extrair, o Calamares deve:

- Copiar resolv.conf para DNS:
  ```bash
  cp -L /etc/resolv.conf /mnt/gentoo/etc/
  ```

- Montar sistemas de arquivos:
  ```bash
  mount --bind /proc /mnt/gentoo/proc
  mount --bind /dev /mnt/gentoo/dev
  mount --bind /sys /mnt/gentoo/sys
  ```

- Entar no chroot:
  ```bash
  chroot /mnt/gentoo /bin/bash
  ```

### 3. Instalação de Pacotes
Dentro do chroot, o Calamares pode:
- Configurar o locale
- Definir a senha de root
- Criar usuários
- Instalar kernel (escolhido pelo usuário)
- Configurar bootloader
- Instalar desktop/softwares adicionais

### 4. Configurações do Sistema
O Calamares também precisa configurar:
- `/etc/fstab` - pontos de montagem
- `/etc/conf.d/net` - rede
- `/boot/grub/grub.cfg` - bootloader

## Verificação de Integridade

Para verificar se o download está correto:

```bash
# Verificar assinatura PGP (opcional)
gpg --verify stage3-amd64-systemd-20260316T093103Z.tar.xz.asc

# Verificar hash SHA512
grep SHA512 stage3-amd64-systemd-20260316T093103Z.tar.xz.DIGESTS | sha512sum -c -
```

## Fonte Original

https://distfiles.gentoo.org/releases/amd64/autobuilds/

## Licença

Gentoo Linux é distribuído sob a licença GPLv2. Veja o arquivo LICENSE para mais detalhes.
