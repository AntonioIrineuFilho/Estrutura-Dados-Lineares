# HEAP

Min Heap -> Pai sempre menor que os filhos.

Max Heap -> Pai sempre maior que os filhos.

## Implementação

Sentinela para o raiz e para o último elemento.

Métodos: min(), insert(int key), removeMin(), upheap(), downheap(), size(), isEmpty().

### insert

Se o HEAP estiver vazio, apenas aplica o insert direto nos sentinelas.

Se o HEAP possuir apenas a raiz, insere no filho esquerdo e faz o upheap.

