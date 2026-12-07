# 06 – Medidas de prevenção, detecção e resposta

## 1. Prevenção

### Senhas
- Exigir senhas longas e difíceis de adivinhar.
- Bloquear senhas conhecidas como comprometidas ou muito comuns.
- Evitar reutilização entre serviços.
- Incentivar o uso de gerenciadores de senhas.

### Autenticação multifator
A MFA reduz o impacto de uma senha comprometida ao exigir um fator adicional. Deve ser priorizada para contas administrativas, acesso remoto e sistemas críticos.

### Limitação de tentativas
Aplicar controles contra tentativas repetidas, considerando conta, origem e comportamento. Bloqueios rígidos e permanentes podem ser explorados para causar indisponibilidade; por isso, a política deve equilibrar segurança e disponibilidade.

### Redução da superfície de ataque
Desabilitar serviços desnecessários, restringir portas, segmentar redes e manter sistemas atualizados.

## 2. Detecção

Monitorar:
- Volume de falhas de autenticação por conta.
- Falhas distribuídas entre várias contas.
- Logins bem-sucedidos após várias falhas.
- Origem, horário e localização aproximada das tentativas, respeitando políticas de privacidade.
- Acesso a serviços fora do padrão.
- Alterações inesperadas em contas e permissões.

Os eventos devem ser centralizados quando possível, protegidos contra alteração e retidos conforme a política da organização.

## 3. Resposta

Diante de suspeita de comprometimento:
1. Validar o alerta e preservar os registros.
2. Acionar o processo interno de resposta a incidentes.
3. Revogar sessões e tokens suspeitos.
4. Redefinir credenciais comprometidas por canal confiável.
5. Verificar alterações de permissões e acessos realizados.
6. Corrigir a causa, como exposição do serviço ou ausência de controles.
7. Registrar a linha do tempo e as lições aprendidas.

## 4. Matriz resumida

| Risco | Controle recomendado |
|---|---|
| Senha fraca | Política de senha, bloqueio de senhas comuns e MFA |
| Tentativas repetidas | Limitação adaptativa e alertas |
| Enumeração de usuários | Respostas genéricas e controle de exposição |
| FTP sem criptografia | Migrar para SFTP ou FTPS |
| Compartilhamento SMB excessivo | Privilégio mínimo e segmentação |
| Serviço desnecessariamente exposto | Desativação ou restrição por firewall |

## 5. Conclusão defensiva

Não existe um único controle capaz de eliminar todos os riscos. A defesa eficaz combina prevenção, monitoramento, resposta a incidentes, atualização e conscientização dos usuários.
