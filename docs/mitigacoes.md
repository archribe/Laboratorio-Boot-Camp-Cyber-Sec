# Medidas defensivas

## Controles gerais de autenticação

- Utilizar senhas únicas e robustas.
- Habilitar autenticação multifator quando disponível.
- Limitar tentativas de autenticação e aplicar atrasos progressivos.
- Monitorar falhas repetidas e padrões incomuns de autenticação.
- Restringir o acesso aos serviços às redes e máquinas que precisam deles.

## FTP

- Desativar o serviço quando não for necessário.
- Quando houver necessidade de transferência de arquivos, utilizar uma
  alternativa protegida, como SFTP ou FTPS.
- Restringir o acesso ao serviço e monitorar falhas de autenticação.

## Aplicações web

- Aplicar limites de tentativas e atrasos progressivos.
- Usar mensagens de erro que não revelem se a conta existe.
- Registrar eventos de autenticação e alertar sobre padrões incomuns.
- Habilitar autenticação multifator quando possível.

## SMB

- Desativar SMBv1.
- Restringir o acesso SMB às redes necessárias.
- Revisar contas e permissões dos compartilhamentos.
- Monitorar falhas repetidas de autenticação e manter o serviço atualizado.
