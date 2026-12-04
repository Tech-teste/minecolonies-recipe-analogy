# Validação de receitas e telas

A build em teste é 0.8.0-beta.1, com Minecraft 1.21.1, NeoForge
21.1.265, MineColonies 1.1.1420 e BlockUI 1.0.209. O perfil de
validação roda em segundo plano com uma cópia da colônia.

## Critérios por módulo de profissão

| Verificação | Evidência |
| --- | --- |
| Escopo da profissão | Registro de construções do MineColonies e módulos de fabricação encontrados em runtime |
| Tela e prévia | Tela nativa aberta para o módulo aplicável, receita visível e espaços vazios preservados |
| Ensino convencional | Receita cadastrada com os mesmos ingredientes montados e sem registro dinâmico |
| Ensino dinâmico | Receita cadastrada, com registro no servidor e as variantes aceitas pela receita de origem |
| Produção | Pedido real atribuído ao trabalhador, consumo do material alternativo e entrega da quantidade esperada |
| Pedido fabricável | Pedido real aparece no atalho, seleção ensina uma receita válida e a lista atualizada mostra o resultado |
| Módulos fora do escopo | Tipo de fabricação registrado, ausência de ensino compatível e motivo documentado |

Uma prévia ou a mensagem de entrada no fluxo de ensino não prova
que o trabalhador produziu e entregou o item. Testes de compatibilidade
do filtro são registrados separadamente dos testes completos em jogo.

## Mídia

- PT-BR: capturas reais do botão Dinâmica nas duas posições, com uma receita de gravetos, e GIF de ensino.
- EN: as capturas e o GIF devem usar a interface em inglês, com os botões traduzidos pelo próprio jogo.
- Atalho: registrar a lista antes da abertura, a escolha do pedido e o resultado confirmado no jogo antes de montar o GIF.

## Resultados observados

- A triagem em runtime percorreu 54 tipos de edifício do registro de
  MineColonies. Encontrou 34 módulos de fabricação em 23 tipos de
  edifício. Em 13 módulos o filtro aceitou ao menos uma receita vanilla
  de bancada. A matriz detalhada registra a diferença entre triagem,
  teste de tela e produção.
- Na serraria, o modo dinâmico registrou quatro gravetos como saída e
  gravou a receita no servidor. O modo convencional foi conferido na
  própria tela, com o botão em Dinâmica: Não.
- O atalho mostrou pedidos ativos de quatro baús. Ao selecionar a linha,
  o servidor salvou uma receita de baú e a lista da serraria passou de
  uma para duas receitas. Nesta instância com vários mods, a receita
  escolhida foi ars_nouveau:archwood_to_chest. O atalho ensinou uma
  conversão de baú, e este ensaio não validou disponibilidade desse
  ingrediente nem a entrega dos quatro baús.
- A janela de pedidos usa controles do MineColonies. Na escala capturada,
  o botão Selecionar aparece truncado. A captura mantém a interface real.

## Atalho em EN e PT-BR

O teste em inglês repetiu o mesmo fluxo em uma cópia independente:
pedido ativo, abertura de Craftable requests, seleção, gravação no
servidor e mudança da lista de uma para duas receitas. Os GIFs de cada
idioma foram montados com três capturas desse idioma, sem traduzir textos
na imagem. A seleção da receita com Ars Nouveau também se repetiu em EN.

## Ensino e tela por profissão

Os 13 módulos com receita vanilla aceita pela triagem também foram
testados em edifícios reais de nível 3 na cópia da colônia. Cada módulo
recebeu uma receita de teste pelo serviço de ensino e exibiu a receita
na lista nativa. As telas estão no [painel de evidências](profissoes-beta.1.jpg).

| Edifício ou função | Receita exercitada |
| --- | --- |
| Ferraria | Cortador de pedras |
| Construtor | Cortador de pedras |
| Laticínios | Bolo |
| Agricultura | Terra infértil |
| Mineração | Cortador de pedras |
| Serraria | Placa de pinheiro |
| Alvenaria | Cortador de pedras |
| Vidraçaria | Painel de vidro tingido de rosa |
| Tinturaria | Vidro tingido de verde |
| Flecheiro | Cama cinza |
| Mecânica | Alçapão de cobre oxidado encerado |
| Plantação | Livro e pena |
| Cozinha | Alga seca em bancada |

O teste por módulo chamou o serviço de ensino com um edifício e uma
colônia reais e conferiu a lista no cliente. Ele não equivale a testar
cada receita possível, cada modo de ensino em cada profissão ou a
entrega autônoma de todos os produtos. A serraria também foi exercitada
pelo botão da tela nativa e pelo atalho de pedidos nos dois idiomas.

## Consumo de ingrediente alternativo

A receita de gravetos foi ensinada com tábuas de carvalho. No teste de
produção do módulo real da serraria, o trabalhador estava atribuído e
tinha tábuas de bétula, sem carvalho no inventário de fabricação.
A resolução retornou bétula como ingrediente concreto. A fabricação
consumiu duas tábuas de bétula (estoque de 4 para 2) e gerou quatro
gravetos (de 0 para 4).

Este ensaio executou o método de fabricação do módulo. A entrega pelo
cidadão ou transportador e a substituição de ingredientes nas demais
profissões exigem testes separados.
