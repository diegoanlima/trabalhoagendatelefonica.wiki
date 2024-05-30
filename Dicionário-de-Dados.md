# Base de dados
O sistema não utiliza um SGBD convencional, todos os arquivos permanentes são armazenados em um arquivo texto na pasta de instalação do programa na máquina do usuário, não é necessário qualquer configuração, setup ou instalação de um SGBD convencional, basta que o programa tenha acesso e permissão de leitura e escrita que ele irá sozinho e de forma automática criar o arquivo para salvar as informações, bem como possíveis alterações e exclusões de dados.

# Tabelas
A seguir são descritas as tabelas a serem modeladas no programa.

## Contato
Tabela referente a um contato no sistema.

Nome | Tipo | Anulável | Mapeada | Atributos Especiais | Restrições | Descrição
-----|------|----------|---------|---------------------|------------|---------- 
Nome |string| Não      | Sim     | -                   | -          | Nome do contato no sistema
Telefone |string | Não | Sim | - | - | Telefone do contato no formato (xx) xxxxx-xxxx
Email | string | Não | Sim | - | - | Email do contato
Tipo | string | Não | Sim | - | - | Tipo de contato(residencial, celular e comercial) 