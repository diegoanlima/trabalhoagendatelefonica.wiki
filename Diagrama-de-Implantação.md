# Diagrama de Implatação
- Um diagrama de implantação, também conhecido como diagrama de instalação UML, é uma ferramenta crucial para visualizar a arquitetura física de um sistema de software. Ele mapeia os componentes de hardware e software, suas interconexões e como eles se distribuem em um ambiente físico ou virtual.
```mermaid
graph TD;
A[Máquina do Usuário] -- "Armazenamento" --> B[arquivo texto local];
A -- "Interface" --> C[Aplicativo Desktop Nativo];
C -- "Acesso" --> B;
```