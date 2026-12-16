# Urban Routes: Teste de Regressão

Teste de regressão do **Urban Routes**, aplicativo de rotas que calcula o tempo e o custo de viagens para diferentes tipos de transporte, desenvolvido durante o bootcamp de QA da TripleTen.

## Objetivo

Executar os casos de teste preparados pela equipe de QA, definir o status de cada um e registrar os bugs encontrados, com título, etapas, resultado esperado, resultado real e prioridade.

## Escopo

Funcionalidades do mapa e da busca de endereços:

- Rolagem, zoom e títulos de áreas e cidades no mapa
- Campos "De" e "Para" (seleção, pesquisa, pino de endereço e limpeza do campo)
- Objetos 3D, edifícios, estações de metrô, pontos de referência e parques
- Modos de visualização: tela cheia, relevo e satélite
- Janela de informações de um local
- Modo Street View
- Informações do aplicativo (logotipo)

## Resultados

| Casos de teste | Aprovados | Reprovados | Sem status registrado |
|---|---|---|---|
| 24 | 14 | 9 | 1 |

Foram registrados **9 bugs**, classificados por prioridade:

| Prioridade | Quantidade |
|---|---|
| Alta (crítico ou grave) | 3 |
| Média (grave ou pequeno) | 3 |
| Baixa (trivial) | 3 |

### Exemplos de bugs encontrados

- **Alta, crítico:** ao preencher os campos "De" e "Para", o pino de endereço não aparece no mapa
- **Alta, grave:** ao ativar a tela cheia, os campos "De" e "Para" somem da tela
- **Média, grave:** não é possível pesquisar estações de metrô no campo "Para" (digitando "Subway", nada acontece)
- **Média, pequeno:** o ícone "X" para fechar a janela de informações de um local não aparece
- **Baixa, trivial:** os títulos de áreas e cidades no mapa são clicáveis, e não deveriam ser

## Técnicas e Ferramentas

- **Técnicas:** teste de regressão, execução de casos de teste, definição de status (Aprovado e Reprovado), relatório de bugs com prioridade
- **Documentação:** Google Sheets
- **Navegador:** Google Chrome

## Conteúdo do Repositório

- `Urban_Routes_Teste_de_Regressao.xlsx`: casos de teste com status e relatórios de bug (2 abas)

## O que aprendi

- Executar casos de teste de uma documentação existente e registrar o status de cada um
- Escrever relatórios de bug claros e reproduzíveis, com resultado esperado e real
- Classificar bugs por prioridade e impacto no usuário
- Identificar diferenças entre o comportamento esperado e o comportamento real de um aplicativo

## Melhorias Possíveis

- Reexecutar os casos de teste após as correções (reteste)
- Automatizar os casos mais repetitivos do teste de regressão
- Ampliar a cobertura para outros navegadores e resoluções
