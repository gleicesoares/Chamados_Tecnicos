# Chamados de Assistência Técnica

Sistema web para abrir, atender e acompanhar chamados de suporte técnico.
Todo o sistema está em um único arquivo HTML (`chamados-app-v2.html`), com HTML, CSS e JavaScript, e não exige instalação.

## Sumário

- [Funcionalidades](#funcionalidades)
- [Como executar](#como-executar)
- [Usuários de exemplo](#usuários-de-exemplo)
- [Perfis e permissões](#perfis-e-permissões)
- [Fluxo do chamado](#fluxo-do-chamado)
- [Armazenamento dos dados](#armazenamento-dos-dados)
- [Aparência: modo claro/escuro e paletas](#aparência-modo-claroescuro-e-paletas)
- [Regras de exclusão de usuários](#regras-de-exclusão-de-usuários)
- [Segurança](#segurança)
- [Navegadores compatíveis](#navegadores-compatíveis)
- [Limitações conhecidas](#limitações-conhecidas)
- [Redefinir os dados](#redefinir-os-dados)
- [Versão em Python/Flask](#versão-em-pythonflask)

## Funcionalidades

- **Login e cadastro** de solicitantes, com senha guardada em hash.
- **Abertura de chamados** com título, descrição e prioridade (Baixa, Média, Alta ou Urgente).
- **Lista de chamados** em tabela, com busca por título ou descrição, filtro por status, paginação e link direto para cada chamado.
- **Detalhe do chamado** com descrição, linha do tempo do histórico (data, hora, autor e observação) e dados de solicitante, responsável e datas.
- **Atribuição de responsável** e **avanço de status** pelos técnicos, com observação opcional.
- **Painel** com indicadores por status, distribuição proporcional e lista de urgentes em andamento.
- **Gestão de usuários** pelos técnicos: cadastro de solicitantes e técnicos, e exclusão de contas sem vínculos.
- **Modo claro e escuro**, com quatro paletas de cores. A escolha fica salva no navegador.
- **Notificações** de confirmação e de erro, sem interromper o uso.

## Como executar

1. Baixe o arquivo `chamados-app-v2.html`.
2. Dê um duplo clique nele ou arraste-o para uma janela do navegador.
3. Faça login com um dos usuários de exemplo abaixo, ou crie uma conta de solicitante pela tela de entrada.

Não é preciso instalar Python, Node.js, servidor web ou qualquer outra dependência.

## Usuários de exemplo

Criados automaticamente na primeira abertura do sistema.

| Perfil      | Usuário | Senha      |
|-------------|---------|------------|
| Solicitante | `ana`   | `ana123`   |
| Solicitante | `bruno` | `bruno123` |
| Técnico     | `carla` | `carla123` |
| Técnico     | `diego` | `diego123` |

Essas senhas são apenas para demonstração e devem ser trocadas ou removidas em qualquer uso real.

## Perfis e permissões

| Ação                                        | Solicitante | Técnico |
|---------------------------------------------|:-----------:|:-------:|
| Entrar e sair                               | ✔           | ✔       |
| Criar conta de solicitante (tela de entrada)| ✔           | ✔       |
| Abrir chamado                               |             |         |
| Ver os próprios chamados                    | ✔           | ✔       |
| Ver todos os chamados                       |             | ✔       |
| Atribuir responsável                        |             | ✔       |
| Avançar o status                            |             | ✔       |
| Ver o painel                                | ✔ (seus chamados) | ✔ (todos) |
| Cadastrar e excluir usuários                |             | ✔       |

Um solicitante que tenta acessar o chamado de outra pessoa recebe a página de "não encontrado" (404), sem que o sistema revele que o chamado existe. Tentar acessar uma tela sem permissão mostra erro 403.

## Fluxo do chamado

O status avança sempre uma etapa por vez:

**Aberto → Em atendimento → Resolvido → Fechado**

- Todo chamado começa como *Aberto*.
- Um chamado *Fechado* não avança mais.
- Cada avanço pede confirmação e é registrado no histórico, com a observação opcional informada pelo técnico.
- O painel conta como **urgentes em andamento** os chamados com prioridade *Urgente* que estão *Aberto* ou *Em atendimento*.

## Armazenamento dos dados

Os dados são guardados no **localStorage** do próprio navegador, sob a chave `chamados-app-v1`. Isso significa que:

- Os dados ficam apenas naquele navegador e naquele computador.
- Outras pessoas e outros dispositivos não veem os mesmos chamados.
- Limpar os dados de navegação do site apaga todo o sistema, que volta aos dados de exemplo na próxima abertura.

## Aparência: modo claro/escuro e paletas

Os controles ficam no canto inferior direito da tela:

- **Ícone de lua/sol:** alterna entre modo claro e escuro.
- **Quatro círculos coloridos:** escolhem a paleta, que é aplicada aos botões principais, ao item ativo do menu e ao foco dos campos.
  - Índigo (padrão)
  - Laranja e rosa
  - Azul oceano
  - Verde floresta

Na primeira abertura, o sistema segue a preferência de claro ou escuro do sistema operacional.

## Regras de exclusão de usuários

Na tela **Usuários** (somente para técnicos), o botão **Excluir** só fica disponível quando:

- o usuário não é a própria conta de quem está logado;
- o usuário não aparece em nenhum chamado, seja como solicitante, seja como responsável;
- o usuário não tem nenhum registro no histórico.

Antes de excluir, o sistema pede confirmação. Essas regras preservam a integridade do histórico. Usuários com vínculos precisam permanecer no sistema.

## Segurança

- As senhas são guardadas como **SHA-256 com sal aleatório**, calculado pela Web Crypto API do navegador. Não há senhas em texto puro no armazenamento.
- Todo texto digitado é escapado antes de ser exibido, o que impede a execução de código HTML ou scripts inseridos nos campos.
- As telas e ações são protegidas por perfil, tanto no menu quanto na lógica do sistema.

**Importante:** como tudo roda no navegador, esta versão é adequada para demonstração, estudo e uso local. Ela não oferece a segurança de um sistema em servidor: quem tem acesso ao navegador pode ler os dados. Para uso real com vários usuários, use a versão em Flask (veja abaixo).

## Navegadores compatíveis

Versões recentes do Chrome, Edge, Firefox e Safari. É necessário suporte à Web Crypto API e ao seletor CSS `:has()`.

## Limitações conhecidas

- Os dados não são compartilhados entre usuários nem entre dispositivos.
- Não há proteção contra CSRF nem limite de tentativas de login, porque não existe servidor.
- Não há recuperação de senha. Um técnico pode cadastrar outro usuário com nova senha inicial, mas não pode redefinir a senha de quem já existe.
- Não há edição de chamados, comentários ou anexos.
- Não há tela para técnicos alterarem o próprio perfil ou o de outras pessoas.

## Redefinir os dados

Para voltar aos dados de exemplo, abra as ferramentas do desenvolvedor do navegador (F12), vá até a aba **Application** (Chrome/Edge) ou **Armazenamento** (Firefox), apague a chave `chamados-app-v1` e recarregue a página.

## Versão em Python/Flask

O projeto também tem uma versão servidor, em Python com Flask e SQLite, no arquivo `chamados-projeto.zip`. Ela tem banco de dados real, sessões no servidor, testes automatizados com pytest e as mesmas regras de negócio. Para usá-la, leia o `README.md` que está dentro do zip.
