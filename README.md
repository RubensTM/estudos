# Diário de estudos

Anotações curtas do que eu aprendo e resolvo no dia a dia: infraestrutura, monitoramento,
Linux, segurança e desenvolvimento. Uma entrada por dia, em `ANO/MÊS/ANO-MÊS-DIA.md`.

Cada entrada tem:
- **O que fiz / aprendi**: 2 a 5 pontos curtos.
- **Comando ou trecho do dia**: algo que dá para copiar e usar.
- **Para lembrar**: a lição em uma frase.

Nada aqui tem dado de empresa, senha, IP interno ou nome de cliente.

## Entradas
- [01/01/2027](2027/01/2027-01-01.md): exercício proposto — portas expostas: `ss -tulpn` por dentro versus `nmap` por fora, serviço movido para `127.0.0.1` e varredura só com autorização
- [31/12/2026](2026/12/2026-12-31.md): exercício proposto — sincronização de hora: `timedatectl`, `chronyc sources`/`tracking`, relógio atrasado de propósito e check de offset com OK/ALERTA/CRÍTICO
- [30/12/2026](2026/12/2026-12-30.md): exercício proposto — firewall com `nftables`: política `drop` na entrada, SSH liberado, contadores e desfazer agendado para não se trancar fora
- [29/12/2026](2026/12/2026-12-29.md): exercício proposto — reinício automático no systemd: `Restart=on-failure`, limite de tentativas, `NRestarts` e check de unidades com falha
- [28/12/2026](2026/12/2026-12-28.md): exercício proposto — load average: `uptime` versus `nproc`, CPU ou espera de disco no `vmstat` e check com OK/ALERTA/CRÍTICO
- [27/12/2026](2026/12/2026-12-27.md): exercício proposto — chaves SSH ed25519: `ssh-keygen`, `ssh-copy-id`, permissões, apelido no `~/.ssh/config` e login por senha desligado com segurança
- [26/12/2026](2026/12/2026-12-26.md): exercício proposto — `sudo` com privilégio mínimo: `sudo -l`, regra em `sudoers.d` via `visudo`, validação com `visudo -c` e uso do `sudo` no journal
- [25/12/2026](2026/12/2026-12-25.md): exercício proposto — arquivos abertos com `lsof`: quem usa uma porta, o que um processo tem aberto e arquivo apagado que ainda ocupa disco (`+L1`)
- [24/12/2026](2026/12/2026-12-24.md): exercício proposto — captura de pacotes com `tcpdump`: DNS ao vivo, handshake TCP e gravação/releitura de `.pcap` com filtros
- [23/12/2026](2026/12/2026-12-23.md): exercício proposto — `fail2ban` para SSH: `jail.local`, `ignoreip`, teste do filtro com `fail2ban-regex` e desbanimento
- [22/12/2026](2026/12/2026-12-22.md): exercício proposto — latência e perda com `ping`, `traceroute` e `mtr`: como achar (e não se enganar com) o salto problemático
- [21/12/2026](2026/12/2026-12-21.md): exercício proposto — firewall com `ufw`: política padrão, SSH liberado antes de ativar e só as portas necessárias
- [20/12/2026](2026/12/2026-12-20.md): exercício proposto — cabeçalhos de segurança HTTP com `curl -sI` e script que aponta os que faltam
- [19/12/2026](2026/12/2026-12-19.md): exercício proposto — rotação de logs com `logrotate`: simulação com `-d`, rodada forçada e compactação
- [18/12/2026](2026/12/2026-12-18.md): exercício proposto — check de disco com códigos de saída de monitoramento (OK, ALERTA, CRÍTICO, DESCONHECIDO)
- [17/12/2026](2026/12/2026-12-17.md): exercício proposto — backup com `tar`, conferência com SHA-256 e teste de restauração
- [16/12/2026](2026/12/2026-12-16.md): exercício proposto — diagnóstico de "sem internet" por etapas: placa, gateway, saída e DNS
- [15/12/2026](2026/12/2026-12-15.md): exercício proposto — permissões de arquivos, programas com SUID e arquivos graváveis por todos em `/etc`
- [14/12/2026](2026/12/2026-12-14.md): exercício proposto — timers do systemd, cron e conferência da última execução no journal
- [13/12/2026](2026/12/2026-12-13.md): exercício proposto — memória com `free` e `vmstat`, processos que mais consomem e OOM killer
- [12/12/2026](2026/12/2026-12-12.md): exercício proposto — uso de disco e inodes, maiores diretórios e limpeza do journal
- [11/12/2026](2026/12/2026-12-11.md): exercício proposto — falhas de login SSH no journal e configuração efetiva do `sshd`
- [10/12/2026](2026/12/2026-12-10.md): exercício proposto — DNS com `dig`, tempos de requisição com `curl` e validade de certificado TLS
- [09/12/2026](2026/12/2026-12-09.md): exercício proposto — portas em escuta com `ss`, serviços e logs com systemd
- [08/12/2026](2026/12/2026-12-08.md): GitHub organizado, ponte Kuma + IA, ordem de pintura do CSS
