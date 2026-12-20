# authentication-security-assessment
Estudo sobre cibersegurança, análise de vulnerabilidades e segurança de autenticação, abordando ataques Brute Force, Password Spraying, Medusa e medidas de prevenção.

# Authentication Security Assessment

## Introdução

Este projeto foi desenvolvido como parte de um desafio da DIO, com o objetivo de estudar segurança da informação, análise de vulnerabilidades e mecanismos de autenticação.

O estudo tem como foco os ataques de força bruta (Brute Force) e Password Spraying, abordando seu funcionamento, os riscos envolvidos e as formas de prevenção.

A proposta também envolve conhecer ferramentas utilizadas em auditorias de segurança, como Kali Linux e Medusa, além de ambientes vulneráveis desenvolvidos para fins educacionais.

## Objetivos

- Compreender o funcionamento dos ataques de força bruta.
- Estudar a técnica de Password Spraying.
- Conhecer a ferramenta Medusa e suas aplicações em auditorias de autenticação.
- Identificar vulnerabilidades em mecanismos de login.
- Analisar riscos relacionados aos serviços FTP, HTTP e SMB.
- Conhecer métodos de prevenção contra tentativas de acesso não autorizado.
- Desenvolver conhecimentos sobre segurança ofensiva e defensiva.

## Tecnologias e ferramentas

### Kali Linux

Distribuição Linux utilizada em atividades de testes de segurança, análise de vulnerabilidades e auditoria de sistemas.

### Medusa

Ferramenta utilizada para testar mecanismos de autenticação em diferentes serviços, permitindo avaliar a resistência de sistemas a tentativas automatizadas de acesso.

### VirtualBox

Software de virtualização utilizado para criar e executar máquinas virtuais em um computador.

### Metasploitable 2

Ambiente intencionalmente vulnerável, desenvolvido para permitir estudos e testes de segurança em laboratório.

### DVWA (Damn Vulnerable Web Application)

Aplicação web vulnerável utilizada para estudar falhas de segurança em aplicações e mecanismos de autenticação.

## 1. Ataques de força bruta (Brute Force)

O ataque de força bruta consiste em realizar diversas tentativas de combinação de credenciais até encontrar uma senha válida.

Esse tipo de ataque pode explorar contas que utilizam senhas simples, previsíveis ou muito comuns.

Entre os principais riscos estão:

- Acesso não autorizado a contas.
- Exposição de informações.
- Comprometimento de sistemas.
- Utilização indevida de recursos.

A utilização de senhas fortes e mecanismos de proteção pode reduzir significativamente esses riscos.

## 2. Password Spraying

Password Spraying é uma técnica na qual uma mesma senha é testada em diferentes contas de usuários.

Ao contrário do ataque de força bruta tradicional, que pode concentrar diversas tentativas em uma única conta, essa técnica distribui as tentativas entre vários usuários.

Esse método pode dificultar a identificação de atividades suspeitas quando os sistemas não possuem monitoramento adequado.

## 3. Análise dos serviços

### FTP (File Transfer Protocol)

O FTP é um protocolo utilizado para transferir arquivos entre computadores.

Uma das principais preocupações relacionadas à segurança desse serviço é a transmissão de credenciais sem criptografia no FTP convencional.

Possíveis riscos:
- Exposição de usuários e senhas.
- Acesso indevido a arquivos.
- Utilização de credenciais fracas.

Medidas de prevenção:
- Utilizar SFTP ou FTPS.
- Implementar senhas fortes.
- Restringir permissões de acesso.
- Monitorar tentativas de autenticação.

### HTTP e aplicações web

Aplicações web frequentemente utilizam formulários de login para autenticar usuários.

Quando esses mecanismos não possuem proteção adequada, podem ficar expostos a tentativas automatizadas de descoberta de senhas.

Possíveis riscos:
- Ausência de limitação de tentativas.
- Falhas no controle de autenticação.
- Utilização de senhas previsíveis.
- Falta de monitoramento.

Medidas de prevenção:
- Implementar rate limiting.
- Utilizar autenticação multifator.
- Monitorar tentativas malsucedidas.
- Adotar políticas adequadas de senhas.

