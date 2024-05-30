## Documentação - Pacotes e Classes

**Pacotes**

### AgendaTelefonica

Este pacote agrupa todas as classes do projeto. As classes presentes neste pacote são:

* **Program:** Classe responsável pela inicialização do sistema.
* **Contato:** Classe que armazena as informações de contato do usuário.
* **MainForm:** Classe que representa a interface principal do aplicativo.

**Classes**

### Program

**Descrição:**

A classe `Program` é a classe principal do projeto e é responsável pela inicialização do sistema.

**Métodos:**

* **`static void Main()`:** Este método é o ponto de entrada do sistema. Ele cria uma instância da classe `MainForm` e a exibe.

### Contato

**Descrição:**

A classe `Contato` armazena as informações de contato do usuário, como:

* **`Nome`:** Armazena o nome do contato.
* **`Telefone`:** Armazena o número de telefone do contato.
* **`Email`:** Armazena o endereço de email do contato.
* **`Tipo`:** Define o tipo de contato (telefone, email ou ambos).

**Atributos:**

* **`Nome`: string**
* **`Telefone`: string**
* **`Email`: string**
* **`Tipo`: string**

**Métodos:**

* **`Contato(string nome, string telefone, string email, string tipo)`:** Construtor da classe `Contato`.
* **`ToString(): string`:** Retorna uma string com as informações do contato.

### MainForm

**Descrição:**

A classe `MainForm` representa a interface principal do aplicativo. Ela permite que o usuário visualize, adicione, edite e exclua contatos.

**Atributos:**

* **`contatos`: List<Contato>**: Uma lista que armazena os contatos do usuário.
* **`PesquisarTextBox`: TextBox**: Um campo de texto para pesquisar contatos.
* **`ContatosListBox`: ListBox**: Uma lista que exibe os contatos encontrados na pesquisa.
* **`NomeTextBox`: TextBox**: Um campo de texto para inserir o nome do contato.
* **`TelefoneTextBox`: TextBox**: Um campo de texto para inserir o número de telefone do contato.
* **`EmailTextBox`: TextBox**: Um campo de texto para inserir o endereço de email do contato.
* **`TipoContatoComboBox`: ComboBox**: Uma caixa de seleção para escolher o tipo de contato (telefone, email ou ambos).

**Métodos:**

* **`PesquisarButton_Click()`:** Este método é executado quando o usuário clica no botão "Pesquisar". Ele pesquisa na lista de contatos por nome ou telefone e exibe os resultados na lista `ContatosListBox`.
* **`ContatosListBox_SelectedIndexChanged()`:** Este método é executado quando o usuário seleciona um contato na lista `ContatosListBox`. Ele exibe as informações do contato selecionado nos campos de texto `NomeTextBox`, `TelefoneTextBox`, `EmailTextBox` e `TipoContatoComboBox`.
* **`AtualizarListBox()`:** Este método atualiza a lista `ContatosListBox` com a lista atual de contatos.
* **`LimparCampos()`:** Este método limpa os campos de texto `NomeTextBox`, `TelefoneTextBox`, `EmailTextBox` e `TipoContatoComboBox`.
* **`MainForm_Load()`:** Este método é executado quando o formulário principal é carregado. Ele carrega a lista de contatos do armazenamento local e atualiza a lista `ContatosListBox`.
* **`SalvarContatosNoArmazenamento()`:** Este método salva a lista de contatos no armazenamento local.
* **`CarregarContatosDoArmazenamento()`:** Este método carrega a lista de contatos do armazenamento local.
* **`AdicionarContatoButton_Click()`:** Este método é executado quando o usuário clica no botão "Adicionar". Ele cria um novo objeto `Contato` com as informações dos campos de texto e adiciona-o à lista de contatos.
* **`ExcluirContatoButton_Click()`:** Este método é executado quando o usuário clica no botão "Excluir". Ele remove o contato selecionado da lista de contatos.
* **`EditarContatoButton_Click()`:** Este método é executado quando o usuário clica no botão "Editar". Ele atualiza o contato selecionado com as informações dos campos de texto.

**Diagrama de Classes:**

![image](https://github.com/diegoanlima/trabalhoagendatelefonica/assets/89266765/afc252d4-6492-461b-9742-d1da9cb45c11)
