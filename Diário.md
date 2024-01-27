# 01/01/2024 - Antes do início do projeto
* Já existia uma instalação do jFinanças Pessoal 2015 e diversos anos de registros criados na aplicação
* O jFinanças é uma aplicação totalmente local e não recebe mais suporte ou atualizações

# 02/01/2024 - Ideia e desafios
* Desenvolver uma skill para Alexa que responda inicialmente questões como:
  * Alexa, qual o saldo da minha conta?
  * Alexa, tenho contas para pagar?
  * Alexa, tenho valores a receber?
* Desafios:
  * Como criar uma skill para a Alexa?
  * Como acessar o banco de dados do jFinanças e filtrar informações relevantes?
  * Como enviar essas informações locais para a AWS, para ser utilizada pela Alexa?

# 03/01/2024 - Acessando o banco de dados do jFinanças
* O jFinanças usa um banco de dados Firebird embarcado (embedded)
* Foi necessário instalar o servidor Firebird 2.5
* O arquivo do banco de dados se encontra na pasta `C:\Users\<username>\AppData\Local\Cenize\jFinanças Pessoal 2015`
* Utilizando o DBeaver foi possível conectar ao banco de dados com usuário e senha padrão do Firebird
* Criação das consultas para saldos, contas a receber, contas a pagar, transferências programadas, etc

# 04/01/2024 - Planejamento
* Será necessário criar uma aplicação local para:
  * Acessar o banco de dados sempre que o jFinanças for fechado
  * Efetuar as consultas
  * Enviar os resultados para a nuvem
* Será necessário criar uma infraestrutura na AWS para:
  * Armazenar os resultados
  * Consultar os resultados através de Skill da Alexa

# 05/01/2024 - Agendamento da execução do app local
* Um app local será criado para ler o banco de dados e enviar para a AWS
* Esse app precisa ser executado toda vez que o jFinanças for encerrado
  * Habilitado a `Auditoria de acompanhamento de processos` no Editor de Política de Grupo Local dentro de `Config. computador / Config. Windows / Config. Segurança / Políticas locais`
. * No Visualizador de Eventos, em `Logs do Windows / Segurança` é possível filtrar os eventos com `Id. do Evento`4689 (Process Termination), sendo possível saber quando o jFinanças foi fechado.
  * No Agendador de tarefas, é possível criar uma tarefa baseada no evento acima. Ref: https://www.techtutsonline.com/run-a-script-when-a-program-is-launched-or-closed-in-windows/
  * Um xml para importar o agendamento foi criado

# 06/01/2024 - Aplicação em Kotlin
* Aplicação em Kotlin com Spring Boot
* Dependências incomuns necessárias:
  * jaybird
  * hibernate-community-dialects
* Variáveis de ambiente:
  * JFIN_DBUSER
  * JFIN_DBPASSWORD
  * JFIN_DBPATH
* O application.properties foi trocado pelo application.yaml devido à codificação UTF-8 suportada neste último, necessária para a variável JFIN_DBPATH

# 07/01/2024 - Conexão com o banco
* Criação das entities e repositories
* Conexão somente leitura feita com sucesso

# 08/01/2024 - Testes SQL
* Consultas para mostrar os saldos das contas usando **Specification**
  * QueryByExample não atendeu pois não suporta <= dentre outros
  * QueryDsl não atendeu por problemas de compatibilidade ou configuração com o Kotlin
  * Specification funcionou adequadamente

# 10/01/2024 - Configurando ambiente e conta
* A Skill será criada em uma conta própria da AWS, para ter mais controle dos recursos utilizados
* Integrar o developer console com a conta AWS. Ref: https://www.adrianmilne.com/alexa-skill-part-1-create-java-lambda/
  1. Criar a lambda e o banco de dados
  2. Deploy para a AWS com Terraform e AWS CLI
  3. Link da Skill (developer console) com a Lambda (AWS)
* Instalação AWS CLI
  * Criação de conta AWS
  * Configuração das credenciais como variáveis de ambiente AWS_ACCESS_KEY_ID e AWS_SECRET_ACCESS_KEY
* Instalação Terraform
  * Adicionado caminho do Terraform à variável PATH

# 11/01/2024 - Dynamo Tables
* Criação das 2 tabelas, uma para saldo e uma para lançamentos futuros (previsões)
  * AlexaJFinancasSaldo, chave: usuário, ordenação: tipo da conta + nome da conta
  * AlexaJFinancasPrevisoes, chave: usuário, ordenação: vencimento + tipo do lançamento