### SMB (Server Message Block)

O SMB é um protocolo utilizado principalmente para compartilhamento de arquivos, impressoras e outros recursos em redes.

Uma configuração inadequada pode permitir que usuários não autorizados obtenham acesso a recursos compartilhados.

Possíveis riscos:
- Credenciais comprometidas.
- Permissões excessivas.
- Compartilhamentos expostos.
- Acesso indevido a arquivos.

Medidas de prevenção:
- Restringir permissões.
- Utilizar senhas fortes.
- Manter o serviço atualizado.
- Monitorar acessos e tentativas de autenticação.

## 4. Ambiente de laboratório

O cenário proposto no desafio utiliza máquinas virtuais para estudar vulnerabilidades em um ambiente controlado.

A estrutura sugerida é composta por:

- Kali Linux: sistema utilizado para atividades de auditoria.
- Metasploitable 2: máquina virtual vulnerável utilizada como alvo de estudo.
- DVWA: aplicação web destinada ao aprendizado de segurança.
- VirtualBox: ferramenta responsável pela virtualização.

A comunicação entre as máquinas pode ser realizada por meio de uma rede Host-Only, permitindo a comunicação entre os ambientes virtuais sem expor diretamente os serviços de teste à rede externa.

**Observação:** este projeto apresenta a estrutura do laboratório de forma teórica. As máquinas virtuais não foram configuradas e os testes de ataque não foram executados.

## 5. Análise de vulnerabilidades e riscos

| Vulnerabilidade | Risco | Medida preventiva |
|---|---|---|
| Senhas fracas | Comprometimento de contas | Políticas de senhas fortes |
| Tentativas ilimitadas | Ataques automatizados | Rate limiting |
| Ausência de MFA | Maior risco de acesso indevido | Autenticação multifator |
| FTP sem criptografia | Exposição de credenciais | SFTP ou FTPS |
| Permissões excessivas no SMB | Acesso indevido a arquivos | Controle de permissões |
| Falta de monitoramento | Demora na identificação de ataques | Análise de logs |

## 6. Medidas de prevenção

A proteção dos mecanismos de autenticação depende da combinação de diferentes medidas de segurança.

Entre as principais recomendações estão:

- Utilizar senhas fortes, exclusivas e difíceis de prever.
- Implementar autenticação multifator (MFA).
- Limitar a quantidade de tentativas de login.
- Monitorar atividades suspeitas.
- Registrar tentativas de autenticação malsucedidas.
- Restringir o acesso aos serviços conforme a necessidade de cada usuário.
- Manter sistemas e aplicações atualizados.
- Utilizar protocolos que ofereçam criptografia.

## 7. Considerações sobre segurança ética

A realização de testes de segurança deve ocorrer somente em sistemas próprios ou ambientes em que exista autorização para a atividade.

O trabalho de um profissional White Hat consiste em identificar falhas, avaliar riscos e contribuir para a melhoria da segurança dos sistemas.

O conhecimento de técnicas utilizadas em ataques também é importante para compreender como prevenir e identificar possíveis ameaças.

## 8. Aprendizados

O desenvolvimento deste estudo permitiu aprofundar conhecimentos sobre mecanismos de autenticação, vulnerabilidades e riscos relacionados à segurança de sistemas.

Também foi possível compreender melhor a diferença entre ataques de força bruta e Password Spraying, conhecer a finalidade da ferramenta Medusa e identificar medidas que podem ser utilizadas para proteger serviços de rede e aplicações web.

Outro ponto importante foi entender a necessidade de realizar auditorias de segurança de maneira controlada, responsável e autorizada.

## Conclusão

A segurança dos mecanismos de autenticação é uma parte importante da proteção de qualquer sistema.

Senhas fracas, configurações inadequadas e ausência de mecanismos de monitoramento podem facilitar acessos não autorizados.

Por meio deste estudo, foi possível compreender como determinadas vulnerabilidades podem ser exploradas e quais medidas ajudam a reduzir esses riscos.

O conhecimento adquirido reforça a importância da análise preventiva e da atuação ética na área de cibersegurança.

---

**Projeto desenvolvido para fins educacionais — DIO.**
