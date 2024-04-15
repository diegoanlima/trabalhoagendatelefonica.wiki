# Requisitos Funcionais
> Descrevem funcionalidades do sistema.

## RF01 Criar um novo contato

### Função:
Opção de gravar um novo contato na agenda.

### Descrição:

- Esse requisito descreve a criação de um novo contato na agenda eletrônica.

### Entradas:

- Valores em string's como nome, email e telefone e enum's do tipo de contato(residencial ou celular).

### Origem:

- **Usuário**: A pessoa que está utilizando a agenda eletrônica.

### Saída:
- Mensagem de sucesso.

### Ação
- O usuário deve fornecer informações como nome, número de telefone, endereço de e-mail e o tipo de contato(residencial  ou celular)

### Pré-condições:
- O programa deve estar em execução.

### Pós-condições:
- O novo contato é adicionado à agenda eletrônica.
- As informações do contato estão disponíveis para visualização e edição.

### Efeitos Colaterais

- Nenhum

## RF02 Buscar um contato

### Função
Opção de busca dos contatos salvos.

### Descrição:

- Este requisito descreve a busca por um contato na agenda eletrônica.

### Entradas: 

- número e o nome do contato.

### Origem: 

- **Usuário**: A pessoa que está utilizando a agenda eletrônica.

### Saída:
- Exibição na tela de todos os contatos que condizem com a busca. 

### Ação:

- O usuário deve realizar a busca por meio de informações como o número e o nome do contato.

### Pré-condições:

- O programa deve estar em execução.

### Pós-condições:

- As informações do contato selecionado são exibidas para o usuário.
- O usuário pode visualizar, editar ou excluir as informações do contato.

### Efeitos Colaterais

- Se o usuário informar uma entrada maior do que a esperada nos campos, é disparada uma exception.

## RF03 Editar Contato

### Função:

Opção de edição dos contatos gravados.

### Descrição:

- Este requisito descreve o processo de edição das informações de um contato na agenda eletrônica.

### Entradas:

- Valores em string's como nome, email e telefone e enum's do tipo de contato(residencial ou celular).


### Origem:

- **Usuário**: A pessoa que está utilizando a agenda eletrônica.

### Saída:
- Mensagem de sucesso.

### Ação
- O usuário deve poder editar informações como nome, número de telefone, endereço de e-mail e o tipo de contato(residencial  ou celular) dos contatos gravados.

### Pré-condições:

- O programa deve estar em execução.

### Pós-condições:

- As informações do contato foram atualizadas na agenda eletrônica.
- As novas informações do contato estão disponíveis para visualização e edição.

### Efeitos Colaterais
- Nenhum.


## RF04 Excluir Contato

### Função:

- Opção de excluir os contatos gravados.

### Descrição:

- Este requisito descreve o processo de remoção de um contato da agenda eletrônica.

### Entradas:

- O contato e sua confirmação de exclusão de contato.

### Origem:

- **Usuário**: A pessoa que está utilizando a agenda eletrônica.

### Saída:
- Mensagem de sucesso.

### Ação:
- O usuário deve escolher o contato e confirmar a sua exclusão através de um botão na tela.

### Pré-condições:

- O programa deve estar em execução.


### Pós-condições:

- O contato foi removido da agenda eletrônica.
- As informações do contato não estão mais disponíveis para visualização ou edição.

### Efeitos Colaterais

- Nenhum

# Requisitos não Funcionais
> Descrevem as propriedades do sistema

## RN01 Linguagens de programação

- O sistema deve ser escrito com linguagem C#, utilizando a versão 8.0.101 ou superior do .NET.

## RN02 Ambiente de Execução

- O sistema deve ser executado em ambiente Microsoft Windows, a partir da versão 10, em equipamento com processador com ao menos dois núcleos, 1GHz de frequência, 512MB de memória RAM e 4.5GB de espaço livre em disco.
