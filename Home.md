inputs para predicao

- id consulta - é setado ou geramos do nosso lado? ou os dois?
- ID paciente
- datetime agendamento
- datetime consulta
- idade / data de nascimento
- sexo -- talvez, por enquanto nao
- endereço: Ideal: CEP, mas da para receber CidadePaciente, bairro, estado
- tipo de convenio - opcional
- unidade de atendimento, com info de endereço
- especialidade
- inputs para acerto da predicao

Essencialmente Id da consulta e status


***


4 tabelas:
- tabela de consultas -> que vai ser gerada po salvamento das predições
- tabela de treinamento -> tabelona carregada do Toninho + tabela de pré-processamento após o tratamento
- tabela de pré-processamento -> salvar os dados que chegaram antes de processar na api de training (antes da tabela de treinamento)
- tabela dos modelos -> vincular os modelos com suas métricas



***

Itens a fazer no geral
* Conectar o front-end com as APIs
* Criar um container público com a API Gateway com o Kong e conectar com os serviços
* Utilizar os containers de Kong, Kong Management e PostgreeSQL
* Criar as tabelas de pré-processamento, tabela de consultas e tabela de treinamento
* Passar todas as imagens para o Azure Container Registry
* Mudar as nomenclaturas dos containers, migrando os atuais para os novos
* Refazer o ambiente dos containers, para serem acessados somente internamente
* Modificar o desenho da arquitetura
* Escrever a parte de infra no artigo e começar o Read The docs (gitbook)
