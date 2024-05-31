# Diagrama de Sequência da Agenda Telefônica
O diagrama de sequência abaixo ilustra o fluxo de interações entre o usuário, o formulário principal (`MainForm`), a lista de contatos(`ContatosListBox`) e a classe `Contato` na aplicação da agenda telefônica. Ele detalha as operações de adicionar, buscar, editar e excluir contatos, bem como o carregamento inicial dos dados.

![image](https://github.com/diegoanlima/trabalhoagendatelefonica/assets/89266765/4e8b660f-54ab-4bb8-bcc7-48179b831522)

## Descrição das Interações:

- **Adicionar Contato (RF01)**: O usuário insere os dados do contato no formulário. O formulário cria um novo objeto Contato, adiciona-o à lista de contatos, salva os dados no armazenamento e limpa os campos do formulário.

- **Buscar Contato (RF02)**: O usuário insere um termo de pesquisa no formulário. O formulário filtra a lista de contatos e atualiza a exibição com os resultados.

- **Editar Contato (RF03)**: O usuário seleciona um contato na lista. O formulário exibe os detalhes do contato. O usuário edita os dados no formulário. O formulário atualiza o objeto Contato correspondente, a exibição da lista e salva os dados no armazenamento.

- **Excluir Contato (RF04)**: O usuário seleciona um contato na lista. O formulário confirma a exclusão. O formulário remove o contato da lista, salva os dados no armazenamento e limpa os campos do formulário.

- **Carregamento Inicial**: Ao iniciar, o formulário carrega os contatos do armazenamento e atualiza a exibição da lista.

### Observações:

O diagrama ilustra o fluxo principal das operações, omitindo detalhes de implementação e tratamento de erros para maior clareza.
A persistência dos dados é garantida pelo método `SalvarContatosNoArmazenamento`, que é chamado após cada operação que modifica os contatos.
A classe `Contato` encapsula os dados de um contato individual e fornece métodos para manipulá-los.
Este diagrama de sequência serve como uma ferramenta visual para entender o funcionamento da agenda telefônica, facilitando a comunicação entre desenvolvedores e outros stakeholders do projeto.