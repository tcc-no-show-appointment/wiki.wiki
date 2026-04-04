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
* Passar todas as imagens para o Azure Container Registry ✅
* Utilizar os containers de Kong, Kong Management e PostgreeSQL ✅
* Criar um container público com a API Gateway com o Kong e conectar com os serviços ✅
* Mudar as nomenclaturas dos containers, migrando os atuais para os novos ✅
* Refazer o ambiente dos containers, para serem acessados somente internamente ✅
* Criar as tabelas de pré-processamento, tabela de consultas e tabela de treinamento ✅
* Conectar o front-end com as APIs (falta a API do feedback) ⏳

Coisas da apresentação e artigo:
* Modificar o desenho da arquitetura ⏳ (adicionar o parquet e versão final)
* Escrever o Read The docs (gitbook) ⏳

Comentários do Lara sobre a apresentação
* Retirar os slides com nossas fotos ✅
* Utilizar o objetivo no final para mostrar os resultados ⏳
* Metodologia é a história de como foi pensado, ordem cronológica, tempo verbal passado, linha do tempo ⏳
* Começou a linha do tempo, o primeiro slide de metodologia ficou meio perdido ⏳
* Documento de autorização para mencionar o hospital ou mencionar indiretamente ⏳
* Arrumar os números da imagem da arquitetura ⏳
* Metodologia dos modelos seria referencial teórico, antes da metodologia ⏳
* Ver a questão do recall ⏳
* Não falaram das variáveis de entrada e o que se espera na saída ⏳
* Qual dataset estamos usando, quantos registros tem e como funciona ⏳
* Faltou deixar a tabela no ABNT ⏳
* A tabela está meio "jogada" ⏳



Estudos futuros:
* Score do paciente de acordo com seu no-show
* Validação de modelo para ser integrado ou não ao sistema