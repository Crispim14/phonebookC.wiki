## Descrição  
Este requisito funcional define que o sistema deve permitir que o usuário adicione novos contatos à agenda telefônica.  
  
## Entradas  
* Nome do contato  
* Telefone  
* Email (opcional)  
* Endereço (opcional)  

## Destino  
* O arquivo contatos.json onde os contatos são armazenados.  
  
## Origem  
* Informações fornecidas pelo usuário via interface de console.  

## Saída  
* Mensagem de confirmação de que o contato foi adicionado com sucesso.  
* Atualização do arquivo contatos.json com o novo contato.  

## Ação  
* O sistema recebe os dados do contato fornecidos pelo usuário.  
* Valida as informações de entrada.  
* Insere os dados no arquivo contatos.json.  
* Exibe uma mensagem ao usuário confirmando a adição do novo contato.  