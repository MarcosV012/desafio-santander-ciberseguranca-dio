# 02 – Ferramentas e ambiente de estudo

## Kali Linux

Kali Linux é uma distribuição Linux voltada a testes de segurança, análise forense e auditorias autorizadas. Reúne ferramentas para reconhecimento, avaliação de vulnerabilidades e análise de redes. A presença de uma ferramenta no Kali não autoriza seu uso contra sistemas de terceiros.

## Medusa

Medusa é uma ferramenta de auditoria de autenticação que oferece módulos para testar diferentes serviços. Em avaliações autorizadas, pode ajudar a verificar se políticas de senha, bloqueio e monitoramento estão funcionando.

O resultado de uma ferramenta deve ser interpretado com cuidado: uma tentativa reportada como válida precisa ser confirmada no contexto do laboratório e nos registros do serviço. A ferramenta não substitui autorização, planejamento nem análise humana.

## Nmap

Nmap é uma ferramenta de descoberta de hosts e serviços. Em um inventário autorizado, pode ajudar a identificar portas acessíveis e, quando solicitado, tentar reconhecer os serviços e suas versões.

## VirtualBox

VirtualBox permite criar máquinas virtuais. Um laboratório de segurança deve ser isolado da rede de produção. A configuração Host-Only cria uma rede entre o computador hospedeiro e as máquinas virtuais, sem expor automaticamente o alvo à rede externa.

## Metasploitable 2

Metasploitable 2 é uma máquina virtual intencionalmente vulnerável, destinada a treinamento. Não deve ser conectada a redes públicas ou corporativas.

## DVWA

DVWA (Damn Vulnerable Web Application) é uma aplicação web deliberadamente vulnerável para fins de aprendizagem. Permite estudar categorias de falhas web em ambiente controlado. Deve ser executada isoladamente e nunca publicada na internet.

## Serviços abordados

### FTP

FTP é um protocolo tradicional de transferência de arquivos. O FTP convencional não protege, por padrão, credenciais e dados com criptografia durante o transporte. Quando aplicável, deve-se preferir SFTP ou FTPS, conforme a arquitetura e os requisitos.

### SMB

SMB é um protocolo utilizado para compartilhamento de arquivos, impressoras e outros recursos em redes. Configurações inadequadas, versões antigas e permissões excessivas podem aumentar a superfície de ataque.

## Observação sobre o laboratório deste projeto

As ferramentas e plataformas foram estudadas conceitualmente. Por limitação de armazenamento, não foi montado nem executado o ambiente com duas VMs. Os exemplos do repositório são ilustrativos e não representam evidências de execução.
