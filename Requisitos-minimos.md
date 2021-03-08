# Geral
-   Faça chamadas assíncronas para a API e emita um log dos dados recebidos.

-   Ter testes para o código criado.

# GraphQL
- Na tela principal do app fazer uma chamada para o query `search` e exibir um feed, o termo da pesquisa deve ser uma cidade -Fica a seu critério usar uma cidade fixa ou usar a localização do usuário, mas deixe o termo utilizado claro na UI.
    - Que tipo de produto é -Hotel, Pacote ou atividade, veja a propriedade `category`
    - Agrupe pela propriedade `category` do result
    - Ordene por preço
    - Aplique paginação
    - Cada card do feed tem que exibir os seguintes elementos
        - Pelo menos uma imagem
        - Titulo e uma breve descrição
        - Preço original e com desconto (caso tenha)
        - Cidade e pais do item
        - Pelo menos 3 amenidades
- Tela de detalhe (Obrigatório)
- Implementar uma pesquisa com suggestion (Opcional)
    - Caso clique em um resultado que é uma busca, deve ser efetuada a busca, caso seja um item (hotel, pacote ou atividade) deve ir para a tela de detalhe

# REST

-   Ler o resultado do JSON e colocar numa lista chamada `Hotels`.

-   Exibir os itens de `Hotels` numa UITableView ou UICollectionView (como no iOS, por exemplo). Cada célula vai representar um ítem de `Hotels`e deve mostrar seu nome, preço, cidade, estado, uma foto e três amenidades.

-   Agrupar as células (usando um título para separá-las) pela quantidade de estrelas. Caso não exista estrelas, agrupe em _Pacotes_. Veja os exemplos de resposta para [hoteis](examples/hotel.json) e [pacotes](examples/package.json)

    -   Deve estar ordena descrentemente pela quantidade de estrelas.