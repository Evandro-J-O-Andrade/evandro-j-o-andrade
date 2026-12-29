# Como uma verificação de SEO passou deixando 24 páginas de fora

[Voltar ao perfil](../README.md) · [Projeto J&S Empregos](https://github.com/Evandro-J-O-Andrade/jstercerizados)

Na revisão da J&S, comparei o relatório do gerador com o do verificador. Os dois indicavam sucesso, mas contavam conjuntos diferentes.

| Grupo | Geradas | Conferidas pelo verificador anterior |
| --- | ---: | ---: |
| Páginas gerais | 21 | 21 |
| Vagas | 20 | 20 |
| Serviços | 20 | 20 |
| Artigos | 6 | 0 |
| Regionais | 18 | 0 |
| **Total naquela execução** | **85** | **61** |

## O teste que faltava

O verificador conhecia apenas parte das categorias. Na revisão local, ampliei a conferência para incluir os grupos omitidos. Fixar o número 85 no teste teria criado outro problema. O catálogo muda sempre que uma vaga entra ou sai.

Este exemplo em JavaScript mostra como comparar os caminhos esperados com os encontrados depois de normalizá-los pela mesma regra de URL canônica.

```js
function compararRotas(esperadas, encontradas) {
  const origem = new Set(esperadas)
  const destino = new Set(encontradas)
  return {
    ausentes: [...origem].filter(url => !destino.has(url)),
    extras: [...destino].filter(url => !origem.has(url))
  }
}
```

Dois conjuntos de 85 endereços ainda podem conter páginas diferentes. Por isso, além dos totais, quero ver quais URLs ficaram de fora e quais sobraram.

## O que verificar depois do build

1. Comparar os sitemaps com o inventário dos HTMLs gerados.
2. Verificar se o pacote aprovado corresponde à versão publicada.
3. Consultar os endereços públicos e conferir resposta HTTP, conteúdo e canonical.
4. Acompanhar indexação e desempenho no Search Console separadamente.

Essa separação ajuda a decidir onde investigar. Se o HTML existe no pacote e o endereço retorna 404, começo conferindo a versão publicada e a pasta servida pela hospedagem.

[Orquestração do build](https://github.com/Evandro-J-O-Andrade/jstercerizados/blob/main/scripts/seo-orchestrator.mjs)
