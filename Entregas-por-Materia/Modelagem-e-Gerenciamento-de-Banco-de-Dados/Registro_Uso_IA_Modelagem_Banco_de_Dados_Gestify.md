# Registro de utilização de inteligência artificial — Revisão da modelagem do banco de dados

**Projeto:** Gestify – Sistema de Gerenciamento Empresarial  
**Finalidade:** Projeto Integrador – registro acadêmico complementar  
**Data:** 5 de dezembro de 2026  
**Ferramenta de IA:** ChatGPT, da OpenAI  
**Escopo:** validação e adequação dos modelos conceitual, lógico e físico ao MVP implementado.

## 1. Contexto e objetivo

Após a implementação do MVP do Gestify, foi apresentada uma documentação de modelagem do banco de dados elaborada por um colega de equipe. O estudante solicitou auxílio da IA para verificar se os modelos representavam a estrutura efetivamente implementada no PostgreSQL e identificar divergências em relação ao código Java e ao script SQL do projeto.

A IA atuou como ferramenta de revisão técnica, comparação de documentos e orientação para correções. O objetivo não foi desenvolver um novo banco de dados, mas adequar a documentação ao MVP existente, preservando suas funcionalidades e regras de negócio.

Este registro complementa o documento geral de utilização de IA do Gestify. Os prompts abaixo foram transcritos literalmente das mensagens disponíveis, preservando a redação original. O envio de arquivo sem mensagem textual é identificado como tal, sem atribuição de um prompt inexistente.

## 2. Registro das interações

### BD01 – Validação da modelagem inicial

**Prompt (literal):** “Chat, agora por ultimo, meu colega de trabalho fez essa modelagem do banco de dados e eu queria validar com você se está de acordo com o que nós fizemos no MVP”

**Material fornecido:** `Banco de Dados Gestify.pdf`, com seis páginas, contendo o MER, o modelo lógico e o modelo físico. A referência de comparação foi a versão do MVP contida em `GestifyZip.zip`, especialmente o arquivo `sql/02_criar_tabelas.sql` e os DAOs Java.

**Resultado da IA:** identificação de que a modelagem inicial apresentava sete entidades, enquanto o banco definido para o MVP possuía cinco tabelas. A análise apontou as seguintes divergências:

- A entidade `MovimentacaoEstoque` não existe como tabela no MVP. As entradas e saídas de estoque atualizam diretamente `produto.quantidade_estoque`, sem armazenamento de um histórico individual de movimentações.
- As entidades `EntradaCaixa` e `SaidaCaixa` foram unificadas durante o desenvolvimento em `RegistroCaixa`, representada pela tabela `registro_caixa`. O atributo `tipo_registro` distingue Entrada e Saída.
- O registro de ponto corresponde à tabela `registro_horario`, associada a `funcionario`.
- Os nomes de tabelas e colunas, a geração automática dos identificadores, os tipos de dados, os limites dos campos e as restrições do SQL precisavam ser alinhados ao script do MVP.

A IA apresentou uma proposta de modelo lógico com cinco relações, uma representação visual da estrutura corrigida e os comandos SQL correspondentes às tabelas já implementadas. Também recomendou manter os relacionamentos de funcionário com registro de ponto e de caixa com registro financeiro, ambos de um para muitos.

**Revisão e decisões humanas:** o estudante forneceu a modelagem elaborada pelo colega e delimitou a análise à compatibilidade com o MVP. As versões posteriores demonstram a adoção das principais correções recomendadas: retirada da entidade de movimentação de estoque e unificação dos registros financeiros. Não foi solicitado desenvolver novas funcionalidades nem alterar o banco existente para atender à modelagem inicial.

**Evidência:** PDF inicial, páginas 2 a 6; script SQL e código de persistência da versão final do MVP; resposta de análise da IA.

### BD02 – Revisão do modelo conceitual corrigido (MER)

**Prompt (literal):** “Chat, pode validar se está certo as informações, inclusiove queria saber se os relacionamentos entram no modelo MER?”

**Material fornecido:** captura de tela do MER atualizado, contendo Produto, Funcionário, Registro Ponto, Caixa e Registro Caixa, com seus atributos e cardinalidades.

