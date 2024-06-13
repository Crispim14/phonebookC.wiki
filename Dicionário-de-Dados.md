## Base de Dados  
A base de dados do sistema não utiliza um SGBD tradicional. Todas as informações são armazenadas em um único arquivo JSON chamado contatos.json. As informações são armazenadas em forma de lista, onde cada índice da lista armazena os dados de um único contato.  
  
## Estrutura da Lista  
![image](https://github.com/Crispim14/phonebookC/assets/132013854/f09289aa-f9e8-4813-b090-69e202394eee)
  
## Descrição dos Campos  
Nome: Representa o nome do contato. Deve conter obrigatoriamente 1 caracteres.  
Telefone: Representa o número de telefone do contato. Deve conter obrigatoriamente 1 caracteres numéricos.  
Email: Representa o e-mail do contato. Deve conter obrigatoriamente 1 caracteres, contendo pelo menos um @ e um domínio como .com.  
Endereço: Representa o endereço do contato. Deve conter obrigatoriamente 1 caracteres.  
  
## Exemplo de Dados  
![image](https://github.com/Crispim14/phonebookC/assets/132013854/59d177a4-4719-4d7f-9744-8396507eeab9)  
  
## Observações
* Todos os campos são obrigatórios exceto o Email e o Endereço, que podem ser deixados em branco.  
* O campo "Telefone" deve ser validado para conter apenas números e ter o comprimento correto.  