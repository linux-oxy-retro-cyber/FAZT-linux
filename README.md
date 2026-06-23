# FAZT-linux

# FAZT Enterprise Linux Server v1.0 (X86_64) - Official Release

Temos o orgulho de anunciar o lançamento oficial do **FAZT Enterprise Linux Server v1.0**, um sistema operacional minimalista, modular e de alta performance baseado na arquitetura estável do Fedora Core, projetado especificamente para rodar de forma persistente e ultra-veloz diretamente na memória RAM (Pure RAM Boot).

O projeto nasceu da necessidade de um ambiente de servidor limpo, herdando a robustez dos binários modernos do ecossistema Red Hat, porém eliminando todo o overhead e dependências desnecessárias de discos rígidos tradicionais durante o runtime.

## 🚀 Funcionalidades Principais

* **Pure RAM Boot Architecture:** O sistema de arquivos inteiro é empacotado em uma imagem de inicialização customizada (`initrd.img`). O controle de boot é gerenciado por um inicializador nativo escrito e compilado em C (`/init`), garantindo montagem limpa dos sistemas virtuais (`/proc`, `/sys`, `/dev`) e tempos de boot quase instantâneos.
* **Kit de Desenvolvimento Embarcado:** Pronto para compilação em ambiente isolado, incluindo ferramentas essenciais como `make`, `tar`, `gzip`, `bzip2`, `xz` e `patch`.
* **Pronto para Infraestrutura:** Equipado com utilitários fundamentais de análise, monitoramento e gerenciamento de rede/processos (`ip`, `ss`, `ps`, `top`, `curl`).
* **Visual Identity & Dashboards:** Tela de boas-vindas corporativa estilizada no `/etc/profile` integrada nativamente com o utilitário de hardware `fastfetch` na inicialização do Shell.

## 💿 Como Testar (Emulação via QEMU)

Para rodar a ISO estável diretamente em ambiente emulado com aceleração de hardware, execute o comando abaixo no seu terminal Host:

```bash
qemu-system-x86_64 -m 2G -enable-kvm -cdrom fazt-server.iso -boot d
