## **Diagrama de Casos de Uso**

#### **Link para visualização**
[Diagrama de Casos de Uso ](https://drive.google.com/file/d/1Zlbu4q0fbz8HSc2AX4h_yFTgjX4MjLUA/view?usp=sharing)

#### **Definição de Casos de Uso (Como lista de Casos e Fluxos de execução):**
De acordo com as [Histórias de Usuários](https://github.com/ctrlferr/general_expenses_manager/wiki/Hist%C3%B3rias-de-Usu%C3%A1rios), temos a seguinte lista de Casos de Uso:

---

**[UC001]: Inserir Saldo**

- **Pré-Condição:** Inserir um valor número válido.
- **Pós-Condição:** O valor numérico inserido é atribuído ao saldo do usuário.
- **Requisitos/Histórias Atendidas:** “Como usuário, eu gostaria de inserir e atualizar meu saldo”
- **Ator:** Usuário do sistema

**Fluxo principal:**
- `1 - Usuário seleciona a opção “inserir saldo” no menu do sistema;`
- `2 - Usuário informa um valor numérico;`
- `3 - Sistema solicita confirmação;`
- `4 - Sistema exibe o saldo.`

**Fluxo alternativo:**
> - `[1b] - Usuário seleciona a opção “atualizar saldo” no menu do sistema;`
> - `[3a] - Usuário nega a confirmação;`
> - `[3b] - Sistema retorna à tela de inserção de saldo.`

***

**[UC002]: Manipular Despesas**

- **Pré-Condição:** Informar uma categoria válida e um valor numérico válido.
- **Pós-Condição:** Alterar dados de despesas (inserção, atualização ou remoção).
- **Requisitos/Histórias Atendidas:** “Como usuário, eu gostaria de inserir dados, atualizar dados e remover dados”
- **Ator:** Usuário do sistema

**Fluxo principal:**
- `1 - Usuário seleciona o tipo de manipulação a ser feita: inserção, atualização ou remoção;`
- `2 - Usuário informa o tipo de despesa e a data;`
- `3 - Sistema solicita confirmação;`
- `4 - Sistema exibe a alteração.`

**Fluxo alternativo:**
> - `[2b] - Usuário informa o índice a ser alterado (para atualização ou remoção);`
> - `[3a] - Usuário nega a confirmação;`
> - `[3b] - Sistema retorna à tela de manipulação de despesas.`

***

**[UC003]: Visualizar Despesas**

- **Pré-Condição:** Usuário precisa ter despesas cadastradas no sistema.
- **Pós-Condição:** Usuário visualiza suas despesas.
- **Requisitos/Histórias Atendidas:** “Como usuário, eu gostaria de ver meus gastos como gráficos por períodos”; “Como usuário, eu gostaria de visualizar meus gastos por categoria”
- **Ator:** Usuário do sistema

**Fluxo principal:**
- `1 - Usuário seleciona a opção “visualizar despesas” no menu do sistema;`
- `2 - Sistema pergunta qual tipo de despesa (anteriormente cadastrada pelo Usuário);`
- `3 - Usuário informa o período das despesas;`
- `4 - Sistema retorna o total de despesas.`

**Fluxo alternativo:**
> - `[2a] - Caso não tenha despesa cadastrada, retorna mensagem de erro e cancela a operação;`
> - `[3a] - diária semanal mensal` 

***

**[UC004]: Simular Rendimentos**

- **Pré-Condição:** O usuário precisa possuir um saldo positivo existente.
- **Pós-Condição:** O saldo existente é aplicado aos rendimentos.
- **Requisitos/Histórias Atendidas:** “Como usuário, eu gostaria de saber se os meus rendimentos me dão margem para certos gastos com viagens, etc.”
- **Ator:** Usuário do sistema

**Fluxo principal:**
- `1 - Usuário seleciona a opção “Simular Rendimentos” no menu do sistema;`
- `2 - Usuário informa o período do rendimento [2a] [2b];`
- `3 - Usuário informa a taxa do rendimento [3a] [3b];`
- `4 - Sistema informa o log de respostas e solicita confirmação [4a] [4b];`
- `5 - Sistema exibe o rendimento;`

**Fluxo alternativo:**
> - `[2a] - Usuário informa período invalido;`
> - `[2b] - Sistema informa mensagem de invalidez e retorna a tela de inserção do período;`
> - `[3a] - Usuário informa taxa inválida;`
> - `[3b] - Sistema informa mensagem de invalidez e retorna a tela de inserção da taxa;`
> - `[4a] - Usuário nega a confirmação;`
> - `[4b] - Sistema retorna à tela de inserção de dados.`

***

**[UC005]: Ver Extrato**

- **Pré-Condição:** Usuário deve possuir conta ativa no sistema.
- **Pós-Condição:** Usuário consulta seu extrato.
- **Requisitos/Histórias Atendidas:** “Como usuário, eu gostaria de ver o total de gastos”
- **Ator:** Usuário do sistema

**Fluxo principal:**
- `1 - Usuário escolhe a opção extrato no menu do sistema, [1a];`
- `2 - Usuário insere o período que deseja visualizar [2a], [2b], [2c];`
- `3 - Sistema trará o extrato de acordo com o período solicitado.`

**Fluxo alternativo:**
> - `[1a] - Usuário pode cancelar a operação;`
> - `[2a] - Usuário pode selecionar as opções disponíveis de 2, 5, 30 ou 60 dias;`
> - `[2b] - Usuário pode definir o período manualmente;`
> - `[2c] - Data informada manualmente não deve maior que atual.`

***

**[UC006]: Relacionar Receitas**

- **Pré-Condição:** Usuário deve possuir receitas cadastradas no sistema.
- **Pós-Condição:** Usuário visualiza suas receitas.
- **Requisitos/Histórias Atendidas:** “Como usuário, eu gostaria de relacionar minhas receitas de gastos”
- **Ator:** Usuário do sistema

**Fluxo principal:**
- `1 – Usuário seleciona a opção “visualizar receitas” no menu do sistema;`
- `2 – Usuário informa período (intervalo mês/ano) [2a][3a];`
- `3 – Sistema exibe os dados;`
- `4 – Sistema pergunta se o usuário do sistema deseja realizar outra consulta.`

**Fluxo alternativo:**
> - `[2a] – A data informada deve ser atual ou anterior;`
> - `[3a] – Se o mês informado for o presente, o sistema deve lançar um aviso de que algumas receitas podem não ter sido relacionadas (caso a data para o lançamento ainda não tenha chegado).`