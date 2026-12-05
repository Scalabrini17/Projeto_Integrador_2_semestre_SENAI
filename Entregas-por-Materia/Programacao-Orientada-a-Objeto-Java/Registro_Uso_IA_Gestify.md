# Registro de utilização de inteligência artificial

**Projeto:** Gestify – Sistema de Gerenciamento Empresarial  
**Finalidade:** Projeto Integrador – registro acadêmico de transparência  
**Período documentado:** 2 a 5 de dezembro de 2026 (desenvolvimento Java e documentação)  
**Ferramenta de IA:** ChatGPT, da OpenAI  
**Responsável humano:** estudante responsável pelo desenvolvimento e pela validação do Gestify  
**Data de consolidação:** 5 de dezembro de 2026

## 1. Escopo e metodologia do registro

Este documento registra a utilização de IA no desenvolvimento do Gestify, incluindo as solicitações realizadas, os resultados gerados, a revisão dos resultados e as decisões humanas. É independente do README técnico do sistema e não constitui uma declaração de desenvolvimento integralmente independente de IA.

A IA foi utilizada como assistente de aprendizagem, desenvolvimento, diagnóstico, revisão técnica e documentação. O estudante definiu o problema, o escopo e as regras de negócio, elaborou os atributos iniciais dos Models e os formulários no NetBeans, forneceu um projeto Java de referência e integrou e testou os códigos em seu ambiente. A IA produziu parte substancial do código, incluindo complementação dos Models, Controllers, interfaces CRUD, DAOs, exceções, conexão, scripts SQL e lógica de integração das Views. Também propôs soluções e melhorias, que foram submetidas à avaliação do estudante.

**Critério de registro dos prompts:** trechos entre aspas identificados como literais foram transcritos de mensagens disponíveis, preservando inclusive a redação original. Os prompts identificados como síntese representam o conteúdo recuperado das conversas iniciais, não uma transcrição exata. O registro agrupa interações relacionadas e não pretende reproduzir integralmente todas as mensagens.

**Critério de revisão:** distingue-se a análise ou os testes relatados pela IA da validação funcional declarada pelo estudante. A confirmação de funcionamento pelo estudante não implica aprovação individual de cada linha de código ou execução de todos os cenários sugeridos.

**Evidências de referência:** histórico das conversas de desenvolvimento; arquivos Java originalmente fornecidos; pacotes Gestify_Etapa1.zip, Gestify_Etapa2.zip e Gestify_Etapa3.zip; arquivos de integração; GestifyCopy.zip (revisão técnica); GestifyZip.zip (versão final); README.md gerado na etapa de documentação. Nenhuma credencial privada é reproduzida neste registro.

## 2. Planejamento, arquitetura e implementação inicial

### R01 – Estudo da arquitetura e definição do escopo

**Prompt (síntese):** analisar o projeto Java de consultores fornecido como referência e explicar MVC, CRUD e DAO; utilizar sua organização e seu nível de complexidade para implementar o Gestify.

**Resultado da IA:** explicação da separação entre Model, View, Controller e persistência; identificação das interfaces CRUD como contratos e dos DAOs como implementações JDBC. Proposta de arquitetura em camadas, sem introduzir frameworks ou padrões desnecessários.

**Revisão e decisão humana:** o estudante forneceu os 13 arquivos Java de referência, optou por manter a implementação compatível com o conteúdo acadêmico e definiu o PostgreSQL como única forma de persistência, descartando a alternativa de armazenamento em TXT do exemplo.

**Evidência:** arquivos do sistema de consultores e estrutura de pacotes adotada na versão final do Gestify.

### R02 – Modelagem das entidades e do banco de dados

**Prompt (síntese):** implementar as funcionalidades previstas a partir dos Models e Views elaborados pelo estudante, preservando atributos e componentes existentes; utilizar PostgreSQL e relacionar funcionários a registros de ponto e caixas a movimentações.

**Resultado da IA:** complementação dos Models com construtores, getters, setters e métodos auxiliares; sugestão de unificar EntradaCaixa e SaidaCaixa em RegistroCaixa; geração dos scripts de criação do banco e das cinco tabelas, com chaves primárias, estrangeiras e restrições de dados.

**Revisão e decisão humana:** o estudante definiu os atributos iniciais e as funcionalidades dos módulos, aceitou a unificação dos registros de caixa e manteve os tipos simples utilizados em aula (String para datas nos Models e double para valores). A regra de estoque baixo, com limite de oito unidades, foi fornecida no planejamento humano.

**Evidência:** Models originais, Gestify_Etapa1.zip e scripts SQL presentes em GestifyZip.zip.

