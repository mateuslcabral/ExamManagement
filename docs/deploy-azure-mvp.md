# Deploy do MVP no Azure

O sistema interno roda em dois Web Apps Linux no mesmo plano Basic do App Service, com um banco Azure SQL. Comece com uma instância. Confirme a disponibilidade dos runtimes e cote o plano e o banco na região escolhida antes de criar os recursos. Os anexos e laudos ficam no armazenamento persistente da API.

## 1. Criar e configurar os recursos

- **API** com runtime .NET 10 e startup `dotnet Cligen.Api.dll`. Configure o Health Check em `/health`.
- **Sistema interno** com runtime Node.js 24 LTS e startup `node node_modules/next/dist/bin/next start --hostname 0.0.0.0`. O Next.js usa a porta `PORT` fornecida pelo App Service.
- Ative **HTTPS Only** e **Always On** nos dois apps. Use `SCM_DO_BUILD_DURING_DEPLOYMENT=false`, pois os ZIPs já chegam compilados.
- Crie o Azure SQL e configure a rede para a API e para a estação que aplica as migrations. Se usar firewall por IP, autorize os IPs de saída possíveis do App Service e restrinja o acesso da estação ao período necessário.

Cadastre os valores em **Environment variables** do App Service. As URLs são HTTPS, sem barra final. Gere segredos distintos, por exemplo com `openssl rand -hex 32`, e guarde-os nas configurações dos apps.

| App | Variável | Valor |
|---|---|---|
| API | `ASPNETCORE_ENVIRONMENT` | `Production` |
| API | `ConnectionStrings__Cligen` | String de conexão do Azure SQL com `Encrypt=True;TrustServerCertificate=False` e credencial da aplicação |
| API | `ChaveDeServico` | Segredo compartilhado com o BFF |
| API | `TokenDefinicaoSenha__Segredo` | Segredo usado para os tokens de definição de senha |
| API | `Frontend__SistemaUrl` | URL pública do sistema |
| API | `ArmazenamentoLocal__Diretorio` | `/home/cligen/arquivos` |
| API | `WEBSITES_ENABLE_APP_SERVICE_STORAGE` | `true` |
| API | `SeedCatalogo__Exemplos` | `false` |
| API | `SeedAdmin__Nome`, `SeedAdmin__Email`, `SeedAdmin__Senha` | Dados do primeiro administrador. Use um e-mail fora de `@gmail.com` para entrar por senha. Remova as três variáveis após confirmar o login. |
| Sistema | `AUTH_URL` | URL pública do sistema |
| Sistema | `AUTH_SECRET` | Segredo das sessões |
| Sistema | `AUTH_TRUST_HOST` | `true` |
| Sistema | `CLIGEN_API_URL` | URL da API |
| Sistema | `CLIGEN_API_KEY` | Mesmo valor de `ChaveDeServico` |

Use um usuário de banco com permissões de leitura e gravação nos dados para a aplicação. Aplique migrations com uma credencial separada que possa alterar o esquema.

### Notificações e contas

O login atual usa credenciais locais. Google, entrega de e-mail, entrega de WhatsApp e portal do paciente ficam pendentes. Os simuladores registram dados pessoais e links de definição de senha. No App Service da API, use `None` para as duas configurações abaixo e faça a homologação de cadastros e laudos com dados fictícios. O piloto com usuários além do administrador depende de um fluxo de primeiro acesso disponível para a clínica.

- `Logging__LogLevel__Cligen.Infraestrutura.Integracoes.Email.EnvioEmailLog`
- `Logging__LogLevel__Cligen.Infraestrutura.Integracoes.WhatsApp.EnvioWhatsAppLog`

## 2. Aplicar migrations

Antes da primeira publicação e antes de publicar uma versão com mudança de esquema, rode a migration a partir de uma estação autorizada. Em banco já usado, confirme o backup antes de alterar o esquema. Configure `ConnectionStrings__Cligen` no ambiente do terminal com a credencial de migração e rode a partir da raiz do repositório, com SDK .NET 10 e `dotnet-ef` 10.0.11 instalados.

```powershell
dotnet ef database update --project backend/src/Cligen.Infraestrutura --startup-project backend/src/Cligen.Api
```

Remova a variável do terminal ao terminar. Em uma atualização incompatível com a versão anterior, combine uma janela de manutenção.

## 3. Publicar pelo GitHub Actions

Crie o ambiente GitHub `azure-mvp` e configure uma identidade federada no Azure para esse ambiente. Restrinja a permissão de publicação aos dois Web Apps. Consulte a [configuração de OIDC para App Service](https://learn.microsoft.com/en-us/azure/app-service/deploy-github-actions?tabs=openid%2Caspnetcore).

- **Secrets do ambiente** `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID`.
- **Variáveis do ambiente** `AZURE_API_APP` e `AZURE_SISTEMA_APP` com os nomes dos apps, `AZURE_API_URL` e `AZURE_SISTEMA_URL` com as URLs completas.

Em **Actions → Cligen MVP no Azure**, execute o workflow com **Publicar os pacotes no Azure** desmarcado para testar e baixar os ZIPs. Marque essa opção para publicar a API, verificar `/health`, publicar o sistema e verificar `/login`. O workflow precisa estar na branch padrão para aparecer na interface do GitHub.

## 4. Validar e operar

1. Entre como administrador e cadastre um paciente fictício. Envie e baixe um anexo e um laudo, incluindo um anexo próximo do limite de 50 MB.
2. Reinicie a API e publique uma nova versão. Baixe novamente os arquivos e compare com os originais.
3. Se houver arquivos de uma instalação anterior, copie a árvore para `/home/cligen/arquivos`, preservando os caminhos relativos usados pelo banco. Verifique o download antes de disponibilizar o ambiente.
4. Mantenha backup privado dos arquivos fora do App Service e backup do Azure SQL. Antes de usar dados reais, restaure ambos em um ambiente isolado e confirme o download. Monitore a ocupação de `/home`, que usa a cota do plano.

A migração para Blob Storage está registrada como [DT-01](06-pendencias/diferido-versao-futura.md#dt-01--armazenamento-de-anexos-e-laudos).
