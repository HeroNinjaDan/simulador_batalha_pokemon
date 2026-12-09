# Overview técnico do projeto

## O que a aplicação faz

O projeto é um simulador de batalhas Pokémon para Windows. O usuário escolhe dois Pokémon, níveis e quatro habilidades para cada um; a aplicação carrega os dados, inicia uma batalha por turnos e mostra resultados, imagens e sons.

## Tecnologias

- **C# e Windows Forms**, em um projeto clássico do Visual Studio.
- **.NET Framework 4.7.2**, definido no arquivo `.csproj`.
- **SQL Server LocalDB**, acessado com `System.Data.SqlClient`. O banco usado em execução é o arquivo local `Pokemon.mdf`.
- **Windows Media Player via COM/ActiveX** (`WMPLib` e `AxWMPLib`) para música e efeitos sonoros.
- Arquivos locais de imagem e áudio para retratos, ícones de habilidades, estados e sons.

O README menciona MySQL, mas o código usa SQL Server LocalDB. Não há um servidor MySQL configurado no projeto.

## Como os arquivos se comunicam

O aplicativo é organizado principalmente em torno da tela `Form1`: os outros módulos recebem a própria tela como argumento e leem ou atualizam seus controles.

```text
Program.Main
  └─ abre Form1
       ├─ Form1_Load → DataBaseManager → Pokemon.mdf
       ├─ seleção de Pokémon/habilidades → Sender
       │    └─ consultas ao banco e atualização dos controles da tela
       ├─ confirmação da equipe → Sender.enviador
       │    └─ carrega dados, estatísticas, habilidades, imagens e estado inicial
       └─ cliques de batalha → guarda ação e navega entre abas
            └─ Batalha.batalhar → Var (regras e estado compartilhado)
                 ├─ consultas de efetividade → DataBaseManager → Pokemon.mdf
                 └─ atualiza vida, mensagens, imagens e reprodução de áudio em Form1
```

### Arquivos principais

- [`Program.cs`](TrabalhoFinalLp3/Projeto/Classes/Program.cs): ponto de entrada. Configura o WinForms e abre `Form1`.
- [`Form1.cs`](TrabalhoFinalLp3/Projeto/Forms/Form1.cs): eventos da interface. Carrega a lista de Pokémon, encaminha seleções a `Sender`, registra as ações dos jogadores e chama `Batalha`.
- [`Form1.Designer.cs`](TrabalhoFinalLp3/Projeto/Forms/Form1.Designer.cs): definição visual gerada pelo Windows Forms, incluindo abas, controles e players ActiveX. `Form1.resx` guarda recursos associados à tela.
- [`Sender.cs`](TrabalhoFinalLp3/Projeto/Classes/Sender.cs): busca dados de Pokémon e habilidades e preenche controles da interface. Inicializa os dados usados na luta; também filtra habilidades e mostra descrições.
- [`Batalha.cs`](TrabalhoFinalLp3/Projeto/Classes/Batalha.cs): executa os turnos, resolve ataques e efeitos, espera entre mensagens e encerra a batalha quando necessário.
- [`Var.cs`](TrabalhoFinalLp3/Projeto/Classes/Var.cs): concentra estado compartilhado da partida e regras auxiliares, como cálculo de dano, efetividade de tipos, atributos, condições e barras de vida. `Sender` e `Batalha` herdam dessa classe.
- [`DataBaseManager.cs`](TrabalhoFinalLp3/Projeto/Classes/DataBaseManager.cs): monta a conexão com o LocalDB e executa consultas, retornando os resultados em `DataTable`.
- [`App.config`](TrabalhoFinalLp3/Projeto/App.config): informa a versão do runtime .NET Framework.
- [`TrabalhoFinalLp3.csproj`](TrabalhoFinalLp3/TrabalhoFinalLp3.csproj): lista os arquivos compilados, dependências, versão do framework e cópia do banco para a saída `bin/Debug`.
- `TrabalhoFinalLp3/Projeto/BD/Pokemon.mdf`: banco local. O código consulta tabelas como `Pokemon`, `Habilidades`, `Tipos`, `Nulo`, `Perde` e `Vence`.
- `TrabalhoFinalLp3/bin/Debug/`: saída pronta para execução, com banco e recursos de áudio e imagem. `imagens/` na raiz contém imagens usadas no README.

`MudaComboBox.cs` contém um controle customizado auxiliar, mas não aparece listado no `.csproj` nem é usado pelos fluxos de `Form1` analisados.

## Fluxo de uma partida

1. Ao abrir a tela, `Form1_Load` consulta os nomes na tabela `Pokemon` e preenche as listas.
2. Ao escolher um Pokémon, `Sender.MudandoPok` consulta tipos, imagem, ID e habilidades disponíveis. A seleção de uma habilidade chama `Sender.MudandoSkill` para buscar sua descrição.
3. Ao confirmar, `Sender.enviador` valida as quatro habilidades, carrega os dados de ambos os Pokémon e das oito habilidades, calcula atributos conforme nível e IV e prepara a interface da batalha.
4. Cada jogador escolhe uma das quatro ações. `Form1` guarda os índices da habilidade escolhida e muda de aba.
5. `Batalha.batalhar` determina a ordem por prioridade e velocidade, calcula acerto, dano, efetividade, efeitos e consumo de usos. `Var` mantém parte do estado e implementa cálculos auxiliares.
6. A tela exibe as mensagens e barras atualizadas. Imagens e áudios são carregados a partir de caminhos locais relativos ao diretório de execução.

## Considerações importantes

- **Banco e instruções de execução:** o projeto depende de SQL Server LocalDB e do banco `Pokemon.mdf`. O README está desatualizado ao citar MySQL; a conexão também espera encontrar o banco dentro de `bin/Debug/Projeto/BD`.
- **Caminhos de recursos:** imagens e sons são procurados com base no diretório atual do processo. Executar o programa a partir de outra pasta ou distribuir apenas o `.exe` pode impedir que esses arquivos sejam encontrados.
- **Acoplamento entre interface e regras:** `Sender`, `Batalha` e `Var` manipulam diretamente controles de `Form1`, e várias regras de batalha ficam em estado estático. Isso dificulta isolar a lógica, testar regras e iniciar partidas independentes.
- **Acesso ao banco:** as consultas concatenam os valores selecionados dentro do SQL e `DataBaseManager` captura exceções sem expor a causa. Parâmetros SQL e tratamento de erros mais explícito reduziriam riscos e facilitariam diagnosticar falhas.
- **Execução assíncrona:** a batalha usa `async void` e pausas com `Task.Delay` para sequenciar a interface. Esse formato não permite ao chamador aguardar ou observar falhas da tarefa de forma simples.
- **Compatibilidade:** a reprodução de mídia depende do componente COM do Windows Media Player, além do Windows e do framework alvo.
- **Arquivos de build:** `bin/Debug` e `obj/Debug` são artefatos de compilação presentes no repositório. Vale decidir se devem continuar versionados ou ser regenerados pelo build.
