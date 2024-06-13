## Descrição  
Este requisito funcional define que o sistema deve permitir que o usuário remova contatos da agenda.  
  
## Entradas  
* Nome do contato a ser excluído  

## Destino
* O arquivo contatos.json onde os contatos são armazenados.  

## Origem  
* Informação fornecida pelo usuário via interface de console.  

## Saída
* Mensagem de confirmação de que o contato foi excluído com sucesso.  
* Atualização do arquivo contatos.json removendo o contato.  

## Ação  
* O sistema solicita o nome do contato que o usuário deseja excluir.  
* Busca e remove o contato do arquivo contatos.json.  
* Exibe uma mensagem ao usuário confirmando a remoção do contato.  