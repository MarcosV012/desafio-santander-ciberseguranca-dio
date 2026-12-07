# Santander – Cibersegurança do Zero à Prática | DIO

## Laboratório de estudos: ataques de força bruta e Medusa

Este repositório reúne uma documentação de estudos sobre ataques de força bruta, password spraying, enumeração de usuários e medidas de defesa. O conteúdo foi organizado como alternativa ao laboratório com duas máquinas virtuais, devido à limitação de espaço em disco.

> **Transparência:** este projeto é uma documentação teórica com exemplos ilustrativos. Os comandos não foram executados e nenhum acesso foi validado. Não há resultados experimentais ou capturas de tela de testes.

## Objetivos

- Compreender força bruta e password spraying.
- Conhecer o papel do Kali Linux, Medusa e Nmap em auditorias autorizadas.
- Estudar os riscos associados a FTP, aplicações web e SMB.
- Identificar formas de prevenção, detecção e resposta.
- Praticar documentação técnica e organização de portfólio no GitHub.

## Conteúdo

| Arquivo | Tema |
|---|---|
| `estudos/01-conceitos.md` | Fundamentos de autenticação, força bruta e password spraying |
| `estudos/02-ferramentas.md` | Kali Linux, Medusa, Nmap, VirtualBox, DVWA e Metasploitable 2 |
| `estudos/03-cenario-ftp.md` | Estudo de risco e auditoria de autenticação FTP |
| `estudos/04-cenario-web-dvwa.md` | Autenticação web e controles no DVWA |
| `estudos/05-cenario-smb.md` | Enumeração e password spraying em SMB |
| `estudos/06-mitigacao.md` | Controles preventivos, detecção e resposta |
| `exemplos/comandos-ilustrativos.md` | Exemplos comentados, não executados |
| `exemplos/wordlist-exemplo.txt` | Dados fictícios para explicar o conceito de wordlist |
| `conclusao.md` | Reflexões e aprendizados |

## Escopo e autorização

Os cenários descritos são exclusivamente educacionais. Qualquer teste real deve ocorrer apenas em laboratório próprio, isolado e autorizado. Nunca utilize listas de senhas contra sistemas, contas, redes ou serviços de terceiros.

## Limitação do laboratório

A proposta original sugere duas máquinas virtuais, Kali Linux e Metasploitable 2, além do DVWA. Como não havia espaço disponível para manter esse ambiente, optei por documentar os conceitos, os fluxos de auditoria e os exemplos de comandos, sem afirmar que os testes foram executados.

## Como utilizar este repositório

1. Leia os estudos na ordem numérica.
2. Consulte os exemplos para entender a estrutura dos comandos.
3. Compare os riscos com as medidas de mitigação.
4. Personalize a conclusão com os aprendizados obtidos durante o curso.

## Referências para aprofundamento

- [Medusa – repositório do projeto](https://github.com/jmk-foofus/medusa)
- [Kali Linux – documentação oficial](https://www.kali.org/docs/)
- [Nmap – documentação oficial](https://nmap.org/book/man.html)
- [OWASP – Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [OWASP – Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [CISA – Secure Our World](https://www.cisa.gov/secure-our-world)
- [Microsoft – SMB security](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-secure-traffic)

---
Projeto educacional desenvolvido para o desafio da formação Santander – Cibersegurança do Zero à Prática, da DIO.
