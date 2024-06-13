## Descrição  
Este requisito funcional define que o sistema deve permitir que o usuário edite informações de contatos existentes.  
  
## Entradas  
* Nome do contato a ser editado  
* Novas informações para o contato (Nome, Telefone, Email, Endereço)  
  
## Destino  
* O arquivo contatos.json onde os contatos são armazenados.  
  
## Origem  
* Informações fornecidas pelo usuário via interface de console.  
  
## Saída  
* Mensagem de confirmação de que o contato foi editado com sucesso.  
* Atualização do arquivo contatos.json com as novas informações do contato.  
  
## Ação  
1. O sistema solicita o nome do contato que o usuário deseja editar.  
1. Busca o contato no arquivo contatos.json.  
1. Solicita as novas informações do contato ao usuário.  
1. Atualiza o arquivo contatos.json com as novas informações.  
1. Exibe uma mensagem ao usuário confirmando a edição do contato.  