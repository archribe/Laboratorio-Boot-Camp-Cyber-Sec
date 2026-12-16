# Resultados

## Conectividade entre as VMs

- A comunicação entre a Kali e a VM de laboratório foi verificada por ping.
- A captura mostra quatro pacotes enviados, quatro recebidos e nenhuma perda.
- Endereços observados: Kali `192.168.100.20`; VM de laboratório
  `192.168.100.10`.

## DVWA

- Versão mostrada na aplicação: v1.0.7.
- A primeira tentativa manual de login exibiu “Login failed”.
- Em uma etapa posterior, a captura mostra a sessão autenticada no DVWA.
- A captura da execução posterior mostra resultados positivos.

## FTP

- A captura mostra uma conexão ao serviço FTP da VM de laboratório.
- O resultado apresentado na captura é uma autenticação bem-sucedida e
  acesso ao serviço.

## SMB

- As capturas mostram informações relacionadas a contas e compartilhamentos
  SMB.
- Uma captura apresenta resultado positivo de autenticação.
- Uma tentativa separada com cliente SMB apresenta falha de logon.

## Síntese

Os resultados variaram entre os cenários e as etapas: houve falha de login
manual no DVWA, seguida por acesso autenticado em etapa posterior; o cenário
FTP mostra autenticação bem-sucedida; e o cenário SMB registra tanto um
resultado positivo quanto uma falha em uma tentativa separada.