# 12/01/2024 - Dynamo entities
* Criação das 2 entities do dynamo
* Dependência adicionada: SDK Dynamo AWS para Kotlin
  * A SDK para Kotlin não possui o mapeamento de objeto para tabela, sendo necessário fazer manualmente

# 14/01/2024 - Coroutines
* SDK da AWS para Kotlin é 100% assíncrona
* Criação do repository e testes com coroutines

# 15/01/2024 - Repository Dynamo - Save
* saveAll, respeitando o limite de 25 para cada batchWrite

# 17/01/2024 - Repository Dynamo - Delete
* deletePartition, para apagar todos os registros antes de inserir um novo lote atualizado

# 18/01/2024 - View
* criação de uma notificação visual no sistema para avisar que o processo está rodando

# 19/01/2024 - Organização
* Finalizado todos os testes e aprendizados, hora de refinar os requisitos
* O projeto foi organizado e o tratamento de exceções efetuado
* Os requisitos foram escritos em TODOs

# 20/01/2024 - Finalização parte desktop
* Os jobs para atualizar saldo e contas a pagar/receber foram concluídos

# 21/01/2024 - Versão 1.0.0 do app desktop
* Jar: alexa-jfinancas-sync-1.0.0.jar
* O jar deve rodar silenciosamente, fiz um script de inicialização através de trigger de evento
* Há a possibilidade de eliminar a dependência da instalação do servidor Firebird usando o banco de dados 'embedded', exemplo: https://github.com/mrotteveel/jaybird-embedded-example/blob/master/README.MD
* Provavelmente os arquivos dentro da pasta de instalação do jFinanças já são suficientes para a configuração
* Entretanto não tive sucesso nas tentativas; Outro tutorial: https://firebirdsql.org/rlsnotesh/install2-win32-embed.html

# 24/01/2024 - Lambda
* Primeiramente não consegui entender como configurar o Spring para o tipo de Lambda que a Skill exige
* Sites para leitura:
  * https://howtodoinjava.com/aws/amazon-alexa-custom-skill-tutorial/
  * https://www.adrianmilne.com/alexa-skill-part-1-create-java-lambda/
  * https://docs.spring.io/spring-cloud-function/docs/current/reference/html/aws-intro.html
  * https://medium.com/@cancerian0684/creating-aws-lambda-in-kotlin-using-spring-cloud-function-7da2dbf3ccb4
  * https://www.zup.com.br/blog/aws-lambda-snapstart
* Testando a lambda
  * Usando evento no formato: https://developer.amazon.com/en-US/docs/alexa/custom-skills/request-and-response-json-reference.html#request-format
  * Também já tem os formados de eventos da alexa salvos na aws
* Foi preciso buildar 'fat jar': https://sulangsss.github.io/2018/09/26/Java/Maven/Kotlin-Configuration/
* Posteriormente é preciso colocar o APPLICATION_ID na lambda (campo event_source_token)

# 25/01/2024 - SKill
* Criação da Skill. Documento com prints para reproduzir a criação.
* Obtive o Skill ID para usar na lambda.
  * a primeira coisa foi configurar o ID da skill na aplicação lambda e na infra da lambda
  * depois, o inverso, configurar o arn da lambda na skill (só é possível após deploy da lambda já com o id da skill, pois ao salvar a skill ele confirma se a lambda está autorizada)
* Na skill, comecei a desenhar o interaction model (json disponivel na pasta assets)
* Permissões garantidas na skill:
  * Skills Personalization
  * PIN Confirmation Optional
* Teste com sucesso entre skill e lambda
* Para que haja um diálogo, a lambda precisa responder com 'askSpeech', pois responder com 'tellSpeech' finaliza a sessão.

# 26/01/2024 - Skill SDK 2.0
* Alterei a versão da sdk alexa para 2.0
* A nova versão vai permitir o uso do Spring
* Fiz a alteração da sdk e novos testes
  * Ainda preciso identificar o perfil do usuário
* Sites de referência:
  * https://developer.amazon.com/en-US/docs/alexa/alexa-skills-kit-sdk-for-java/migration-guide.html
  * https://github.com/alexa/alexa-skills-kit-sdk-for-java/tree/2.0.x/ask-sdk-core/src/com/amazon/ask/dispatcher/request/handler/impl
* Para usar o Spring:
  * https://spring.io/projects/spring-cloud-function
  * https://cloud.spring.io/spring-cloud-static/spring-cloud-function/3.0.1.RELEASE/reference/html/aws.html
  * https://spring.io/blog/2018/09/11/kotlin-support-in-spring-cloud-function