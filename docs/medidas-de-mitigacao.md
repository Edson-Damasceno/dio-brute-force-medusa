# Plano de mitigação

Recomendações propostas, não implementadas ou verificadas neste laboratório.

| Prioridade | Controle | Critério de validação futura |
|---|---|---|
| Alta | Trocar credenciais padrão e usar senhas longas e únicas | Credenciais antigas rejeitadas |
| Alta | Substituir FTP por SFTP e desativar FTP quando dispensável | Transferência autorizada criptografada; porta antiga indisponível |
| Alta | Atualizar Samba e desabilitar SMB1 e sessões anônimas | Cliente legado e enumeração anônima rejeitados |
| Alta | Segmentar rede e limitar portas de administração e compartilhamento | Apenas origens autorizadas alcançam os serviços |
| Alta | Usar HTTPS e MFA na aplicação quando suportado | Transporte protegido e segundo fator exigido |
| Média | Limitar tentativas, aplicar atrasos progressivos e bloqueios proporcionais | Tentativas repetidas limitadas sem bloquear indevidamente usuários legítimos |
| Média | Centralizar logs e alertar sobre falhas em várias contas | Alertas gerados em teste controlado |
| Média | Revisar permissões e aplicar menor privilégio | Conta comum sem acesso administrativo ou dados indevidos |

Acompanhar falhas por conta, origem e serviço; correlacionar tentativas distribuídas para detectar spraying. Manter backups e atualizar componentes suportados. Repetir testes somente em ambiente autorizado e registrar evidências antes e depois.
