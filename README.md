# Sistema de Qualidade - Copperfio

> **💡 Sobre este repositório:** Este aplicativo corporativo foi desenvolvido como um **projeto acadêmico para uma empresa real**, a Copperfio (especializada na venda de cabos elétricos). O repositório reflete a solução entregue ao cliente e atualmente compõe o meu portfólio profissional.

## 👨‍💻 Minha Contribuição no Projeto

Neste projeto, atuei diretamente no **Backend e Integração de Dados**, em colaboração com outros colegas da equipe. Minhas principais responsabilidades e entregas foram:

* **Integração de Dados:** Conexão do banco de dados com o aplicativo móvel (Flutter).
* **Manipulação de JSON:** Consumo e estruturação das informações vindas do banco de dados no formato JSON.
* **Geração de Relatórios (Excel):** Desenvolvimento e implementação da funcionalidade que converte os dados consumidos em planilhas do Excel diretamente pelo aplicativo, facilitando a extração de métricas e feedbacks pela gestão da empresa.

---

## Sobre o sistema

O sistema tem como objetivo centralizar atendimento, reclamações, catálogo de produtos e análise de feedbacks, oferecendo uma área exclusiva para clientes e um painel gerencial com dashboards estratégicos.

### Objetivo do Projeto

Desenvolver um aplicativo Android corporativo que permita:

- melhorar o relacionamento com clientes;
- organizar reclamações e chamados;
- disponibilizar fichas técnicas e catálogo de produtos;
- coletar avaliações e feedbacks;
- fornecer dados estratégicos para a tomada de decisão da gestão.


## Documentação do Projeto

Para facilitar a navegação, acesse os documentos detalhados abaixo:

| Documento | Descrição | Link |
| --- | --- | --- |
| Requisitos Funcionais | Funcionalidades que o sistema deve ter. | [Acessar RF](./docs/rf.md) |
| Requisitos Não Funcionais | Critérios de performance, segurança e usabilidade. | [Acessar RNF](./docs/rnf.md) |
| Regras de Negócio | Regras que devem ser seguidas pelo sistema. | [Acessar RN](docs/rf.md) |
| Casos de Uso | Fluxos de utilização do sistema. | [Acessar UC](docs/uc.md) |
| Backlog e User Stories | Épicos, histórias de usuário e próximos passos. | [Acessar Backlog](./docs/backlog.md) |
| Arquitetura | Estrutura técnica e visão do sistema. | [Acessar Arquitetura](./docs/architecture2.md) |

## Funcionalidades principais

- Exportação de dados do banco (JSON) para planilhas Excel.
- Autenticação via e-mail e senha usando Firebase Auth.
- Cadastro de novos usuários com nome, empresa e CNPJ.
- Recuperação de senha por e-mail.
- Catálogo de produtos e fichas técnicas em PDF.
- Criação e acompanhamento de chamados de suporte.
- Envio de feedbacks e avaliações.
- Dashboard gerencial para o gestor.
- Chat de atendimento com histórico de conversas.
- Alternância entre tema claro e escuro.

## Tecnologias utilizadas

- Flutter
- Firebase Auth & Cloud Firestore
- Provider
- Flutter Local Notifications
- fl_chart
- shared_preferences
- Manipulação de JSON e exportação para Excel

## Estrutura do projeto

- `lib/features/` — funcionalidades e telas por módulo.
- `lib/data/` — modelos e repositórios de dados.
- `lib/services/` — integração com Firebase, notificações e geração de Excel.
- `lib/core/` — provedores de estado e tema.
- `assets/fichasTecnicas/` — PDFs de fichas técnicas de produtos.

## Como executar

1. Instale as dependências:

Primeiro, adicione o pacote do Cloud Functions executando o comando abaixo no seu terminal:

```bash
flutter pub add cloud_functions:^6.2.0
