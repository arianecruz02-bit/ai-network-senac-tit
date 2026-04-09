# 📄 Documentação Técnica de Servidor — ctlinux01

> **Padrão:** Auditoria e Gestão de Ativos — Ubuntu Server 24.04 LTS com Docker-CE  
> **Data de Coleta:** 08/04/2026  
> **Responsável pela Coleta:** senac  

---

## 1. 🖥️ Informações Gerais do Servidor

| Categoria | Descrição | Configuração |
|-----------|-----------|--------------|
| 🖥️ Geral | Nome do Servidor (Hostname) | `ctlinux01` |
| 🖥️ Geral | Sistema Operacional | Ubuntu 24.04.4 LTS (Noble Numbat) |
| 🖥️ Geral | Kernel | Linux 6.8.0-106-generic |
| 🖥️ Geral | Arquitetura | x86-64 (64 bits) |
| 🖥️ Geral | Tipo de Ambiente | Máquina Virtual (VM) |
| 🖥️ Geral | Plataforma de Virtualização | VirtualBox — innotek GmbH |
| 🖥️ Geral | Fabricante do Hardware Virtual | innotek GmbH — Modelo VirtualBox |
| 🖥️ Geral | Versão do Firmware | VirtualBox (2006-12-01) |
| 🖥️ Geral | Machine ID | `05c2865e767d44c4870777b482ba0652` |
| 🖥️ Geral | Boot ID (sessão atual) | `dc90d7ccf463476787419349effa46bf` |
| 🕐 Geral | Tempo em Funcionamento (Uptime) | ~1 hora e 13 minutos |
| 👤 Geral | Usuários Conectados no Momento | 3 usuários |
| 📊 Geral | Carga do Sistema (Load Average) | 0.00 / 0.00 / 0.00 (ocioso) |

### 💬 Explicação para Gestores

> Este servidor é uma **máquina virtual** rodando dentro do VirtualBox — ou seja, não é um equipamento físico dedicado, mas um servidor "emulado" dentro de outro computador. Ele utiliza o sistema operacional Ubuntu, versão estável de 2024. No momento da coleta, o servidor estava praticamente sem nenhuma atividade de processamento, com 3 pessoas conectadas. O sistema estava ligado há pouco mais de 1 hora.

---

## 2. ⚙️ Informações de Hardware do Servidor

| Categoria | Descrição | Configuração |
|-----------|-----------|--------------|
| 💾 Hardware | Memória RAM Total | 3,9 GB |
| 💾 Hardware | Memória RAM em Uso | 517 MB |
| 💾 Hardware | Memória RAM Disponível | ~3,4 GB |
| 💾 Hardware | Memória Swap Total | 3,9 GB |
| 💾 Hardware | Memória Swap em Uso | 0 MB (não utilizada) |
| 🖴 Hardware | Disco Principal (sda) | 50 GB — SSD/Virtual |
| 🖴 Hardware | Partição de Boot (/boot) | 2 GB — 198 MB usados (11%) |
| 🖴 Hardware | Partição Principal (/) via LVM | 47 GB — 8,5 GB usados (19%) |
| 🖴 Hardware | Espaço Livre no Disco Principal | 37 GB disponíveis |
| 📀 Hardware | Drive Óptico (sr0) | 1024 MB — ROM (presente, sem mídia) |
| 🔧 Hardware | Gerenciamento de Disco | LVM (ubuntu-vg / ubuntu-lv) |

### 💬 Explicação para Gestores

> O servidor possui **4 GB de memória RAM** e está utilizando apenas 13% dela — isso indica que a carga atual é muito baixa e há bastante margem para crescimento. O **disco principal tem 50 GB**, dos quais apenas 19% estão ocupados, sobrando aproximadamente **37 GB livres** para novos dados e aplicações. O sistema não está utilizando memória de emergência (Swap), o que é um bom sinal de saúde.

---

## 3. 🌐 Informações de Rede do Servidor

