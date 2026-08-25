 Evidências do Pipeline CI-CD

 1. O que representa a etapa de CI neste projeto?

A etapa de Continuous Integration (CI) é responsável por validar o código automaticamente sempre que ocorre um push ou pull request. Neste projeto, ela instala as dependências e executa os testes automatizados com o pytest. Dessa forma, é possível identificar erros ou regressões antes que o código seja entregue.

 2. O que impede a execução do Continuous Delivery quando existe um defeito?

O job de Continuous Delivery possui a dependência `needs: ci`. Isso significa que o Delivery só pode ser executado se o job de Continuous Integration for concluído com sucesso. Quando um teste falha, o CI retorna erro e o Continuous Delivery não é executado.

 3. Qual seria a próxima etapa necessária para transformar este pipeline em Continuous Deployment?

Seria necessário adicionar uma etapa de implantação automática após o Continuous Delivery. Essa etapa poderia publicar a aplicação automaticamente em um servidor, serviço de nuvem ou ambiente de produção após a aprovação e conclusão bem-sucedida do pipeline.
