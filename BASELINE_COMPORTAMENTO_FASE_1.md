# Baseline de comportamento — Fase 1

## Finalidade e limite desta referência

Este documento registra os fluxos e as regras que a refatoração deve preservar. A referência foi levantada por inspeção estática do código atual, principalmente em `Form1.cs`, `Sender.cs`, `Batalha.cs`, `Var.cs`, `DataBaseManager.cs` e no projeto `.csproj`.

Não houve execução da aplicação nesta fase. Portanto, esta é uma referência do comportamento declarado pelo código, não um registro de validação manual em runtime. Comportamentos ambíguos ou possivelmente incorretos devem ser caracterizados antes de serem alterados; corrigi-los não faz parte da refatoração arquitetural.

## Fluxo atual

1. `Program.Main` configura o Windows Forms e abre `Form1`.
2. No evento de carregamento, `Form1` consulta os nomes na tabela `Pokemon`. Com até um Pokémon, mostra uma mensagem e encerra; caso contrário, preenche as listas dos dois jogadores.
3. Ao selecionar um Pokémon, `Sender.MudandoPok` consulta seus tipos, imagem, ID e habilidades disponíveis. A consulta de habilidades considera associação por ID ou tipo. Ao selecionar uma habilidade, `Sender.MudandoSkill` consulta sua descrição.
4. No botão de confirmação, `Sender.enviador` valida a seleção, consulta os dados dos dois Pokémon e das habilidades escolhidas, calcula atributos por nível e IV aleatório, prepara imagens, usos das habilidades, estado inicial e áudio e navega para a aba do primeiro jogador.
5. Cada jogador seleciona uma das quatro habilidades. `Form1` guarda os índices das escolhas e navega entre as abas de jogador e batalha.
6. `Batalha.batalhar` processa a ação prevista para a chamada, decide a ordem usando prioridade e velocidade (com desempate aleatório), atualiza mensagens e controles e avança o estado do turno. A batalha retorna à seleção quando ambos continuam com vida; ao chegar a zero, exibe o encerramento e volta ao menu.

## Comportamentos a preservar

### Seleção e preparação

- Existem dois participantes locais, cada um com um Pokémon, nível e quatro habilidades.
- As opções de Pokémon e habilidade vêm do banco local.
- A validação pretende impedir habilidades repetidas dentro da seleção de cada jogador.
- Ao preparar uma batalha, atributos e vida são calculados com base nos dados do Pokémon, no nível informado e em IV sorteado. O intervalo de IV usado é 1 a 31.
- Imagens e áudio selecionados são carregados de arquivos locais; a música de batalha é escolhida aleatoriamente entre as faixas disponíveis e configurada para repetir.

### Regras de batalha

- A categoria da habilidade diferencia efeitos, ataque físico e ataque especial (`Categoria` 0, 1 e 2 no código).
- A ordem considera prioridade da habilidade, velocidade do Pokémon e sorteio em caso de empate.
- Ataques consideram chance de acerto, categoria, poder, atributos, modificadores de atributo, STAB, efetividade de tipo, crítico e variação aleatória de dano.
- A efetividade de tipos é consultada nas tabelas `Nulo`, `Perde` e `Vence`.
- Habilidades podem aplicar efeitos e condições de estado, incluindo mudanças de ataque/defesa, cura, queimadura, sono, paralisia e remoção de efeitos negativos.
- Há limite de estágios de atributo de -6 a +6. As habilidades têm quantidade de usos; a interface desabilita a ação quando o contador chega a zero.
- Estados e dano residual participam do processamento dos turnos. Mensagens, pausas de apresentação, imagens de estado e sons fazem parte da experiência atual.

Não se deve usar esta lista para corrigir regras que pareçam divergentes dos jogos Pokémon. A paridade aqui é com o simulador existente.

## Dependências e ambiente técnico

- Solução Visual Studio clássica com um projeto WinForms de estilo antigo, incluindo arquivos explicitamente no `.csproj`.
- Alvo de compilação: **.NET Framework 4.7.2**; a solução declara Visual Studio 16.
- Persistência: `System.Data.SqlClient` com SQL Server LocalDB, anexando `Pokemon.mdf`. O código pressupõe o arquivo em `bin/Debug/Projeto/BD` e deriva o caminho do diretório atual.
- Tabelas consultadas pelo código: `Pokemon`, `Habilidades`, `Tipos`, `Nulo`, `Perde` e `Vence`.
- Mídia: Windows Media Player por referências COM `WMPLib` e `AxWMPLib`; há também dependência de imagens e arquivos de áudio locais.
- Não foi localizado projeto de testes, `packages.config` ou referência `PackageReference` no projeto atual.

### Diretriz para a futura configuração de testes

Ao criar a estrutura de testes, o alvo compatível com as bibliotecas atuais é .NET Framework 4.7.2. A escolha do framework e do adaptador de testes deve ser confirmada no ambiente de build disponível (Visual Studio/MSBuild, .NET Framework Developer Pack e suporte a testes instalado). Os testes de domínio e aplicação devem evitar dependência de LocalDB, WinForms e COM; testes de integração com o banco ficam separados e usam uma cópia controlada do banco.

## Restrições observadas que afetam a refatoração

- `Sender`, `Batalha` e `Var` recebem ou manipulam controles de `Form1`, misturando apresentação, orquestração, dados e regras.
- `Sender` e `Batalha` herdam de `Var`; `Var` mantém diversos campos estáticos para estado da partida. A extração precisa preservar o estado por partida e a ordem dos eventos.
- A batalha usa `async void` e `Task.Delay`; a sequência de atualizações da interface e o momento de habilitar controles devem ser preservados ao migrar para operações aguardáveis.
- `DataBaseManager` captura qualquer exceção e retorna `null`. Chamadores então assumem resultados existentes e acessam linhas/colunas diretamente. Ao explicitar erros, é preciso definir tratamento na fronteira da aplicação sem converter falhas em resultados de jogo diferentes.
- Consultas interpolam valores no texto SQL. A parametrização pode ser introduzida sem alterar os critérios de busca ou o conteúdo retornado.
- Caminhos de banco, imagem e áudio dependem do diretório de execução e da estrutura `bin/Debug`; isso deve ser caracterizado antes de mover ou empacotar recursos.
- O README descreve MySQL, mas a conexão implementada é SQL Server LocalDB.

## Fora do escopo desta fase

- Alterações de código de produção, banco de dados ou interface.
- Correção de fórmulas, validações, mensagens ou regras de jogo.
- Criação ou execução de testes automatizados.
- Migração dos arquivos existentes para novos projetos.

## Critério de saída

O fluxo atual, os comportamentos observáveis, as dependências técnicas e as restrições relevantes estão documentados para orientar as próximas fases. Este baseline deve ser atualizado apenas se uma investigação posterior revelar um comportamento atual importante que não esteja registrado.
