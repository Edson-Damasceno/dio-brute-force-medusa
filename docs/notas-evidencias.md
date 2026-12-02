# Notas de evidência

Foram selecionadas 18 das 21 capturas, incluindo as duas evidências complementares de configuração Host-only. Foram omitidas as telas que apenas mostram o comando less antes da execução, a criação parcial da lista SMB e o comando Medusa SMB antes da execução, pois outras capturas já demonstram essas etapas. A imagem do formulário foi recortada para retirar favoritos e interface pessoal do navegador.

A lista users.txt representa a versão FTP; a versão web observada contém uma entrada combinada por erro de quebra de linha. A lista smb_users.txt preserva a entrada combinada observada, não uma correção hipotética. Não foi fornecido o arquivo original de saída enum4_output.txt.

Evidências complementares recomendadas: nova validação automatizada web com controle positivo e negativo; comprovação da ordem de tentativas SMB; teste de mitigação antes/depois. Nenhuma dessas etapas adicionais foi declarada concluída. O Adaptador 1 Host-only das duas VMs está comprovado; os demais adaptadores não foram verificados nas capturas.
