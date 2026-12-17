# Coding Tank Mainframe - Cards & Payments

Projeto do Coding Tank da formação Cognizant GenC Mainframe em parceria com Ada Tech. Desenvolvido em equipe por @deborahleitedias, @glendadelfy e @thiglfa com o objetivo de implementar o processamento batch de um lote de compensação de um emissor de cartões, utilizando COBOL, JCL e SORT.

## Visão geral

A solução realiza a leitura, classificação, validação e processamento financeiro das transações, gerando arquivos de saída e um relatório de liquidação.

## Objetivo 

Simular o processamento de um lote de compensação de cartões, desde a entrada dos registros até a consolidação dos valores envolvidos na liquidação.

O processamento contempla:
- Leitura e classificação dos registros do lote.
- Validação estrutural e das regras de negócio.
- Separação das transações aceitas e rejeitadas.
- Cálculo dos valores de intercâmbio e tarifas.
- Consolidação das informações e geração do relatório de liquidação.

## Tecnologias utilizadas

- COBOL: Desenvolvimento dos programas de processamento.
- JCL: Definição e execução dos jobs 
- SORT: Classificação e manipulação dos registros.
- GnuCOBOL: Compilação e execução local dos programas COBOL.
- PowerShell: Execução dos scripts de submissão e consulta.
- Git e GitHub: Versionamento e colaboração no desenvolvimento.

## Fluxo de processamento

O fluxo completo é coordenado pelo CTBJOB.jcl.

1. **Alocação:** Alocação das bibliotecas e dos arquivos necessários.
2. **Carga:** Carga dos arquivos de entrada e da tabela de taxas.
3. **Classificação:** Classificação dos registros utilizando SORT.
4. **Validação:** Validação do lote pelo CTBVALID.
5. **Processamento financeiro:** Processamento financeiro pelo CTBVALOR.
6. **Consolidação:** Consolidação e geração do relatório pelo CTBLIQUI.

## Estrutura do projeto

```text
coding-tank-mainframe/
│
├── .vscode/
│   ├── settings.json
│   └── tasks.json
│
├── catalogo/
│   ├── .atrib/
│   │   └── Atributos das bibliotecas e datasets
│   │
│   ├── ALUNO.CTB.COBOL/
│   │   ├── CTBLIQUI.cbl
│   │   ├── CTBVALID.cbl
│   │   └── CTBVALOR.cbl
│   │
│   ├── ALUNO.CTB.COPY/
│   │   ├── CTBLOTE.cpy
│   │   ├── CTBREJ.cpy
│   │   ├── CTBTAXA.cpy
│   │   └── CTBVAL.cpy
│   │
│   ├── ALUNO.CTB.JCL/
│   │   ├── CTBALOC.jcl
│   │   ├── CTBCARGA.jcl
│   │   ├── CTBCOMP.jcl
│   │   ├── CTBGDG.jcl
│   │   ├── CTBJOB.jcl
│   │   └── CTBTEST.jcl
│   │
│   ├── ALUNO.CTB.LOAD/
│   │   ├── CTBLIQUI.exe
│   │   ├── CTBVALID.exe
│   │   └── CTBVALOR.exe
│   │
│   └── Datasets de entrada, saída, testes e relatórios
│
├── sistema/
│   ├── config.txt
│   ├── jes.ps1
│   ├── jobnum.txt
│   └── work/
│       └── Arquivos temporários de compilação
│
├── spool/
│   └── Logs e registros das execuções dos jobs
│
├── ENUNCIADO.txt
├── README.md
├── SUBMIT.bat
├── SUBMIT.sh
├── VER.bat
├── VER.sh
└── zapp.yaml
```

## Organização dos componentes