**Resultado da IA:** confirmação de que os relacionamentos fazem parte do modelo conceitual e explicação dos elementos da notação adotada: entidades, atributos, identificadores, relacionamentos e cardinalidades. A IA identificou quatro ajustes:

- Retirar `id_funcionario` da entidade Registro Ponto no MER conceitual, mantendo essa associação por meio do relacionamento. A chave estrangeira deve aparecer no modelo lógico e no físico.
- Retirar `id_caixa` da entidade Registro Caixa no MER conceitual, pelo mesmo motivo.
- Corrigir `hora_jornada_trabalho` para `horas_jornada_trabalho`, conforme a nomenclatura do MVP.
- Substituir o nome genérico `Relacionamento_1` por um verbo significativo, como `Realiza`.

A IA confirmou que Produto poderia permanecer isolado, pois não possui chaves estrangeiras ou relacionamentos com as outras tabelas no MVP. Também explicou as cardinalidades segundo a convenção utilizada no diagrama: um funcionário pode possuir zero ou muitos registros de ponto, e cada registro pertence a um funcionário; um caixa pode possuir zero ou muitas movimentações, e cada movimentação pertence a um caixa.

**Revisão e decisões humanas:** o estudante apresentou a versão visual modificada e solicitou uma nova validação, inclusive para compreender a distinção entre os níveis de modelagem. No PDF posterior, foram constatadas a remoção das duas chaves estrangeiras explícitas do MER e a correção de `horas_jornada_trabalho`. O relacionamento ainda aparece com o nome `Relacionamento_1`; sua renomeação permanece como recomendação, não como correção confirmada.

**Evidência:** imagem do MER enviada pelo estudante e página 2 do PDF revisado.

### BD03 – Validação da documentação revisada

**Solicitação:** envio do arquivo `Modelagem_Banco_de_dados_Gestify.pdf`, sem mensagem textual adicional. A finalidade de revalidação foi inferida da sequência das interações anteriores.

**Material fornecido:** PDF revisado com cinco páginas, contendo o modelo conceitual na página 2, o modelo lógico na página 3 e o modelo físico nas páginas 4 e 5.

**Resultado da IA:** confirmação de que as principais divergências estruturais haviam sido corrigidas e de que os cinco conjuntos de atributos, os relacionamentos e as referências correspondiam ao MVP. A análise considerou a modelagem estruturalmente adequada, com recomendações residuais de nomenclatura, notação e apresentação.

Na consolidação deste registro, foi realizada uma nova comparação textual dos cinco comandos `CREATE TABLE` do PDF revisado com os comandos do arquivo `sql/02_criar_tabelas.sql` extraído de `GestifyZip.zip`, desconsiderando somente diferenças de espaços e quebras de linha. Os cinco comandos coincidiram. As instruções `BEGIN` e `COMMIT` do script não estão no PDF, o que não altera a descrição das cinco tabelas.

**Revisão e decisões humanas:** o estudante apresentou a documentação revisada para conferência. A comparação entre as versões demonstra que as correções estruturais foram incorporadas ao documento. Não há confirmação de que os ajustes de apresentação recomendados na última resposta tenham sido executados.

**Evidência:** `Modelagem_Banco_de_dados_Gestify.pdf`, páginas 2 a 5; `GestifyZip.zip`, arquivo `sql/02_criar_tabelas.sql`.

## 3. Síntese dos resultados e situação das correções

| Item revisado | Resultado da revisão | Situação no último PDF |
|---|---|---|
| Quantidade de entidades | Adequação de sete entidades para cinco | Corrigido |
| Histórico de estoque separado | Retirada de MovimentacaoEstoque | Corrigido |
| Entradas e saídas financeiras | Unificação em Registro Caixa | Corrigido |
| Atributo tipo_registro | Distinção entre entrada e saída | Corrigido |
| Chaves estrangeiras no MER | Remoção dos atributos id_funcionario e id_caixa das entidades dependentes | Corrigido |
| Jornada de trabalho | Padronização de horas_jornada_trabalho | Corrigido |
| Relacionamentos e cardinalidades | Preservação das duas associações 1:N | Coerente |
| Modelo lógico | Cinco relações e referências compatíveis | Correto estruturalmente |
| Modelo físico | Cinco comandos CREATE TABLE iguais aos do script do MVP, desconsiderando espaços | Correspondente |
| Nome Relacionamento_1 | Sugestão de substituição por Realiza | Pendente de confirmação |
| Identificação de PK e FK no modelo lógico | Recomendação de explicitar a notação | Ajuste recomendado |
| Nomes das relações no modelo lógico | Recomendação de padronizar com o modelo físico | Ajuste recomendado |
| Paginação do modelo físico | Evitar divisão de CREATE TABLE registro_horario entre páginas | Ajuste recomendado |