### R03 – Produtos, estoque e conexão JDBC

**Prompt (síntese):** implementar o cadastro de produtos, consulta, edição, entradas e saídas de estoque e alerta de estoque baixo; orientar a integração da View e a configuração da dependência JDBC no projeto Maven.

**Resultado da IA:** geração de ProdutoController, IProdutoCRUD, ProdutoDAOBanco, ProdutoInvalidoException, ConexaoBD e código de integração da View; consultas parametrizadas, validações e proteção contra estoque negativo. Orientação sobre o pom.xml, a conexão ao PostgreSQL e o uso do ID vazio para novo cadastro.

**Revisão e decisão humana:** o estudante integrou o código ao NetBeans, configurou a conexão, identificou a dificuldade de cadastro ao informar um ID ainda inexistente e confirmou o funcionamento após seguir a orientação. Manteve a interface gráfica que havia elaborado.

**Evidência:** Gestify_Etapa1.zip, Integracao_CadastroProduto.txt e confirmações de funcionamento na conversa. O resultado de testes dessa etapa contém 14 verificações aprovadas em DAO de teste.

## 3. Ajustes de produtos e módulo de funcionários

### R04 – Consulta e edição de produtos

**Prompt (literal, sobre a listagem):** “O botão de listar ele aparece todos os produtos. Seria melhor que ele funcionasse da seguinte forma. Quando clicar em listar sem ter nenhum id no campo ele vai aparecer todos os produtos já cadastrados no banco, porém quando o usuário colocar um id no campo e clicar em listar aparecerá somente as informações daquele produto em especifico”

**Resultado da IA:** orientação para acrescentar o botão Editar e vincular o evento à consulta que preenche os campos; alteração de listar() para usar controller.listar() quando o ID estiver vazio ou controller.buscar(id) quando preenchido. O alerta de estoque baixo foi preservado.

**Revisão e decisão humana:** o estudante solicitou as duas melhorias de usabilidade, confirmou o trecho a substituir mediante captura de tela, aplicou a alteração e informou que a primeira tela estava resolvida. A edição e a listagem passaram a ter funções distintas.

**Evidência:** conversa sobre o botão Editar, prompt de listagem e CadastroProduto.java da versão final.

### R05 – Funcionários e registro de ponto

**Prompt (literal):** “Certo, agora sim tudo resolvido na primeira tela vamos para as proximas”

**Resultado da IA:** geração dos Controllers, interfaces CRUD, DAOs, exceções e integrações do cadastro de funcionários e do registro de ponto; validações de datas, jornada e salário; geração automática de data e hora do ponto; filtros pelo ID do funcionário e pelo ID do registro.

**Revisão e decisão humana:** o estudante prosseguiu após validar produtos, integrou as novas classes e adaptou as Views no NetBeans. Confirmou: “Deu tudo certo podemos passar para a proxima etapa”. A IA propôs o horário automático e a preservação dos registros de ponto, sem acrescentar cálculo de horas ou bloqueios de registros consecutivos não previstos no escopo.

**Evidência:** Gestify_Etapa2.zip e arquivos de integração das duas Views. O relatório de testes da etapa registra 21 verificações aprovadas com DAOs de teste.

## 4. Caixa e regras de negócio financeiras

### R06 – Cadastro de caixa e movimentações financeiras

**Prompt (literal):** “Deu tudo certo podemos passar para a proxima etapa”

**Resultado da IA:** geração de CaixaController, RegistroCaixaController, interfaces CRUD, DAOs, exceções e integração das telas. Implementação de uma transação JDBC para atualizar o saldo e inserir o registro em conjunto, utilizando commit e rollback. Validação de valores e bloqueio de saídas superiores ao saldo. A primeira versão propôs seleção do caixa via JOptionPane.

**Revisão e decisão humana:** o estudante manteve o escopo financeiro do planejamento, mas posteriormente decidiu modificar as duas interfaces para padronizar a apresentação e controlar diretamente o ID do caixa. A solução por transação e a proteção do saldo foram mantidas no código final.

**Evidência:** Gestify_Etapa3.zip, RegistroCaixaDAOBanco.java e relatório com 22 verificações aprovadas em DAOs de teste. Esses testes não constituem comprovação isolada de rollback em uma instância real do PostgreSQL.

### R07 – Padronização do cadastro de caixa

**Prompt (literal):** “Vamos fazer o seguinte para o Cadastro de Caixa eu vou arrumar os nomes dos botões e vou colocar um JTextArea para listar os caixas e aí eu te mando novamente o arquivo da view para podermos fazer a implementação de maneira coerente com as outras”

