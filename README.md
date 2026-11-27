# estatistica-delegua

Operações de estatística em português, escrito em Delégua e distribuído como pacote da [Pacoteca](https://github.com/DesignLiquido/pacoteca-api) (`estatistica`).

Por ser escrito só em Delégua, o mesmo código serve ao `deldel` (o interpretador de Delégua escrito em Delégua, do [delegua-delegua](https://github.com/DesignLiquido/delegua-delegua)) e às demais realizações. A interface segue a do pacote npm [`@designliquido/delegua-estatistica`](https://github.com/DesignLiquido/delegua-estatistica), que o delegua-node usa para `importar ... de "estatistica"`.

Depende do pacote [`matematica`](https://github.com/DesignLiquido/matematica-delegua) (`aprox` e `somaElementosMatriz`), como o delegua-estatistica depende do delegua-matematica.

## Uso

```delegua
importar tudo como estatistica de "estatistica"

escreva(estatistica.media([1, 2, 3, 4]))     // 2.5
escreva(estatistica.mediana([5, 1, 3]))      // 3
escreva(estatistica.moda([3, 1, 2, 2, 3]))   // [2, 3]
```

## Funções

| Função | Descrição |
|---|---|
| `max(vetor)`, `min(vetor)` | Maior e menor valor (`-Infinity`/`Infinity` para vetor vazio, como `Math.max`/`Math.min`). |
| `media(vetor)` | Média aritmética. Lança erro sem argumento, com mais de um argumento, com argumento que não é vetor, com vetor vazio ou com elementos que não são números. |
| `ve(vetor)` | Valor esperado (média), **em texto** com 4 casas decimais (`"2.5000"`), como no delegua-estatistica. Aceita vetor, matriz linha (`[[1, 2, 3]]`) e matriz coluna (`[[1], [2], [3]]`). |
| `covar(vetor1, vetor2)` | Covariância amostral (divide por n - 1). |
| `mediana(vetor)` | Mediana. Ordena o vetor no próprio lugar, como o delegua-estatistica. |
| `moda(vetor)` | Valores mais frequentes, em ordem crescente; vetor vazio se nenhum valor se repete. |

## Testes

```sh
deldel testar testes        # ou: delegua testar
```

Para o `deldel`, instale (ou ligue) os pacotes [`testes`](https://github.com/DesignLiquido/testes-delegua) e `matematica` em `pacotes/llvm/`. No delegua-node, `importar ... de "matematica"` usa o delegua-matematica, de mesma interface.
