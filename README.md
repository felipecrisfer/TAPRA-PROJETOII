# TAPRA – Projeto II | Monitoramento e Análise de Chamados de TI

## Sobre o projeto

O **TAPRA – Projeto II** consiste no desenvolvimento de uma solução para processamento, organização e análise de dados relacionados ao gerenciamento de chamados de suporte de TI.

O projeto utiliza serviços da plataforma Microsoft Azure e Python para automatizar a integração de dados, permitindo que as informações sejam utilizadas em dashboards para acompanhamento de indicadores e análise do desempenho operacional.

A solução contempla três visões de análise, reunidas em um conjunto integrado de dashboards, proporcionando uma visão geral dos chamados e dos resultados da operação.

## Objetivos

- Automatizar a transferência e atualização dos dados entre bancos de dados.
- Organizar informações relacionadas aos chamados de TI.
- Acompanhar o desempenho dos analistas e das filas de atendimento.
- Monitorar indicadores de SLA e satisfação dos clientes.
- Disponibilizar informações por meio de dashboards para apoiar a análise e a tomada de decisões.

## Arquitetura e funcionamento

A aplicação utiliza Azure Functions para executar automaticamente o processo de integração dos dados.

O fluxo implementado contempla:

1. **Conexão com a origem:** acesso ao banco de dados de origem utilizando Python e PyODBC.
2. **Leitura dos dados:** consulta às tabelas do esquema `itsm`.
3. **Transferência:** leitura dos registros em lotes de até 1.000 linhas.
4. **Validação:** identificação de registros já existentes para evitar duplicações.
5. **Carga no destino:** inserção dos novos registros no banco de dados de destino.
6. **Atualização dos dashboards:** utilização dos dados organizados para análise dos indicadores.

A execução da carga é programada diariamente, às 03h00, por meio de um Timer Trigger do Azure Functions.

## Tecnologias utilizadas

- **Python:** linguagem utilizada no desenvolvimento da aplicação.
- **Microsoft Azure Functions:** execução automatizada do processo de integração.
- **Azure SQL / SQL Server:** conexão e manipulação dos bancos de dados.
- **PyODBC:** comunicação entre a aplicação Python e os bancos de dados.
- **ODBC Driver 18 for SQL Server:** driver utilizado nas conexões.
- **GitHub Actions:** ambiente de automação e acompanhamento dos workflows do repositório.
- **Dashboards:** visualização e análise dos indicadores operacionais.

## Dashboards

Os dashboards estão organizados em um conjunto integrado, dividido em três visões complementares.

### 1. Visão geral dos chamados

Apresenta o panorama dos chamados registrados e sua evolução ao longo do período analisado.

Principais indicadores:
- Total de chamados.
- Chamados por status: concluídos, abertos e em andamento.
- Quantidade de chamados abertos por mês.
- Comparativo entre chamados abertos e concluídos.
- Filtros por categoria, analista e cliente.

![Dashboard de visão geral](assets/dashboard-geral.png)

### 2. Análise de desempenho operacional

Permite acompanhar a distribuição dos chamados entre os analistas, clientes e categorias.

Principais indicadores:
- Chamados concluídos por analista.
- Chamados concluídos e pendentes por analista.
- Total de chamados por cliente.
- Distribuição dos chamados por categoria.
- Tempo médio de resolução por analista.
- Distribuição dos chamados por fila.
- Tabela comparativa de desempenho dos analistas.

![Dashboard de desempenho operacional](assets/dashboard-operacional.png)

### 3. Análise de SLA e satisfação

Apresenta indicadores relacionados ao cumprimento dos prazos de atendimento e à satisfação dos solicitantes.

Principais indicadores:
- Chamados dentro e fora do SLA.
- Percentual de cumprimento do SLA.
- Tempo médio de resolução.
- CSAT médio.
- Média de chamados por dia.
- Evolução mensal do SLA e CSAT.
- Distribuição do SLA por prioridade.
- Quantidade de chamados por dia da semana.

![Dashboard de SLA e satisfação](assets/dashboard-sla.png)

## Estrutura do banco de dados

A aplicação realiza a integração das seguintes tabelas do esquema `itsm`:

| Tabela | Descrição |
|---|---|
| categoria | Categorias dos chamados |
| cliente_organizacao | Organizações e clientes |
| fila | Filas de atendimento |
| sla | Configurações de SLA |
| analista | Dados dos analistas |
| solicitante | Dados dos solicitantes |
| chamado | Registros dos chamados |
| chamado_sla | Informações de SLA dos chamados |
| chamado_status_historico | Histórico de status |
| csat_avaliacao | Avaliações de satisfação |

## Como executar o projeto

### Pré-requisitos

- Python instalado.
- Azure Functions Core Tools.
- Microsoft ODBC Driver 18 for SQL Server.
- Acesso aos bancos de dados de origem e destino.

### Instalação

Clone o repositório:

```bash
git clone https://github.com/felipecrisfer/TAPRA-PROJETOII.git
```

Entre na pasta do projeto:

```bash
cd TAPRA-PROJETOII
```

Instale as dependências:

```bash
pip install -r requirements.txt
```

### Configuração das variáveis de ambiente

Configure as credenciais de conexão dos bancos de dados por meio das seguintes variáveis:

**Banco de origem:**
- `HOST`
- `DATABASE`
- `USER`
- `PASSWORD`

**Banco de destino:**
- `DEST_HOST`
- `DEST_DATABASE`
- `DEST_USER`
- `DEST_PASSWORD`

As credenciais devem ser armazenadas em configurações locais ou variáveis de ambiente seguras. Não compartilhe senhas ou arquivos com informações sensíveis no repositório.

### Execução local

Após configurar o ambiente e as conexões, execute:

```bash
func start
```

A Azure Function será inicializada e poderá executar conforme a configuração do gatilho de tempo.

## Automação e integração contínua

O projeto possui workflows configurados no GitHub Actions para acompanhamento da automação do repositório.

Acesse:

[GitHub Actions – TAPRA Projeto II](https://github.com/felipecrisfer/TAPRA-PROJETOII/actions)

## Integrantes

- Robertha Rezende
- Felipe Cristian Fernandes
- Vinicius Arthur Quandt

## Repositório

[GitHub – TAPRA-PROJETOII](https://github.com/felipecrisfer/TAPRA-PROJETOII)

---

**Projeto acadêmico desenvolvido para a disciplina de TAPRA – 2026.**


