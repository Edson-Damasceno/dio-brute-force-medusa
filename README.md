# Auditoria de segurança: Brute Force com Kali Linux e Medusa

Projeto prático DIO | Laboratório de segurança ofensiva e defensiva | 01–02/12/2026

## Objetivo e escopo

Documentar testes de autenticação em FTP, HTTP (DVWA) e SMB, compreender os riscos de senhas previsíveis e propor controles de prevenção. Os testes apresentados referem-se exclusivamente à máquina vulnerável de treinamento Metasploitable 2. Não se destinam a sistemas de terceiros.

## Ambiente

| Componente | Função |
|---|---|
| Oracle VirtualBox | Virtualização |
| Kali Linux | Estação de auditoria |
| Metasploitable 2 | Alvo didático, 192.168.56.101/24 |
| Nmap 7.99 | Identificação de serviços |
| Medusa 2.3 | Auditoria de autenticação |
| DVWA 1.0.7 | Aplicação web vulnerável |
| enum4linux 0.9.1 / smbclient | Enumeração e validação SMB |

### Configuração de rede no VirtualBox

As capturas complementares confirmam que o Adaptador 1 das duas VMs está habilitado no modo Host-only, utilizando o mesmo VirtualBox Host-Only Ethernet Adapter. Ambas usam a placa Intel PRO/1000 MT Desktop (82540EM), modo promíscuo Recusar e cabo virtual conectado.

![Configuração Host-only do Metasploitable 2](images/00a-rede-metasploitable.png)

![Configuração Host-only do Kali Linux](images/00b-rede-kali.png)

O modo Host-only permite comunicação entre as VMs e o hospedeiro sem conexão direta à rede externa por esse adaptador. As capturas não demonstram o estado dos demais adaptadores ou possíveis rotas pelo hospedeiro; portanto, não comprovam isolamento absoluto. Antes de repetir testes, verificar que a VM vulnerável não está exposta à internet ou à rede de produção.

## 1. Reconhecimento

O comando `ip a` identificou a interface eth0 do alvo. O teste `ping -c 3 192.168.56.101` recebeu três respostas, sem perdas, com latência média de 4,483 ms.

![IP do alvo](images/01-ip.png)

![Conectividade](images/02-ping.png)

A identificação de versões foi realizada com `nmap -sV -p 21,22,80,445,139 192.168.56.101`.

| Porta TCP | Serviço | Versão observada |
|---|---|---|
| 21 | FTP | vsftpd 2.3.4 |
| 22 | SSH | OpenSSH 4.7p1 Debian 8ubuntu1 |
| 80 | HTTP | Apache 2.2.8 Ubuntu |
| 139 e 445 | SMB/NetBIOS | Samba 3.x–4.x (estimativa Nmap) |

![Resultado Nmap](images/03-nmap.png)

A identificação de versões não constitui, por si só, confirmação de exploração de vulnerabilidades.

## 2. Auditoria FTP

Foram preparadas listas pequenas com quatro usuários e quatro senhas de laboratório, permitindo até 16 combinações. Trata-se de um teste por dicionário, não de uma busca exaustiva de todas as senhas possíveis.

![Preparação](images/04-wordlists.png)

O Medusa utilizou o módulo FTP com as listas `users.txt` e `pass.txt`. O registro indicou `ACCOUNT FOUND` para a conta padrão msfadmin. O resultado foi confirmado independentemente pelo cliente FTP (`ftp 192.168.56.101`), que retornou `230 Login successful`.

![Resultado automatizado](images/05-medusa-ftp.png)

![Validação FTP](images/06-validacao-ftp.png)

**Achado:** credencial padrão previsível aceita pelo serviço. O FTP convencional também não protege o tráfego com criptografia. Recomenda-se substituir por SFTP, remover credenciais padrão e restringir acessos.

## 3. Auditoria web — DVWA

A aplicação foi acessada em `http://192.168.56.101/dvwa/login.php`. O formulário utiliza HTTP e apresenta campos de usuário e senha.

![Formulário](images/07-formulario.png)

As ferramentas de desenvolvimento do navegador mostraram uma requisição POST, resposta 302 e posterior GET com a mensagem `Login failed` após uma tentativa inválida.

![Análise da requisição](images/08-requisicao.png)

