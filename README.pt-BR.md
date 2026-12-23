# LTE-U Coexistence Lab

[English](README.md)

Explore como uma meta de disponibilidade observada afeta o número de slots de espectro não licenciado que um sistema LTE-U simulado pode planejar usar. O laboratório estima uma capacidade por canal a partir de um CSV com observações de slots livres. A execução usa a biblioteca padrão do Python 3.9 ou posterior.

Para contribuir, escolha uma [tarefa para iniciantes](https://github.com/henrivalle/lteu-coexistence-lab/contribute) e execute a verificação rápida no [guia de contribuição](CONTRIBUTING.md).

```bash
python3 -m lteu_lab examples/synthetic.csv --target 80
python3 -m lteu_lab examples/synthetic.csv --target 95
python3 -m unittest discover -s tests -v
```

A primeira execução retorna dois slots no `lab-a` e cinco no `lab-b`, ambos disponíveis em quatro de cinco observações. Com a meta de 95%, cinco de cinco observações precisam sustentar a estimativa, que cai para zero e um slot, respectivamente. Compare os resultados e discuta o que mudaria com uma amostra maior.

## Entrada e interpretação

O CSV tem as colunas `channel` e `free_slots`. Cada linha é uma observação de mesmo peso para um canal. Os rótulos de canal aceitam até 64 letras e dígitos ASCII, sublinhados, pontos ou hífens e começam por letra ou dígito. Os slots livres são inteiros não negativos. A meta é um percentual inteiro de 1 a 100, com padrão de 90.

Para cada canal, o programa estima a maior quantidade inteira de slots que pelo menos o percentual-alvo de observações sustenta. A saída traz os slots, a quantidade de observações que os sustentam, o tamanho da amostra e a meta. A estimativa descreve a amostra de cada canal individualmente. Ela não mede a disponibilidade conjunta dos canais nem garante disponibilidade futura.

### Como a meta funciona em amostras pequenas

Multiplique o tamanho da amostra pelo percentual da meta e arredonde para cima até obter um número inteiro de observações. Em seguida, ordene as quantidades de slots livres da maior para a menor e use o valor na posição correspondente. Toda observação com pelo menos essa quantidade de slots conta como suporte, então empates no ponto de corte podem elevar a contagem acima do mínimo.

Por exemplo, o canal `lab-a` tem cinco observações: 8, 4, 4, 2 e 0 slots em ordem decrescente. Uma meta de 80% exige 4 de 5 observações, então o quarto valor (2 slots) é o maior suportado. Com a meta de 95%, o cálculo dá 4,75 observações, que arredondamos para 5. O resultado é o quinto valor (0 slots). Com cinco observações, o percentual de suporte varia em passos de 20 pontos percentuais.

Com apenas três observações de um canal (1, 3 e 5 slots livres), a meta de
66% exige pelo menos 2 de 3 observações: 3 slots atingem essa meta. Já a meta
de 67% exige as 3 observações, então apenas 1 slot atinge a meta. O limite
muda porque, ao arredondar para cima, 66% de 3 dá 2, enquanto 67% de 3 dá 3.

## Contexto da pesquisa

O laboratório usa uma ideia simplificada da pesquisa pública da UFG sobre coexistência LTE-U e alocação estocástica de recursos. A implementação e os exemplos foram escritos para este projeto. O modelo completo da pesquisa inclui decisões sobre demanda de usuários e custos de infraestrutura. [Dissertação da UFG](https://repositorio.bc.ufg.br/tede/items/c5e3a766-3108-4456-8739-180398accbea) · [Artigo do SBRC](https://doi.org/10.5753/sbrc.2018.2459)

O código está disponível sob a licença [MIT](LICENSE). Ao reportar um problema, inclua o comando, a versão do Python e um CSV sintético pequeno.
