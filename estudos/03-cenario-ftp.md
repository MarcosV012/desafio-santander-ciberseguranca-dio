# 03 – Cenário de estudo: autenticação FTP

## Objetivo

Compreender por que serviços FTP com autenticação fraca ou sem proteção adequada podem representar risco para a confidencialidade e integridade dos arquivos.

## Como o risco aparece

Se um serviço FTP aceita senhas previsíveis e não possui controles contra tentativas repetidas, uma conta pode ficar exposta a tentativas automatizadas. Caso uma credencial seja comprometida, o acesso pode permitir leitura, envio, alteração ou exclusão de arquivos, dependendo das permissões concedidas.

O FTP tradicional também não oferece criptografia de transporte por padrão. Isso pode expor credenciais e conteúdo a quem consiga observar o tráfego da rede.

## Fluxo de uma auditoria autorizada

1. Definir por escrito o escopo e obter autorização.
2. Identificar o serviço no laboratório isolado.
3. Verificar a configuração de autenticação e as políticas de senha.
4. Avaliar, em condições controladas, se há limitação de tentativas e registro de eventos.
5. Verificar permissões da conta e se o transporte está protegido.
6. Registrar achados, impacto e recomendações.

## Exemplo conceitual

Uma avaliação poderia verificar se uma conta de laboratório com senha deliberadamente fraca é protegida por controles de bloqueio e monitoramento. Este repositório não executou esse teste e não afirma que uma conta foi acessada.

## Recomendações

- Preferir SFTP ou FTPS em vez de FTP sem criptografia.
- Desabilitar acesso anônimo quando não for estritamente necessário.
- Aplicar senhas fortes, únicas e MFA quando suportado pela solução.
- Restringir o acesso por rede, VPN ou lista de endereços permitidos.
- Aplicar privilégio mínimo às contas e diretórios.
- Monitorar falhas e sucessos de autenticação.
- Desativar o serviço quando não houver necessidade operacional.

## O que registrar em um relatório

- Serviço e versão identificados, se conhecidos.
- Escopo e autorização.
- Configuração observada.
- Evidência real, se houver execução.
- Impacto potencial.
- Recomendação e prioridade.

Como o trabalho é documental, não há evidência de execução a anexar neste cenário.