| Categoria | Descrição | Configuração |
|-----------|-----------|--------------|
| 🌐 Rede | Interface Principal | `enp0s3` |
| 🌐 Rede | Endereço IPv4 | `10.24.82.245/24` |
| 🌐 Rede | Endereço de Broadcast | `10.24.82.255` |
| 🌐 Rede | Endereço MAC (enp0s3) | `08:00:27:8d:8d:da` |
| 🌐 Rede | Gateway Padrão | `10.24.82.1` |
| 🌐 Rede | Endereço IPv6 (link-local) | `fe80::a00:27ff:fe8d:8dda/64` |
| 🔁 Rede | Interface Loopback (lo) | `127.0.0.1/8` |
| 🐋 Rede | Interface Docker Bridge | `docker0` — `172.17.0.1/16` |
| 🐋 Rede | Interface Virtual Container | `vethcf6b4b1` (container ativo) |
| 🔍 Rede | Servidores DNS Configurados | `8.8.8.8` e `8.8.4.4` (Google DNS) |
| 🔒 Rede | DNSSEC | Não suportado / Desabilitado |
| 🔒 Rede | DNS-over-TLS | Desabilitado |
| 🔒 Rede | LLMNR / mDNS | Desabilitados |

### 💬 Explicação para Gestores

> O servidor está conectado à rede interna da organização com o endereço IP `10.24.82.245`. Para acessar a internet e resolver nomes de sites (como "google.com"), ele utiliza os servidores DNS públicos do Google. Além da rede normal, há uma rede interna exclusiva para os containers Docker (`172.17.0.0`), que é separada da rede corporativa por segurança. No momento da coleta, havia **um container ativo** em comunicação com esta rede.

---

## 4. ⚙️ Informações de Serviços e Processos

### 4.1 Serviços em Execução

| Categoria | Descrição | Configuração |
|-----------|-----------|--------------|
| 🔧 Serviço | Docker Engine | `docker.service` — Ativo ✅ |
| 🔧 Serviço | Container Runtime | `containerd.service` — Ativo ✅ |
| 🔧 Serviço | Portainer (Gestão Docker) | `portainer.service` — Ativo ✅ |
| 🔧 Serviço | Servidor SSH | `ssh.service` (OpenSSH) — Ativo ✅ |
| 🔧 Serviço | Agendador de Tarefas | `cron.service` — Ativo ✅ |
| 🔧 Serviço | Registro de Logs | `rsyslog.service` — Ativo ✅ |
| 🔧 Serviço | Journald (Logs do Sistema) | `systemd-journald.service` — Ativo ✅ |
| 🔧 Serviço | Gerenciamento de Rede | `systemd-networkd.service` — Ativo ✅ |
| 🔧 Serviço | Resolução de DNS | `systemd-resolved.service` — Ativo ✅ |
| 🔧 Serviço | Gerenciamento de Sessões | `systemd-logind.service` — Ativo ✅ |
| 🔧 Serviço | Multipathd (I/O de Discos) | `multipathd.service` — Ativo ✅ |
| 🔧 Serviço | ModemManager | `ModemManager.service` — Ativo ✅ |
| 🔧 Serviço | Polkit (Autorização) | `polkit.service` — Ativo ✅ |
| 🔧 Serviço | Terminal Virtual | `getty@tty1.service` — Ativo ✅ |
| 🔧 Serviço | D-Bus (Comunicação entre Processos) | `dbus.service` — Ativo ✅ |

### 4.2 Portas de Rede Abertas (Listening)

| Categoria | Descrição | Porta / Endereço |
|-----------|-----------|-----------------|
| 🔌 Porta | Acesso Remoto SSH | `0.0.0.0:22` e `[::]:22` |
| 🔌 Porta | Portainer — Interface Web Docker | `0.0.0.0:9000` e `[::]:9000` |
| 🔌 Porta | DNS Local (systemd-resolved) | `127.0.0.53:53` e `127.0.0.54:53` |

### 💬 Explicação para Gestores