**Resultado da IA:** adaptação do código de integração aos novos botões e à área de texto; listagem geral ou individual por ID, bloqueio da edição direta do saldo após cadastro ou consulta. A primeira versão enviada pelo estudante foi identificada como desatualizada; a versão salva foi utilizada na integração.

**Revisão e decisão humana:** o estudante decidiu alterar o design, renomeou os componentes e adicionou JTextArea pelo NetBeans. Após perceber que não havia salvado o formulário, enviou a versão atualizada. O código manual foi adaptado sem substituir o layout gerado pelo editor gráfico.

**Evidência:** CadastroCaixa(1).java, CadastroCaixa(2).java e Integracao_CadastroCaixa_Atualizado.txt.

### R08 – Seleção do caixa e preservação do histórico

**Prompts (literais, trechos):** “vou adicionar aqui um JTextArea no Registro de entrada e saída de caixa para poder aparecer as informações do regsitro assim como os outros” e “vou adicionar uma JTextField para poder informar o id do caixa”. O estudante também declarou: “Não coloquei botão de editar por se tratar de um registro, não pode ser editado, isso seria uma regra de négocio”.

**Resultado da IA:** remoção da seleção por JOptionPane; integração de txtIdCaixa, btnListar e jTextArea1; filtros por ID do registro e do caixa; manutenção do ID automático, data e hora automáticas e ausência de operações de alteração ou exclusão do histórico pela aplicação.

**Revisão e decisão humana:** o estudante criou os novos componentes, determinou que o caixa deveria ser escolhido diretamente e explicitou a regra de não editar registros. Após integrar e testar, informou que tudo estava funcionando. A IA sugeriu o estorno como evolução futura, sem implementá-lo.

**Evidência:** ResgistroEntradaSaidaCaixa.java enviado pelo estudante, Integracao_RegistroCaixa_Atualizado.txt e RegistroEntradaSaidaCaixa.java na versão final.

## 5. Navegação, revisão e documentação

### R09 – Menu principal e navegação entre interfaces

**Prompt (literal):** “Tudo funcionando, podemos ir para a proxima etapa”

**Resultado da IA:** proposta de componentes do MenuPrincipal e código de navegação a partir da TelaInicial; uso de JFrame, setVisible(), dispose(), WindowAdapter e um método comum abrirTela(JFrame tela). Orientação para definir a classe principal no Maven.

**Revisão e decisão humana:** o estudante manteve a abordagem de múltiplos JFrames e criou o menu pelo NetBeans conforme a divisão de trabalho. Após integrar a lógica e conectar as telas, confirmou: “Perfeito funcionou perfeitamente”.

**Evidência:** Integracao_Navegacao.txt, MenuPrincipal.java, MenuPrincipal.form, TelaInicial.java e pom.xml da versão final.

### R10 – Revisão técnica da versão integrada

**Prompt (síntese):** após a proposta de revisão final, o estudante enviou GestifyCopy.zip para análise da versão em funcionamento.

**Resultado da IA:** parecer sobre arquitetura, POO, persistência, transações e regras de negócio; identificação de senha no código-fonte, ausência de scripts SQL no ZIP, listener vazio de Listar e erro de nomenclatura de uma View. A IA relatou compilação de 33 arquivos Java com Java 21 e 54 verificações aprovadas (21 de funcionários/ponto, 22 de caixa e 11 de navegação).

**Revisão e decisão humana:** o estudante disponibilizou a versão integrada para revisão e posteriormente enviou versão com scripts SQL, configuração de credenciais e nome de classe corrigido. Optou por não expandir o escopo com novos frameworks ou funcionalidades. Não há confirmação individual de aplicação de todas as recomendações opcionais.

**Evidência:** GestifyCopy.zip, parecer técnico da conversa e GestifyZip.zip. Os números de testes são resultados relatados na revisão anterior, não testes novamente executados para este registro.

### R11 – Credenciais e configuração do ambiente

**Prompt (literal):** “pode me ajudar a implementar o .env eu nunca fiz isso no Java”

**Resultado da IA:** orientação para adicionar dotenv-java ao Maven, carregar URL, usuário e senha em ConexaoBD, criar .env, .env.example e .gitignore, e verificar a exclusão de segredos do controle de versão.

**Revisão e decisão humana:** o estudante solicitou a implementação como medida de segurança e aplicou a configuração. A versão final contém a dependência dotenv-java, a leitura das variáveis e os arquivos de configuração. O ZIP ainda continha um .env; sua retirada da cópia destinada à distribuição foi recomendada, sem confirmação posterior neste registro.

