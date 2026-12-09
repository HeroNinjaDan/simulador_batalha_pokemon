# Plano de refatoração arquitetural

## Objetivo

Separar o simulador em camadas, casos de uso, repositórios e serviços com responsabilidades claras, tornando o código mais legível, testável e fácil de evoluir. A refatoração preservará as funcionalidades, regras de batalha e fluxos visíveis ao usuário.

Este documento define a sequência de trabalho. Nenhuma alteração de comportamento ou de balanceamento faz parte do plano.

## Arquitetura de destino

```text
TrabalhoFinalLp3.WinForms
    Forms e apresentação
             ↓
TrabalhoFinalLp3.Application
    Casos de uso e contratos
       ↓                 ↓
TrabalhoFinalLp3.Domain  contratos de persistência
    Modelos e regras              ↑
                    TrabalhoFinalLp3.Infrastructure
                    SQL Server LocalDB e recursos de mídia

TrabalhoFinalLp3.Tests → Domain e Application
```

As dependências apontam para dentro: o domínio não conhece WinForms, SQL Server, arquivos de mídia ou infraestrutura. A camada de aplicação coordena os casos de uso por meio de contratos. A infraestrutura implementa esses contratos. A interface chama casos de uso e apresenta seus resultados.

### Componentes previstos

- **Domain:** estado da partida, Pokémon e habilidades em modelos independentes da tela; regras puras de dano, efetividade, ordem dos turnos, atributos e efeitos.
- **Application:** casos de uso como carregar opções de Pokémon, obter habilidades disponíveis, preparar equipes e executar o turno escolhido; contratos de repositório e de saída necessários aos casos de uso.
- **Infrastructure:** repositórios SQL para `Pokemon.mdf` e adaptadores para recursos externos, como arquivos de áudio e imagem, se forem necessários aos casos de uso.
- **WinForms:** formulários, controles, navegação e apresentação de mensagens. Não contém SQL nem cálculos de batalha.
- **Tests:** testes automatizados das regras do domínio e dos casos de uso, usando implementações simuladas dos contratos quando apropriado.

Os nomes e a divisão final dos projetos podem ser ajustados durante a fase de preparação, desde que a direção das dependências e as responsabilidades sejam mantidas.

## Fases de trabalho

### Fase 1 — Registrar o comportamento atual

**Atividades**

- Mapear os fluxos de seleção, confirmação da equipe, início da batalha, execução de turnos e encerramento.
- Registrar regras e resultados observáveis que precisam continuar iguais, incluindo cálculos, estados, mensagens e consumo de usos das habilidades.
- Identificar os caminhos de acesso ao banco, mídia e arquivos usados em execução.
- Definir a configuração de testes compatível com a solução clássica e o .NET Framework 4.7.2.

**Conclusão da fase:** existe uma referência clara para comparar o comportamento antes e depois da refatoração.

### Fase 2 — Criar a estrutura da solução

**Atividades**

- Criar os projetos de domínio, aplicação, infraestrutura e testes; manter o WinForms como camada de apresentação.
- Configurar referências entre projetos conforme a arquitetura de destino.
- Atualizar os arquivos `.csproj` clássicos e a solução para compilar os novos projetos.
- Confirmar que a aplicação ainda inicia sem alterar os fluxos atuais.

**Conclusão da fase:** a solução compila com a estrutura nova, ainda sem migração ampla da lógica.

### Fase 3 — Extrair o domínio e caracterizar as regras

**Atividades**

- Criar modelos próprios para Pokémon, habilidade, ações e estado da partida; evitar usar `Label`, `NumericUpDown` e outros controles como dados de domínio.
- Extrair de `Var` as regras de atributos, dano, efetividade, efeitos de estado e ordem dos turnos.
- Substituir dependências estáticas compartilhadas por estado explícito de uma partida.
- Criar testes para as regras extraídas e comparar seus resultados com a referência da Fase 1.

**Conclusão da fase:** regras centrais podem ser testadas sem criar `Form1` nem acessar o banco, e preservam os resultados de referência.

### Fase 4 — Definir contratos e repositórios

**Atividades**

- Definir interfaces de repositório para consultas de Pokémon, habilidades e relações entre tipos.
- Definir modelos de leitura adequados à aplicação, sem expor `DataTable` para as demais camadas.
- Criar contratos para obter dados necessários ao carregamento das opções e à preparação da batalha.
- Simular os repositórios nos testes de aplicação.

**Conclusão da fase:** casos de uso podem ser testados sem depender do arquivo MDF ou do LocalDB.

### Fase 5 — Implementar a infraestrutura de dados e recursos

**Atividades**

- Mover conexão e consultas de `DataBaseManager` para repositórios concretos na infraestrutura.
- Usar consultas parametrizadas, conexões e comandos com descarte seguro e erros preservados para diagnóstico.
- Manter o mesmo banco, tabelas, critérios de seleção e dados usados pela aplicação.
- Centralizar a resolução de caminhos de imagens e sons; adaptar a reprodução de mídia por contratos quando isso ajudar a isolar a interface e permitir testes.

**Conclusão da fase:** consultas e carregamento de recursos ficam fora da interface e atendem aos contratos definidos.

### Fase 6 — Implementar os casos de uso
