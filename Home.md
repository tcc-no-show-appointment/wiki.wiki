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
- tabela de treinamento -> tabelona carregada do Toninho
- tabela de pre-processamento -> salvar os dados que chegaram antes de processar na api de training (antes da tabela de treinamento)
- tabela dos modelos -> vincular os modelos com suas métricas
