# kali-medusa-brute-force-lab

# Auditoria de Autenticação com Kali Linux e Medusa

![Kali Linux](https://img.shields.io/badge/Kali_Linux-Security-blue?logo=kalilinux)
![Medusa](https://img.shields.io/badge/Tool-Medusa-red)
![VirtualBox](https://img.shields.io/badge/Virtualization-VirtualBox-blue)
![Status](https://img.shields.io/badge/Project-Educational-green)

## Sobre o projeto

Este projeto apresenta a implementação de um laboratório de segurança da informação para estudar vulnerabilidades relacionadas à autenticação e à utilização de senhas fracas.

Utilizando Kali Linux, Medusa e ambientes propositalmente vulneráveis, foram estruturados cenários de auditoria envolvendo ataques de força bruta e password spraying.

O objetivo é compreender como essas técnicas funcionam, identificar possíveis falhas nos mecanismos de autenticação e estudar medidas de prevenção.

Todos os testes são destinados exclusivamente a ambientes locais, controlados e autorizados.

## Objetivos

- Compreender o funcionamento de ataques de força bruta.
- Conhecer e utilizar a ferramenta Medusa.
- Realizar reconhecimento de serviços e portas de rede.
- Avaliar mecanismos de autenticação FTP, Web e SMB.
- Identificar riscos relacionados a senhas fracas e credenciais padrão.
- Analisar resultados e propor medidas de mitigação.
- Documentar procedimentos técnicos e evidências.

## Tecnologias e ferramentas

| Ferramenta | Finalidade |
|---|---|
| Kali Linux | Sistema operacional para auditoria de segurança |
| Medusa | Auditoria automatizada de autenticação |
| Metasploitable 2 | Máquina virtual vulnerável |
| DVWA | Aplicação web propositalmente vulnerável |
| VirtualBox | Virtualização dos ambientes |
| Nmap | Reconhecimento de portas e serviços |
| GitHub | Documentação e compartilhamento do projeto |

## 1. Arquitetura do laboratório

O ambiente foi planejado utilizando máquinas virtuais isoladas para evitar qualquer interação acidental com sistemas externos.

### Máquinas virtuais

**Kali Linux**
- Sistema utilizado para executar as ferramentas de auditoria.
- Instalação e configuração do Medusa.
- Reconhecimento de rede.
- Execução dos testes de autenticação.

**Metasploitable 2**
- Máquina virtual vulnerável utilizada como alvo controlado.
- Disponibiliza serviços de rede para testes.
- Permite avaliar configurações inseguras e credenciais fracas.

**DVWA**
- Aplicação web vulnerável utilizada para estudar autenticação HTTP.
- Permite analisar formulários de login e mecanismos de proteção.

### Configuração de rede

A comunicação entre as máquinas deve ocorrer por uma rede Host-only do VirtualBox.

Exemplo de endereçamento:

| Máquina | Endereço IP |
|---|---|
| Kali Linux | 192.168.56.101 |
| Metasploitable 2 | 192.168.56.102 |

Os endereços acima são exemplos e devem ser substituídos pelos IPs efetivamente atribuídos no laboratório.

> Observação: o modo Host-only permite comunicação com o host. Para isolamento estrito entre VMs, também é possível utilizar Internal Network.

## 2. Preparação do ambiente

### Verificação do endereço IP

No Kali Linux:

```bash
ip addr
```

### Verificação de conectividade

```bash
ping -c 4 192.168.56.102
```

### Reconhecimento de serviços

```bash
nmap -sV 192.168.56.102
```

O objetivo é identificar serviços disponíveis e suas respectivas portas antes de iniciar os testes.

### Verificação do Medusa

```bash
medusa -h
```

Para visualizar os módulos disponíveis:

```bash
medusa -d
```

## 3. Preparação das wordlists

Foram planejadas listas pequenas de usuários e senhas para simular cenários de auditoria.

As listas são intencionalmente reduzidas para manter os testes controlados.

Exemplo de senhas:

```text
123456
password
admin123
msfadmin
qwerty
```

Exemplo de usuários:

```text
msfadmin
user
admin
```

As listas completas utilizadas estão disponíveis no diretório `wordlists/`.

## 4. Auditoria de autenticação FTP

### Objetivo

Avaliar a resistência do serviço FTP a tentativas automatizadas de autenticação utilizando combinações de usuário e senha.

### Identificação do serviço

```bash
nmap -sV -p 21 192.168.56.102
```

### Teste com Medusa

Em um ambiente Metasploitable 2 configurado com a conta padrão `msfadmin`, o teste pode utilizar:

```bash
medusa -h 192.168.56.102 \
-u msfadmin \
-P wordlists/ftp-passwords.txt \
-M ftp \
-t 2
```

O parâmetro `-t 2` limita o número de tarefas simultâneas.

### Validação

Após a execução, verificar se alguma combinação foi identificada como válida.

A validação deve ser realizada somente com as credenciais do laboratório.

### Análise

Aspectos avaliados:

- Existência de credenciais padrão.
- Resistência a tentativas repetidas.
- Ausência de bloqueio temporário de contas.
- Exposição de serviços FTP sem criptografia.

## 5. Auditoria de autenticação Web - DVWA

### Objetivo

Estudar como formulários de autenticação podem ser submetidos a tentativas automatizadas de login.

### Preparação

1. Inicializar o ambiente DVWA.
2. Acessar a aplicação pelo navegador.
3. Configurar o nível de segurança para o cenário de laboratório.
4. Identificar os parâmetros enviados pelo formulário.
5. Inspecionar as requisições HTTP utilizando as ferramentas de desenvolvedor do navegador.

### Identificação dos parâmetros

É necessário identificar:

- Endereço do formulário.
- Método HTTP utilizado.
- Campo de usuário.
- Campo de senha.
- Parâmetro de submissão.
- Mensagem retornada em caso de falha.

### Teste com Medusa

O módulo `web-form` permite trabalhar com formulários HTTP GET e POST.

Exemplo ilustrativo de sintaxe:

```bash
medusa -h 192.168.56.102 \
-u admin \
-P wordlists/ftp-passwords.txt \
-M web-form \
-m FORM:"/dvwa/login.php" \
-t 1
```

A configuração definitiva depende dos parâmetros reais do formulário e da resposta HTTP observada.

**Observação técnica:** o módulo web-form do Medusa não gerencia automaticamente todos os mecanismos de sessão, cookies e tokens CSRF. Caso o formulário DVWA exija esses elementos, será necessário adaptar o procedimento ou utilizar uma ferramenta de teste compatível com a sessão da aplicação.

### Análise

- Comportamento do formulário diante de credenciais inválidas.
- Mensagens de erro retornadas.
- Existência de proteção contra tentativas repetidas.
- Utilização de tokens e sessões.
- Possibilidade de bloqueio ou limitação de requisições.

## 6. Auditoria SMB e Password Spraying

### Objetivo

Estudar a enumeração de usuários e avaliar a resistência do serviço SMB a tentativas de autenticação utilizando um pequeno conjunto de senhas.

Password spraying consiste em testar uma ou poucas senhas contra diferentes usuários, em vez de testar muitas senhas contra uma única conta.

### Identificação do serviço

```bash
nmap -sV -p 139,445 192.168.56.102
```

### Enumeração de usuários

Quando disponível, utilizar:

```bash
enum4linux -U 192.168.56.102
```

Também é possível investigar os scripts de enumeração SMB do Nmap:

```bash
nmap -p 445 --script smb-enum-users 192.168.56.102
```

A enumeração depende das permissões e configurações do serviço.

### Password spraying com Medusa

Utilizar uma pequena lista de usuários previamente identificados e uma senha de teste:

```bash
medusa -h 192.168.56.102 \
-U wordlists/smb-users.txt \
-p msfadmin \
-M smbnt \
-t 1
```

O teste deve ser repetido apenas com senhas controladas e em contas do laboratório.

### Análise

- Exposição de informações sobre usuários.
- Existência de credenciais fracas.
- Possibilidade de autenticação indevida.
- Ausência de políticas de bloqueio.
- Configurações inseguras do protocolo SMB.

## 8. Recomendações de segurança

Com base nos cenários estudados, algumas medidas importantes para proteger mecanismos de autenticação são:

**Políticas de senha**
- Exigir senhas fortes e não reutilizadas.
- Bloquear credenciais padrão.
- Utilizar gerenciadores de senhas.
- Implementar autenticação multifator (MFA).

**Proteção contra força bruta**
- Implementar rate limiting.
- Utilizar bloqueio temporário progressivo.
- Monitorar tentativas consecutivas de autenticação.
- Implementar mecanismos de detecção de comportamento anômalo.

**Segurança de aplicações Web**
- Utilizar HTTPS.
- Implementar proteção contra CSRF.
- Gerenciar corretamente sessões e cookies.
- Evitar mensagens de erro que revelem informações desnecessárias.
- Registrar eventos de autenticação.

**Segurança de serviços de rede**
- Desabilitar serviços desnecessários.
- Restringir acesso ao FTP e priorizar SFTP ou FTPS.
- Desabilitar SMBv1.
- Restringir acesso SMB por firewall e segmentação de rede.
- Monitorar falhas de autenticação.

## 9. Conclusão

A realização deste laboratório permite compreender, na prática, como mecanismos de autenticação podem ser explorados quando não possuem proteções adequadas.

A utilização do Kali Linux e do Medusa demonstra como ferramentas de auditoria podem automatizar testes de credenciais em diferentes serviços.

Além da identificação de possíveis vulnerabilidades, o projeto reforça a importância de políticas de senha, monitoramento, limitação de tentativas e mecanismos adicionais de autenticação.

O principal aprendizado é compreender que a segurança não depende apenas da complexidade das senhas, mas também da implementação de mecanismos de proteção em toda a infraestrutura.

## 10. Referências

- [Kali Linux](https://www.kali.org/)
- [Medusa - Documentação oficial](https://jmk-foofus.github.io/medusa/medusa.html)
- [Metasploitable 2](https://docs.rapid7.com/metasploit/metasploitable-2/)
- [DVWA](https://github.com/digininja/DVWA)
- [Nmap Documentation](https://nmap.org/book/)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [GitHub Markdown](https://docs.github.com/pt/get-started/writing-on-github)

---

**Projeto desenvolvido para fins educacionais, em ambiente local e controlado.**