> Este servidor está configurado principalmente como **host de containers Docker**, gerenciado visualmente pela ferramenta **Portainer**, acessível pelo navegador na porta `9000`. O acesso remoto via **SSH** (porta `22`) está habilitado, permitindo que administradores se conectem de forma segura ao servidor. Todos os serviços essenciais de sistema, rede, logs e agendamento estão ativos e funcionando normalmente. Há **um container Docker em execução** no momento da coleta.

---

## 5. 🔄 Informações de Software e Atualizações

| Categoria | Descrição | Configuração |
|-----------|-----------|--------------|
| 🔄 Atualização | Total de Pacotes com Atualização Disponível | **56 pacotes** |
| 🔐 Atualização | OpenSSL (Segurança) | `3.0.13-0ubuntu3.7` → `3.0.13-0ubuntu3.9` ⚠️ |
| 🔐 Atualização | libssl3 (Segurança) | Atualização de segurança disponível ⚠️ |
| 🐋 Atualização | Docker CE (Motor Principal) | `29.2.1` → `29.4.0` |
| 🐋 Atualização | Docker CLI | `29.2.1` → `29.4.0` |
| 🐋 Atualização | Docker Compose Plugin | `5.1.0` → `5.1.1` |
| 🐋 Atualização | Docker Buildx Plugin | `0.31.1` → `0.33.0` |
| 🐋 Atualização | containerd.io | `2.2.1` → `2.2.2` |
| 🐋 Atualização | Docker CE Rootless Extras | `29.2.1` → `29.4.0` |
| 🐧 Atualização | Kernel Linux | `6.8.0-106` → `6.8.0-107` |
| 🐧 Atualização | linux-image-generic | Atualização disponível |
| 🐧 Atualização | linux-headers-generic | Atualização disponível |
| 🔧 Atualização | systemd (e componentes) | `255.4-1ubuntu8.12` → `255.4-1ubuntu8.15` |
| 🔧 Atualização | systemd-resolved | Atualização disponível |
| 🔧 Atualização | udev | Atualização disponível |
| 🔧 Atualização | coreutils | `9.4-3ubuntu6.1` → `9.4-3ubuntu6.2` |
| 🔧 Atualização | nftables / libnftables1 | `1.0.9-1build1` → `1.0.9-1ubuntu0.1` |
| 🔧 Atualização | netplan.io e componentes | `1.1.2-8ubuntu1~24.04.1` → `1.1.2-8ubuntu1~24.04.2` |
| 🔧 Atualização | openssl / python3-openssl | Atualização de segurança disponível ⚠️ |
| 🔧 Atualização | tzdata (Fuso Horário) | `2025b` → `2026a` |
| 🔧 Atualização | bind9 (DNS Utils) | Atualização de segurança disponível ⚠️ |

### 💬 Explicação para Gestores

> Existem **56 pacotes** aguardando atualização neste servidor, incluindo atualizações **críticas de segurança** para o OpenSSL — biblioteca responsável por criptografar comunicações — e para o próprio Docker. **Recomenda-se fortemente que essas atualizações sejam aplicadas em uma janela de manutenção programada**, pois falhas de segurança não corrigidas podem expor o servidor a riscos. A atualização do Kernel também está disponível e exigirá uma reinicialização do servidor após a aplicação.

---

## ⚠️ Recomendações Finais

| Prioridade | Ação Recomendada |
|-----------|-----------------|
| 🔴 Alta | Aplicar atualizações de segurança (OpenSSL, bind9, libssl3) |
| 🔴 Alta | Atualizar o Docker CE para a versão `29.4.0` |
| 🟡 Média | Atualizar o Kernel Linux (`6.8.0-107`) e reinicializar o servidor |
| 🟡 Média | Atualizar systemd e demais componentes do sistema |
| 🟢 Baixa | Atualizar coreutils, tzdata, netplan e demais pacotes restantes |

---

*Documento gerado automaticamente com base em coleta manual de dados — Ubuntu Server 24.04.4 LTS — ctlinux01*