Foram preparadas listas para a auditoria HTTP. A captura mostra uma quebra de linha incorreta entre os dois primeiros usuários, que passaram a ser interpretados como uma entrada única. O Medusa reportou três entradas de usuário e vários sucessos, inclusive combinações improváveis. O redirecionamento e o critério de falha podem ter contribuído para falsos positivos; a causa exata não foi isolada.

![Preparação web](images/09-wordlist-web.png)

![Saída automatizada](images/10-medusa-web.png)

A validação manual mostrou uma sessão autenticada como admin, com nível de segurança high e PHPIDS desativado. Isso comprova acesso à aplicação, mas não confirma todas as combinações reportadas pelo Medusa nem que a sessão foi criada por ele. A própria página inicial informa as credenciais padrão do laboratório.

![Sessão autenticada](images/11-validacao-web.png)

**Achado:** uso de HTTP e credenciais padrão divulgadas pelo ambiente didático. Recomenda-se HTTPS, remoção de senhas padrão, limitação de tentativas, MFA quando aplicável e validação de resultados pela sessão efetivamente autenticada.

## 4. Enumeração e auditoria SMB

A enumeração com enum4linux foi registrada em `enum4_output.txt` e consultada com `less enum4_output.txt`. A saída mostrou WORKGROUP, nome METASPLOITABLE e aceitação de sessão sem credenciais. A consulta de informações do sistema operacional via smbclient falhou nessa etapa, mas a enumeração de contas retornou nomes como user, msfadmin e service.

![Enumeração inicial](images/12-enumeracao.png)

![Contas enumeradas](images/13-usuarios.png)

A etapa seguinte preparou listas reduzidas para testar senhas comuns. A lista SMB continha uma quebra de linha incorreta, fazendo com que `user` e `msfadmin` aparecessem como uma entrada combinada. A saída confirma duas entradas processadas, não três.

![Listas SMB](images/14-wordlists-smb.png)

O módulo smbnt do Medusa reportou `SUCCESS (ADMIN$ - Access Allowed)` para a entrada combinada. O resultado deve ser interpretado com cautela: não comprova privilégios administrativos efetivos nem uma sequência de password spraying estrita. Password spraying consiste em testar uma ou poucas senhas em várias contas; o registro observado mostra várias senhas para uma mesma entrada.

![Resultado SMB](images/15-medusa-smb.png)

A validação independente com smbclient, usando a conta msfadmin, retornou uma lista de compartilhamentos: print$, tmp, opt, IPC$, ADMIN$ e msfadmin. O servidor foi identificado como Samba 3.0.20-Debian, com reconexão SMB1 para listagem do grupo de trabalho. A listagem não demonstra permissão de leitura ou escrita em todos os compartilhamentos.

![Listagem de compartilhamentos](images/16-validacao-smb.png)

**Achados:** enumeração de contas, sessão sem credenciais e exposição de protocolo legado. Recomenda-se desabilitar SMB1 e sessões anônimas, atualizar Samba, restringir portas 139/445 e revisar permissões.

## 5. Resultados consolidados

| Cenário | Resultado | Limitação |
|---|---|---|
| FTP | Autenticação confirmada | Apenas conta de laboratório |
| DVWA | Sessão admin confirmada | Sucessos automatizados não confiáveis |
| SMB | Enumeração e listagem confirmadas | Ordem de spraying e privilégios não comprovados |

## 6. Mitigação e aprendizado

As recomendações detalhadas estão em [Medidas de mitigação](docs/medidas-de-mitigacao.md). Não foram executados testes pós-correção nas evidências disponíveis.

O laboratório demonstra que senhas padrão e serviços legados aumentam a superfície de ataque. Também evidencia que uma ferramenta automatizada pode produzir resultados enganosos: a validação independente e a revisão das listas são indispensáveis para uma auditoria confiável.

## Estrutura do repositório

- `images/`: 18 evidências selecionadas e numeradas.
- `wordlists/`: listas didáticas reconstruídas das capturas; a lista SMB preserva o erro observado.
- `docs/`: recomendações e notas de evidência.

## Referências para consulta

- [Kali Linux](https://www.kali.org/)
- [Medusa](https://github.com/jmk-foofus/medusa)
- [DVWA](https://github.com/digininja/DVWA)
- [Nmap](https://nmap.org/book/man.html)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)

Projeto educacional desenvolvido no contexto do desafio DIO. As credenciais exibidas são exclusivas do ambiente didático; nunca publique credenciais reais.