**Evidência:** pom.xml, ConexaoBD.java, .env.example e .gitignore de GestifyZip.zip.

### R12 – Documentação técnica e registro de IA

**Prompt (literal, trecho):** “Faça a documentação do projeto incluindo por favor como executalo e também não precisa agora colocar o uso da IA”. Solicitação posterior: “Registrar utilização de IA, prompts, resultados, revisão e decisões humanas; declarar ausência de uso quando aplicável.”

**Resultado da IA:** elaboração do README.md, abrangendo arquitetura, funcionalidades, banco de dados, regras de negócio, instalação, execução, manual de utilização, segurança e cenários de teste. Elaboração deste registro em Markdown e PDF, separado da documentação técnica.

**Revisão e decisão humana:** o estudante forneceu a versão atualizada para fundamentar a documentação, solicitou explicitamente a separação do registro de IA e informou os critérios dos professores. A revisão e aprovação final deste documento pelo estudante permanecem pendentes até sua conferência antes da entrega.

**Evidência:** GestifyZip.zip, README.md e os dois formatos deste registro.

## 6. Declaração de participação humana, ausência de uso e limites

### 6.1. Atividades com execução humana identificada

- Definição do problema, dos requisitos, das regras de negócio e da complexidade acadêmica desejada; seleção do projeto de referência e decisão de usar PostgreSQL.
- Elaboração dos atributos iniciais dos Models e dos layouts dos formulários Swing no NetBeans; criação e renomeação dos componentes adicionais de caixa e de fluxo de caixa. A IA forneceu sugestões de layout e nomes e complementou os Models e a lógica das Views.
- Aplicação local dos códigos e das configurações, execução do sistema no NetBeans e comunicação dos resultados de funcionamento e dos ajustes necessários.
- Decisão de utilizar filtros por ID, preservar o histórico financeiro sem edição e separar o registro de uso de IA da documentação técnica.

### 6.2. Declaração de ausência de uso, quando aplicável

Nas atividades manuais de edição visual dos formulários no NetBeans e de execução e teste local do sistema, a realização foi atribuída ao estudante conforme o relato e a divisão de responsabilidades. Não há registro de a IA ter operado diretamente o NetBeans ou a instância local do PostgreSQL do estudante. A assistência de IA na orientação, na sugestão de nomes e layouts e nos roteiros de testes, entretanto, está registrada e não deve ser confundida com ausência integral de uso de IA nessas etapas.

Não é possível afirmar que a concepção inicial dos requisitos, a elaboração dos Models ou todas as atividades acadêmicas anteriores ocorreram completamente sem auxílio de IA, pois o histórico disponível não comprova essa ausência. Nenhuma declaração de não utilização é estendida a atividades não documentadas. O código final, os textos e as orientações produzidos com assistência de IA são identificados como tais neste documento.

### 6.3. Registro complementar de atividades anteriores ao desenvolvimento Java

Em uma conversa de 25/11/2026, o estudante relatou utilização de IA para montar imagens do Lean Canvas, da proposta de valor e do perfil do cliente, com escolhas de conteúdo realizadas por ele. Também solicitou a conversão de dois documentos de Markdown para TXT: Pesquisa de anterioridade, benchmarking e referências; e Proposta de valor e modelagem da solução. Os prompts originais de geração das imagens não foram recuperados. A conversão e a montagem visual foram atribuições da IA; o estudante declarou ter realizado as escolhas do conteúdo. O vínculo exato desses materiais com a entrega do Gestify deve ser confirmado pelo estudante antes de incorporá-los ao escopo formal deste registro. Não se presume ausência de IA na elaboração dos textos de origem.

### 6.4. Limitações e responsabilidade pela entrega

Este registro é uma síntese fundamentada no histórico disponível e nos artefatos examinados. Não corresponde a uma auditoria integral de todos os chats, ao histórico completo de commits ou à comprovação independente de cada teste. Os relatórios das etapas iniciais foram produzidos com DAOs de teste, e a revisão técnica não comprovou as transações em um PostgreSQL real. A validação funcional local foi relatada pelo estudante. Nenhum novo teste de integração foi executado na elaboração deste documento.

A IA foi empregada como apoio e também como geradora de código e documentação, não apenas como corretora de textos. A definição do escopo, a aceitação das soluções, a integração e a validação acadêmica final são de responsabilidade humana. Recomenda-se que o estudante confira a fidelidade deste registro, complemente eventuais atividades não recuperadas e declare a ausência de uso somente nos casos em que puder efetivamente confirmá-la.
