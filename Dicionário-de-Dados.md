## Base de Dados  
A base de dados do sistema não utiliza um SGBD tradicional. Todas as informações são armazenadas em um único arquivo JSON chamado contatos.json. As informações são armazenadas em forma de lista, onde cada índice da lista armazena os dados de um único contato.  
  
## Estrutura da Lista  
![chrome_Pnkj5QTa3c](https://github.com/Crispim14/phonebookC/assets/132013854/c8ce5ed8-91a5-4260-8dd2-3b0f9d0b7007)
  
## Descrição dos Campos  
Nome: Representa o nome do contato. Deve ter entre 1 e 100 caracteres.  
Telefone: Representa o número de telefone do contato. Deve conter de 10 a 15 caracteres numéricos.  
Email: Representa o e-mail do contato. Deve ter entre 10 e 100 caracteres, contendo pelo menos um @ e um domínio como .com.  
Endereço: Representa o endereço do contato. Pode ter até 100 caracteres.  
  
## Exemplo de Dados  
![image](https://github.com/Crispim14/phonebookC/assets/132013854/59d177a4-4719-4d7f-9744-8396507eeab9)  
  
## Observações
* Todos os campos são obrigatórios exceto o Email e o Endereço, que podem ser deixados em branco.  
* O campo "Telefone" deve ser validado para conter apenas números e ter o comprimento correto.  