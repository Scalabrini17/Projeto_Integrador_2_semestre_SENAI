# Entrega 5 — Planejamento do projeto e desenvolvimento do MVP

- Conteúdo: Escopo, etapas, responsáveis, cronograma, acompanhamento e definição do MVP.

## Lista de sugestões dos professores para entrega do PI de cada matéria

**Complemente lendo o documento de Orientação da PI.**

1. **Engenharia de Requisitos — 80 h**
   - Docente: José Luiz de Freitas Júnior
   - Aplicação sugerida no PI: ERS, catálogo de requisitos, diagramas UML, matriz de rastreabilidade e registro de validação.
2. **Programação Orientada a Objetos — 120 h**
   - Docente: Gylles de Assis Furtado
   - Aplicação sugerida no PI: Código-fonte, diagrama de classes, funcionalidades executáveis, demonstração e instruções de execução.
3. **Interfaces Homem-Máquina e Experiência do Usuário — 40 h**
   - Docente: Djan Gomes Tavares
   - Aplicação sugerida no PI: Relatório de auditoria, pelo menos duas personas (uma com necessidade especial), HTA, fluxograma, guia visual e protótipo navegável.
4. **Modelagem e Gerenciamento de Banco de Dados — 80 h**
   - Docente: Eugênio Júlio Messala Cândido Carvalho
   - Aplicação sugerida no PI: DER, modelo lógico, scripts SQL de criação e manipulação, base de demonstração e evidências de testes.

---

## Divisão de responsabilidades

Para a entrega de cada matéria, cada aluno ficará responsável por uma parte. Logo abaixo estão as responsabilidades das entregas e quem irá fazer cada parte.

| Aluno | Matéria |
| --- | --- |
| Itallo Scalabrini | Java POO |
| Pedro Henrique | Modelagem e Gerenciamento de Banco de Dados |
| Gabriel Rodrigues | IHM - Interfaces Humano-Máquina |
| Matheus Renan | Eng. de Requisitos |

---

## Planejamento inicial

### 1. Cadastro de produtos

1. Registrar dados dos produtos: ID do produto (número sequencial único), Nome do produto (string), Descrição do produto (string), Valor do Produto (decimal) e Quantidade em Estoque (int e editavel).

### 2. Registro de entrada e saída de produtos

1. Registro de entrada de produto: Se o produto estiver em estoque editar a quantidade dele em estoque para que possa fazer a entrada e somar com o que já tem no estoque.
2. Saída de Produto: Editar a quantidade em estoque de quantos produtos foram vendidos na quele momento e subtrair com o que tem em estoque atualmente.
3. Alerta de estoque baixo (se estoque for menor ou igual a 8), aparecer uma frase ou algo que possa chamar a atenção dizendo se o estoque está baixo (pode ser um campo boolean nos dados do produto).
4. Todas as vezes que clicar em listar produto que ele estiver com o estoque menor ou igual a 8 vai aparecer um JOptionPane de aviso para o usuário, alertando que o estoque daquele produto está baixo.

### 3. Cadastro de funcionários

1. Registrar dados do funcionario: ID do Funcionario (número sequencial e único), Nome do funcionario (string), Data de nascimento do Funcionario (date dd/mm/YYYY), Data de Admissão do funcionario (date dd/mm/YYYY), Jornada de Trabalho diaria do Funcionario (int, Ex: 8 (horas diarias)), Salario atual do funcionario (decimal, Ex: 1612,90) .

### 4. Registro de horário de entrada e saída do funcionário

1. Registro de entrada do funcionario: Todas as vezes que o funcionario entrar no trabalho registrar o horário e data. O registro ficará assim no banco: Entrada Funcionario: ID do funcionario.
2. Quando o funcionario sair do trabalho, registrar hora e data da saída.
3. Ligar por uma chave estrangeira o funcionario e seu horário, todas as vezes que o funcionário entrar ou sair o registro será assim: ID do registro de ponto do funcionario: 0023; ID do funcionario: 01;  Data e Hora: dd/mm/YYYY 00:00; tipo de registro: Entrada ou Saída.

### 5. Cadastro de dados de valores de entrada e saída no caixa (Fluxo de Caixa)

1. Registro dos dados do caixa: ID do caixa (número sequencial único), valor total do caixa (decimal que atualiza com os dados de entrada e saída) Chave estrangeira ligado aos registros de entrada e saída.
2. Dados da entrada ou Saída: ID do Registro (número sequencial único), valor da entrada ou saída (decimal) e data e hora da entrada ou saída (datetime dd/mm/YYYY 00:00); Tipo de Registro: Entrada ou Saída.

### 6. Registro de valores de entrada e saída no caixa (Fluxo de Caixa)

1. Registro de entrada vai ficar no banco de dados assim: ID da entrada: 01 Valor da entrada 90,89 Data e hora da entrada: dd/mm/YYYY 00:00; Tipo de Registro: Entrada ou Saída.
