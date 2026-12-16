# Arquitetura do laboratório

## Máquinas virtuais

- **Kali Linux 2026.3:** VM usada para acessar e testar os serviços do
  laboratório.
- **Metasploitable:** VM identificada como `msf` no VirtualBox.
- **DVWA v1.0.7:** aplicação web acessada pelo navegador da Kali.

## Rede

As capturas mostram as VMs conectadas à rede interna `lab-seguro`.

- Kali Linux: `192.168.100.20/24`.
- Metasploitable: `192.168.100.10/24`.

A conectividade entre as VMs foi verificada por ping. A evidência mostra
quatro pacotes enviados, quatro recebidos e nenhuma perda.

A configuração do VirtualBox também mostra uma interface NAT na Kali,
além da interface da rede interna.

## Evidências

As imagens do diretório `images/` registram as configurações das VMs,
a rede e as telas dos cenários estudados.