### Estrutura de referência validada

As tabelas do MVP são `produto`, `funcionario`, `registro_horario`, `caixa` e `registro_caixa`. As duas referências são `registro_horario.id_funcionario` para `funcionario.id_funcionario` e `registro_caixa.id_caixa` para `caixa.id_caixa`.

O modelo físico mantém identificadores `SERIAL PRIMARY KEY`, restrições `NOT NULL`, `CHECK`, tipos de dados monetários `NUMERIC(12,2)`, data e hora dos registros em `TIMESTAMP` e valor padrão zero para o saldo do caixa. A ausência de uma restrição CHECK específica de saldo não negativo na definição da tabela caixa não foi tratada como divergência, pois o objetivo desta revisão era a correspondência com o script existente, não a alteração de suas regras.

## 4. Participação humana e participação da IA

**Participação humana:** elaboração da modelagem inicial pelo colega, conforme relatado pelo estudante; definição prévia do MVP e de suas regras de negócio; fornecimento dos documentos e da imagem intermediária; solicitação de revisões; apresentação das versões corrigidas e decisão sobre a incorporação das recomendações à documentação acadêmica.

**Participação da IA:** comparação entre a modelagem e a implementação do MVP; identificação de divergências; explicação dos conceitos de MER, cardinalidade e chaves estrangeiras; proposição de correções; fornecimento de exemplos de diagramas, modelo lógico e SQL; análise da versão revisada e elaboração deste registro complementar.

A documentação revisada não constitui uma produção integralmente independente de IA, pois incorpora orientações técnicas e estruturas sugeridas durante a revisão. A autoria humana da modelagem inicial foi informada pelo estudante; não foi possível verificar se o colega também utilizou IA em sua elaboração nem identificar individualmente quem realizou cada alteração no arquivo final.

## 5. Declaração de ausência de uso e limites da validação

- Não houve solicitação nem execução, pela IA, de alterações no código Java ou nas tabelas do PostgreSQL durante esta etapa de revisão documental. O SQL apresentado foi utilizado como referência para a documentação, e não como uma nova migração do banco.
- Não houve acesso direto à instância local do PostgreSQL nem execução dos comandos SQL nesta etapa. A validação foi documental, visual e comparativa, baseada nos arquivos e nas interações disponíveis.
- A ausência de uso de IA na elaboração inicial da modelagem ou em atividades realizadas fora da conversa não pode ser declarada sem confirmação dos responsáveis. Portanto, não é atribuída uma declaração de ausência de uso a essas atividades.
- Os ajustes finais de apresentação e nomenclatura permanecem como recomendações quando sua aplicação não está demonstrada no último arquivo recebido.

## 6. Evidências e conclusão

**Evidências utilizadas:**

- `Banco de Dados Gestify.pdf` – versão inicial, seis páginas.
- Captura de tela do MER intermediário enviada na conversa.
- `Modelagem_Banco_de_dados_Gestify.pdf` – versão revisada, cinco páginas.
- `GestifyZip.zip` – versão do MVP utilizada como referência, especialmente `sql/02_criar_tabelas.sql` e `src/main/java/persistence/ProdutoDAOBanco.java`.
- Histórico das solicitações e respostas da IA relativas à revisão da modelagem.

**Conclusão:** a utilização da IA permitiu identificar divergências entre a documentação inicial e o MVP, orientar a adequação dos três níveis de modelagem e verificar a correspondência da versão revisada com a estrutura implementada. A contribuição da IA foi de revisão, orientação, geração de exemplos e validação documental; as decisões de incorporação das sugestões e a responsabilidade pela entrega permanecem humanas.

Este registro também foi elaborado com auxílio do ChatGPT, a pedido do estudante, e deve ser conferido pelos responsáveis antes da entrega acadêmica. Não substitui o registro geral de utilização de IA no desenvolvimento do Gestify.
