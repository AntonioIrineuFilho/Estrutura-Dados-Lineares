# Dicionários

## Tabela Hash

Manipulação de dados em O(1), através de funções de dispersão.

Estrutura chave-valor, em que o valor será o índice do vetor e a chave o dado localizado na posição referente ao índice.

A função de dispersão atua convertendo a chave em um valor inteiro refente a um índice do vetor.

É interessante que a função de dispersão considere o tamanho do vetor ao calcular o índice.

**Para a tabela de dispersão, é interessante utilizar o módulo por números primos para reduzir as colisões. Ou seja, é bom o vetor ter tamanho primo.**

### Fator de carga

Quantidade de chaves a serem inseridas / Tamanho do vetor.

Quanto mais perto de 0 -> Mais posições vazias -> Maior consumo de memória desnecessário.

Quais mais perto de 1 -> Mais posições preenchidas -> Poucas posições vazias dificultando tratamento de colisões.

### Tratamento de colisões

#### Encadeamento exterior

As chaves da colisão são armazenadas em uma lista encadeada externa.

As posições do vetor armazenam a referência para a primeira chave da lista encadeada.

### Encadeamento interior

#### Heterogêneno

Uma parte do array né reservada para as colisões.

Sempre que houver colisão, a chave deve ser mandada para a próxima posição livre na partição das colisões.

Na busca, quando a chave não for encontrada no índice dela, a seção de colisões deve ser iterada.

Na remoção, é necessário diferenciar espaço vazio de disponível.

**Disponível quer dizer que havia chave ali e foi removida, ou seja, a busca deve continuar.**

Vazio indica que não há nem nunca houve a chave, então a busca pode encerrar.

#### Homogêneo (Linear Probing)

Se houver colisão a chave deve ser adicionada na próxima posição vazia, sem partição especial para as colisões.

Se, ao tentar adicionar uma chave, já houver chave no índice dele, então ou é uma chave de outro índice que foi alocada para lá ou uma colisão de chaves mapeadas para o mesmo índice via função de dispersão.

Em qualquer caso, essa chave deve ser alocada para o próximo índice vazio ou disponível.

Importante frisar: Se o fator de carga for alto e houver poucas posições vazias, a busca, inserção e remoção serão praticamente O(n).

**Além disso, é importante diferenciar o vazio de disponível, pois o vazio é uma condição de parada, enquanto mesmo se a chave não estiver ali mas a flag for disponível, significa que pode estar alocada em outra posição devido colisão.**

#### Hash Duplo

Utiliza duas funções de dispersão.

A primeira calcula o índice original, enquanto a segunda calcula a constante de salto, ou seja, o valor que será somado ao índice original em caso de colisão.

A ideia é dar um salta sempre que houver colisão, ou seja, somar a constante de salto ao valor atual até achar posição livre.

Para evitar que os saltos gerem índices fora do array, a soma deve ser circular, **(índice inicial + número do salto * constante do salto) % tamanho máximo do array**.
