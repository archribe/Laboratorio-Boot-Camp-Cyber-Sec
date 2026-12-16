# Auditoria prática em laboratório: Kali Linux, Metasploitable 2 e DVWA

## Objetivo

Documentar um exercício prático de cibersegurança realizado em máquinas
virtuais locais. O trabalho estudou autenticação em FTP, DVWA e SMB, além
da configuração de um laboratório de rede interna.

## Ambiente

- VirtualBox: Oracle VirtualBox.
- VM de auditoria: Kali Linux 2026.3.
- VM de laboratório: Metasploitable, identificada como `msf` no VirtualBox.
- Aplicação web: DVWA v1.0.7.
- Rede interna: `lab-seguro`.
- Endereço observado da Kali na rede interna: `192.168.100.20`.
- Endereço observado da VM de laboratório: `192.168.100.10`.

## Resumo do trabalho

As VMs foram iniciadas no VirtualBox e a conectividade entre elas foi
verificada. O DVWA foi acessado pelo navegador da Kali. Foram estudados os
cenários de autenticação em DVWA, FTP e SMB.

Os resultados observados foram:
- O primeiro login manual no DVWA falhou.
- Em uma etapa posterior, foi possível entrar no DVWA; a captura também
  mostra resultados positivos na execução documentada.
- No cenário FTP, a captura mostra uma autenticação bem-sucedida.
- No cenário SMB, foram observadas informações de contas e compartilhamentos,
  além de um resultado positivo de autenticação. Uma tentativa separada
  apresentou falha de logon.

## Estrutura do repositório

- `docs/arquitetura.md`: VMs e configuração de rede.
- `docs/metodologia.md`: preparação e cenários realizados.
- `docs/resultados.md`: resultados observados.
- `docs/mitigacoes.md`: medidas defensivas relacionadas aos cenários.
- `images/`: capturas de tela do laboratório e dos resultados.

## Evidências

As capturas documentam a configuração e os resultados dos testes realizados
no laboratório.
