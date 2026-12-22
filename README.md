# Laboratório NOC com Zabbix 8.0 LTS

Monitoramento centralizado de redes distribuídas (matriz e filiais) com **Zabbix Server**, **Zabbix Proxy** e acesso remoto seguro via **Tailscale**, mesmo atrás de CGNAT.

![Zabbix](https://img.shields.io/badge/Zabbix-8.0%20LTS-red) ![Debian](https://img.shields.io/badge/Debian-13-A81D33) ![VirtualBox](https://img.shields.io/badge/VirtualBox-7.0-183A61) ![Tailscale](https://img.shields.io/badge/Tailscale-VPN-blue)

**Autor:** Rafael Gusmão Alvanaz, estudante de Redes de Computadores
**Data:** dezembro de 2026

---

## Sumário

1. [Resumo](#1-resumo)
2. [Arquitetura](#2-arquitetura)
3. [Ambiente de virtualização](#3-ambiente-de-virtualização)
4. [Máquinas virtuais e endereços](#4-máquinas-virtuais-e-endereços)
5. [Software e versões](#5-software-e-versões)
6. [Acesso remoto contornando o CGNAT](#6-acesso-remoto-contornando-o-cgnat)
7. [Segurança aplicada](#7-segurança-aplicada)
8. [Zabbix Server](#8-zabbix-server)
9. [Zabbix Proxy (Filial SP)](#9-zabbix-proxy-filial-sp)
10. [Organização por filiais](#10-organização-por-filiais)
11. [Hosts monitorados](#11-hosts-monitorados)
12. [Usuários e controle de acesso](#12-usuários-e-controle-de-acesso)
13. [Testes e validação](#13-testes-e-validação)
14. [Problemas encontrados e soluções](#14-problemas-encontrados-e-soluções)
15. [Próximos passos](#15-próximos-passos)

---

## 1. Resumo

Este laboratório reproduz um NOC (Network Operations Center). Um servidor Zabbix 8.0 LTS roda em uma máquina virtual, atrás de CGNAT, e é publicado na internet pelo Tailscale. Cada filial é monitorada por um Zabbix Proxy, que coleta dados localmente (SNMP, ICMP e agentes) e os envia ao servidor por uma única conexão de saída. A equipe acessa o painel com usuários individuais e permissões por grupo de hosts.

**Objetivos de aprendizado:** instalação e configuração do Zabbix Server e Proxy, acesso remoto seguro com CGNAT, monitoramento por SNMP e agente, organização por filiais e controle de acesso da equipe.

## 2. Arquitetura

```mermaid
flowchart LR
    subgraph FSP["Filial SP"]
        D[Dispositivo SNMP<br/>10.0.0.194] --> P[Zabbix Proxy<br/>100.91.117.99]
    end
    P -- "Tailscale (VPN), porta 10051" --> S[Zabbix Server<br/>100.72.6.53]
    U[Equipe NOC] -- "HTTPS (Tailscale Funnel)" --> S
```

| Camada | Função |
|---|---|
| Dispositivos de rede | Respondem por SNMP ou agente |
| Zabbix Proxy (filial) | Coleta localmente e envia ao servidor em modo ativo |
| Tailscale (VPN) | Rede privada entre proxy e servidor, contorna o CGNAT |
| Zabbix Server | Armazena, processa, gera alertas e exibe o painel |
| Tailscale Funnel | Publica o painel web na internet com HTTPS |

## 3. Ambiente de virtualização

| Item | Valor |
|---|---|
| Computador host | ASUS Vivobook Go E1504FA |
| Sistema do host | Windows 11 |
| Memória RAM do host | 7,2 GB |
| Hipervisor | Oracle VirtualBox 7.0.26 |
| Rede das VMs | Modo bridge (placa Wi-Fi do host) |
| Faixa da rede local | 10.0.0.0/24 |

## 4. Máquinas virtuais e endereços

| VM | Função | Sistema | IP local | IP Tailscale |
|---|---|---|---|---|
| zabbix-server | Zabbix Server, painel web e banco | Debian 13 | rede local (bridge) | 100.72.6.53 |
| zabbix-proxy-filial | Zabbix Proxy da Filial SP | Debian 13 | rede local (bridge) | 100.91.117.99 |
| MikroTik-CHR-Lab | Dispositivo simulado (alvo SNMP) | Debian 13 | 10.0.0.194 | não usa |

> A VM MikroTik-CHR-Lab é um Debian 13 com o serviço `snmpd`, usado para simular um roteador de filial. Em um ambiente real, seria substituída por um roteador ou AP físico com SNMP habilitado.

O proxy usa banco SQLite e o servidor usa MySQL.

## 5. Software e versões

| Componente | Versão |
|---|---|
| Zabbix Server | 8.0 LTS (banco MySQL) |
| Zabbix Proxy | 8.0.0 (banco SQLite3) |
| Zabbix Agent 2 | 8.0 |
| Servidor web | Apache 2.4.72 |
| SNMP (alvo) | net-snmp 5.9.4 (snmpd) |
| VPN | Tailscale |
| Sistema operacional das VMs | Debian 13 (trixie) |

## 6. Acesso remoto contornando o CGNAT

**Problema:** o IP da WAN do roteador estava na faixa `100.64.0.0/10`, característica de CGNAT. Nesse caso o redirecionamento de portas no roteador não funciona.

**Solução:** Tailscale nas VMs do servidor e do proxy, formando uma rede privada entre elas, e Tailscale Funnel para publicar o painel web.

1. Criar conta no Tailscale e ativar MagicDNS e HTTPS Certificates no painel de administração.
2. Instalar e autenticar em cada VM:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
tailscale ip -4
```

3. Publicar o painel na internet:

```bash
sudo tailscale funnel --bg 80
tailscale funnel status
```

4. Redirecionar a raiz do site para o Zabbix no Apache:

```bash
echo 'RedirectMatch ^/$ /zabbix/' | sudo tee /etc/apache2/conf-available/zabbix-raiz.conf
sudo a2enconf zabbix-raiz
sudo mv /var/www/html/index.html /var/www/html/index.html.bak
sudo systemctl reload apache2
```

Com a página padrão em `/var/www/html/index.html`, o endereço raiz continuava mostrando a página do Apache. Depois de renomeá-la e recarregar o Apache, o teste `curl -I http://localhost/` passou a retornar `302` apontando para `/zabbix`.

## 7. Segurança aplicada

- Senha do usuário `Admin` padrão alterada.
- Usuário `guest` desativado (movido para o grupo Disabled).
- Acesso externo apenas por HTTPS, via Tailscale Funnel.
- Nenhuma porta aberta no roteador de casa.
- Um usuário por pessoa, sem contas compartilhadas, para rastreio no Audit log.

**Melhorias previstas:** PSK entre proxy e servidor (a criptografia está como "Nenhum", com o tráfego dentro da VPN), MFA para os usuários e domínio próprio com Cloudflare Tunnel.

## 8. Zabbix Server

| Campo | Valor |
|---|---|
| Versão | Zabbix 8.0 LTS |
| Banco de dados | MySQL |
| Servidor web | Apache 2.4 |
| Interface web | `/zabbix` |
| Idioma e fuso | Português (pt_BR), America/Sao_Paulo |
| Porta de entrada dos dados | 10051/TCP (acessível apenas pela rede Tailscale) |

```bash
sudo systemctl status zabbix-server apache2 mysql
zabbix_server --version
```

## 9. Zabbix Proxy (Filial SP)

O proxy opera em **modo ativo**: ele inicia a conexão com o servidor, então não é preciso abrir nenhuma porta na filial.

`/etc/zabbix/zabbix_proxy.conf`:

```ini
ProxyMode=0
Server=100.72.6.53
Hostname=zabbix-proxy-filial
DBName=/var/lib/zabbix/zabbix_proxy.db
```

| Campo | Valor |
|---|---|
| Versão | 8.0.0 |
| Banco | SQLite3 |
| Modo | Ativo (`ProxyMode=0`) |
| Servidor de destino | 100.72.6.53 (IP Tailscale do servidor) |
| Nome no painel | zabbix-proxy-filial |

```bash
sudo systemctl restart zabbix-proxy
sudo tail -n 20 /var/log/zabbix/zabbix_proxy.log
```

**Cadastro no painel:** *Administration → Proxies → Create proxy*, com nome `zabbix-proxy-filial` e modo Active. O proxy passou a aparecer como Online, versão 8.0.0, com último contato de poucos segundos.

## 10. Organização por filiais

| Recurso | Uso |
|---|---|
| Host group `Rede Matriz` | Equipamentos da matriz |
| Host group `Filial SP` | Equipamentos da filial de São Paulo |
| Tag `local` | Cidade ou filial (ex.: SP) |
| Tag `tipo` | Tipo do equipamento (ex.: roteador, AP) |

O host é sempre cadastrado no painel do servidor. No campo **Monitored by**, escolhe-se o proxy da filial, que passa a coletar os dados localmente.

## 11. Hosts monitorados

### 11.1 VM do proxy, por Zabbix Agent 2

`/etc/zabbix/zabbix_agent2.conf`:

```ini
Server=127.0.0.1
ServerActive=127.0.0.1
Hostname=zabbix-proxy-filial-vm
```

| Campo no Zabbix | Valor |
|---|---|
| Host name | zabbix-proxy-filial-vm |
| Template | Linux by Zabbix agent |
| Interface | Agent, 127.0.0.1, porta 10050 |
| Monitored by | Proxy: zabbix-proxy-filial |
| Resultado | ZBX verde, 65 itens e 22 triggers |

### 11.2 Dispositivo simulado, por SNMP

`/etc/snmp/snmpd.conf` na VM MikroTik-CHR-Lab:

```ini
agentAddress udp:161
rocommunity public 10.0.0.0/24
sysLocation Sala de Estudos VirtualBox
sysContact Administrador <admin@lab.local>
```

```bash
sudo apt install -y snmpd
sudo systemctl restart snmpd
sudo systemctl enable snmpd
```

Teste feito a partir da VM do proxy, para provar que ele alcança o alvo:

```bash
snmpwalk -v2c -c public 10.0.0.194 1.3.6.1.2.1.1.5.0
# iso.3.6.1.2.1.1.5.0 = STRING: "MikroTik-CHR-Lab"
```

| Campo no Zabbix | Valor |
|---|---|
| Host name | SP-Roteador-Lab |
| Template | Linux by SNMP |
| Host group | Filial SP |
| Interface | SNMP, 10.0.0.194, porta 161 |
| Versão SNMP | SNMPv2 |
| Community | `public` (apenas em laboratório) |
| Monitored by | Proxy: zabbix-proxy-filial |
| Tags | `local=SP`, `tipo=roteador` |
| Resultado | Interface SNMP verde (disponível) |

## 12. Usuários e controle de acesso

O modelo segue a cadeia: **host groups** → **user groups** (com permissão sobre eles) → **roles** (o que o usuário faz na interface) → **usuários**.

| Item | Configuração |
|---|---|
| Role | Operador NOC, tipo User, sem acesso à configuração e sem API |
| User group | Grupo da equipe, com aba Host permissions |
| Permissão de leitura | Read nos host groups (Rede Matriz, Filial SP) |
| Usuário | Um por pessoa, com grupo e role definidos |
| `guest` | Movido para o grupo Disabled |

> **Lição aprendida:** um usuário que não é Super admin só enxerga um host se o grupo de usuários tiver permissão sobre o host group onde o host está. Sem isso, a lista aparece vazia, e a falha só some ao conceder Super admin, o que não é recomendado.

## 13. Testes e validação

| Teste | Resultado |
|---|---|
| Painel acessado por 4G, fora da rede local | OK, com HTTPS |
| Ping do proxy ao servidor pelo Tailscale | 0% de perda |
| Proxy no painel | Ativo, Online, versão 8.0.0 |
| Host por agente via proxy | ZBX verde |
| Host por SNMP via proxy | SNMP verde |

## 14. Problemas encontrados e soluções

| Problema | Causa | Solução |
|---|---|---|
| Não dava para abrir portas no roteador | CGNAT da operadora (WAN em 100.64.x.x) | Tailscale e Tailscale Funnel |
| Endereço raiz mostrava a página padrão do Apache | Página padrão (`index.html`) ainda sendo servida na raiz | Renomear o `index.html`, recarregar o Apache e validar com `curl -I` (retorno 302) |
| Usuários sem ver os hosts | Faltava permissão do user group no host group | Adicionar Read em Host permissions |
| VM do proxy abortada (`VERR_UNRESOLVED_ERROR`, erro 1455) | Pouca RAM livre no host (cerca de 690 MB para uma VM de 4,1 GB) | Liberar memória no host (desligando VMs sem uso) e ajustar a RAM da VM do proxy |
| Comandos RouterOS não funcionavam | A VM simulada era Debian, não RouterOS | Usar `snmpd` para simular o alvo SNMP |

## 15. Próximos passos

- [ ] Ligar PSK entre proxy e servidor
- [ ] Ativar MFA para os usuários
- [ ] Monitorar um roteador ou AP físico com o template do fabricante
- [ ] Criar alertas por e-mail ou Telegram
- [ ] Registrar um domínio e usar Cloudflare Tunnel (`noc.seudominio.com/zabbix`)
- [ ] Montar um dashboard em modo quiosque para TV de NOC

---

> Documentação de um laboratório pessoal de estudos. Nenhuma senha ou chave é publicada neste repositório.
