# Metodologia

## Preparação do ambiente

1. Iniciei as VMs Kali Linux e Metasploitable no VirtualBox.
2. Configurei a rede interna com o nome `lab-seguro`.
3. Verifiquei os endereços das VMs e a conectividade entre elas.
4. Acessei o DVWA pelo navegador da Kali.
5. Registrei as etapas e os resultados em capturas de tela.

## Cenários realizados

### DVWA

A página de login foi acessada pelo navegador. A primeira captura mostra
uma tentativa manual com o resultado “Login failed”. Uma captura posterior
mostra a sessão autenticada no DVWA e resultados positivos na execução
documentada.

### FTP

O serviço FTP da VM de laboratório foi acessado. A captura mostra uma
autenticação bem-sucedida e acesso ao serviço.

### SMB

Foram observadas informações de contas e compartilhamentos do serviço SMB.
Uma captura mostra um resultado positivo de autenticação. Outra tentativa
separada, feita com um cliente SMB, apresentou falha de logon.

## Registro das evidências

As capturas de tela documentam a configuração e os resultados observados
durante os exercícios. Os resultados de cada cenário estão descritos em
`resultados.md`.
