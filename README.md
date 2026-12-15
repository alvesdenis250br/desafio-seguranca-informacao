
# Desafio de Segurança da Informação

## Sobre o projeto

Este repositório tem como finalidade documentar os conhecimentos adquiridos durante o desafio educacional de segurança da informação, abordando conceitos de segurança digital, análise de vulnerabilidades e testes em ambientes controlados.

## Objetivo

Compreender conceitos relacionados à segurança de sistemas, autenticação e identificação de vulnerabilidades, utilizando ferramentas apresentadas durante as aulas.

## Ferramentas e tecnologias

- **Kali Linux:** distribuição Linux utilizada em estudos de segurança da informação.
- **Medusa:** ferramenta abordada no estudo de autenticação e segurança de senhas.
- **DVWA:** aplicação web vulnerável utilizada para fins educacionais.
- **GitHub:** plataforma utilizada para organizar e documentar o projeto.

## Conteúdo estudado

- Conceitos básicos de segurança da informação.
- Segurança de autenticação e senhas.
- Análise de vulnerabilidades em ambientes de laboratório.
- Utilização de ferramentas de segurança.
- Importância da proteção de sistemas e dados.

## Ambiente de estudo

As atividades propostas são destinadas a ambientes de laboratório controlados, exclusivamente para fins educacionais e de aprendizado.

## Evidências e documentação

Esta seção será utilizada para organizar capturas de tela, registros das atividades e demais materiais relacionados ao desenvolvimento do desafio.
### 1. Enumeração do serviço SMB

Utilizando o smbclient no Kali Linux, foi realizada a enumeração dos compartilhamentos SMB da máquina Metasploitable em um ambiente virtual controlado.

O teste permitiu identificar os compartilhamentos disponíveis e a versão do serviço Samba.

**Evidência do teste:**
<img width="1920" height="1015" alt="image" src="https://github.com/user-attachments/assets/769902d5-4098-49a4-8a71-8f081b1c6f01" />
### 2. Varredura de portas com Nmap

Foram identificados os serviços FTP, SSH e SMB na máquina Metasploitable.

O teste de conectividade apresentou 0% de perda de pacotes.

**Evidência do teste:**
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/68f65366-c790-4037-a2a2-cb03e347f3ba" />
### 3. Teste de força bruta com Medusa

Foi realizado um teste de autenticação no serviço FTP utilizando o Medusa.

A credencial válida foi identificada na quarta tentativa, demonstrando os riscos da utilização de senhas fracas e credenciais padrão.

**Evidência do teste:**
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/cd4c40e3-3ea4-444a-8eb0-236b267610a3" />

## Medidas de prevenção

- Utilizar senhas fortes e exclusivas.
- Alterar credenciais padrão.
- Limitar tentativas de autenticação.
- Implementar autenticação multifator (MFA).
- Monitorar tentativas de acesso.
- Manter os sistemas atualizados.
- Utilizar protocolos seguros, como SFTP.
  
## Considerações finais

O desafio proporciona uma oportunidade de aprofundar os conhecimentos em segurança da informação, conhecer ferramentas utilizadas na área e compreender a importância da identificação e prevenção de vulnerabilidades.

---

**Projeto educacional desenvolvido para fins de estudo.**
