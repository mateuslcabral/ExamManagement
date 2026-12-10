# Diferido para versão futura

> Fonte: CLG-PEND-2026-001 §4 · CLG-ESP-2026-001 §14

| Item | Origem |
|---|---|
| Dashboard completo e seus indicadores | Q38 |
| Definição de "exame executado" para indicador | Q39 |
| Critério de exame em atraso e alarme de vencimento (ação A7) | Q40 |
| Perfis de acesso internos e restrição de campos por perfil | Q41, Q42 |
| Laudo retificado e laudo complementar | Q17 |
| Cadastro estruturado de médico externo e vínculo com clínica parceira | Q14, Q15 |
| ~~Nomeação semântica dos três anexos do cadastro do exame~~ — resolvida em 17/10/2026 e implementada em 19/10/2026 (tipo obrigatório: pedido médico, termo de consentimento, outro) | Q22 |
| Gateway de pagamento e emissão fiscal | Q30, Q31 |
| [Migrar anexos e laudos para Azure Blob Storage](#dt-01--armazenamento-de-anexos-e-laudos) | DT-01 |

**Sobre os perfis (Q41).** Com o dashboard fora da v1, a única separação de acesso indispensável é a do **paciente** — vê apenas os próprios exames e apenas o laudo revisado. A separação entre funções da equipe pode esperar, com a ressalva registrada em [decisões e conflitos — C2](decisoes-e-conflitos.md#c2--exclusão-de-exame).

**Sobre a retificação (Q17).** Sem esse tratamento, a correção de um laudo já liberado é feita pela substituição do arquivo (permitida). O paciente não é notificado e não há histórico da versão anterior.

## DT-01 — Armazenamento de anexos e laudos

No MVP, a API usa `IArmazenamentoArquivos` com arquivos em `/home/cligen/arquivos`, fora da pasta publicada. A equipe acompanha o espaço disponível e mantém uma cópia privada dos arquivos fora do App Service. O [guia de deploy](../deploy-azure-mvp.md) descreve a verificação de persistência e restauração.

Na próxima versão, implemente o adaptador para um contêiner privado no Azure Blob Storage. Use a identidade gerenciada da API, mantenha a autorização nos endpoints de download e defina retenção e recuperação de arquivos conforme a política da clínica.

Para a migração, faça backup e pause as gravações durante a cópia final. Preserve as chaves relativas registradas no banco, confira tamanho e SHA-256 dos objetos e valide a leitura de anexos e laudos existentes e novos pela aplicação. Mantenha a origem até validar a restauração e combinar a data de desativação. Se houver rollback após novas gravações no Blob, reconcilie esses arquivos antes de reativar a origem.