- **cobol/**: contém os programas COBOL responsáveis pela validação, pelo cálculo financeiro e pela geração da liquidação.
- **copybooks/**: define os layouts compartilhados pelas etapas do processamento. Deve ser mantido em sincronia com todos os programas que o utilizam.
- **jcl/**: reúne os jobs de alocação, carga, compilação, gerenciamento de versões e integração completa.
- **catalogo/**: disponibiliza as bibliotecas e os datasets utilizados pelo simulador local.
- **sistema/**: concentra a configuração do ambiente e o script de suporte ao JES.
- **spool/**: registra a saída dos jobs e os resultados das execuções.
- **SUBMIT**: scripts usados para enviar os jobs ao simulador em cada sistema operacional.
- **VER**: scripts usados para consultar o conteúdo dos datasets.

## Estrutura dos registros

O arquivo de lote utiliza registros de tamanho fixo, organizados em três tipos:

00 Lote processado sem rejeições.

04 Lote consistente, com registros rejeitados.

08 Lote recusado por inconsistência estrutural ou divergência nos totais.

16 Erro de arquivo durante o processamento.conferência.

Os layouts são definidos nos copybooks e compartilhados entre os programas.

Importante: os copybooks representam o contrato de dados entre as etapas do processamento. Alterações em seus layouts devem ser avaliadas considerando todos os programas envolvidos.


## Pré-requisitos

Para executar o projeto no ambiente local, são necessários:
- Windows, Linux ou macOS.
- Visual Studio Code.
- GnuCOBOL.
- PowerShell 7.
- Git.

No Windows, o projeto utiliza os scripts .bat para submissão e consulta dos datasets.

No Linux e macOS, são disponibilizados scripts .sh.


## Execução

### 1. Cofiguração

Clone o repositório:
git clone https://github.com/deborahleitedias/coding-tank-mainframe.git

Acesse o diretório:
cd coding-tank-mainframe

Abra o projeto no Visual Studio Code.

### 2. Preparar o ambiente

Confira o arquivo:
sistema/config.txt

Verifique as configurações do compilador COBOL, do utilitário SORT e demais parâmetros utilizados pelo simulador.

### 3. Preparar datasets

Execute o job de alocação (apenas uma vez):
.\SUBMIT.bat jcl\CTBALOC.jcl

Execute o job de gerenciamento de versões de dataset (apenas uma vez):
.\SUBMIT.bat jcl\CTBGDG.jcl

Essa etapa prepara as bibliotecas e os arquivos necessários para o processamento.

### 4. Carregar os arquivos de entrada

Execute:
.\SUBMIT.bat jcl\CTBCARGA.jcl

O job realiza a carga dos arquivos de entrada e da tabela de taxas.

### 5. Compilar os programas

Utilize o job CTBCOMP.jcl, configurando o programa desejado por meio do parâmetro SET PGM.

Compile os programas:

CTBVALID

CTBVALOR

CTBLIQUI

A compilação deve ser realizada antes da execução da integração.

### 6. Consultar os resultados

Os registros das execuções ficam disponíveis no diretório spool/.

Para consultar um dataset:
.\VER.bat ALUNO.CTB.LOTE

Substitua o nome pelo dataset que deseja consultar.

## Códigos de retorno 

O CTBVALID utiliza os seguintes códigos de retorno:

00: Lote processado sem rejeições.

04: Lote consistente, com registros rejeitados.

08: Lote recusado por inconsistência estrutural ou divergência nos totais.

16: Erro de arquivo durante o processamento.

## Ambiente de execução e limitações

Este projeto utiliza um simulador local de JES/JCL, com execução dos programas COBOL por meio do GnuCOBOL.

O ambiente reproduz parte do comportamento de um processamento batch em mainframe, permitindo desenvolver e testar os programas e jobs localmente.

Embora utilize conceitos e estruturas de JCL e processamento mainframe, o ambiente não corresponde a uma instalação real de z/OS.

Alguns recursos disponíveis no ambiente são implementações do simulador e podem apresentar diferenças em relação ao comportamento do mainframe IBM.

## Documentação adicional

O arquivo ENUNCIADO.txt contém o enunciado original do desafio e suas especificações.
