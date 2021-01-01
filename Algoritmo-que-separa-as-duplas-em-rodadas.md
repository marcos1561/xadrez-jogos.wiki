#  Funcionamento 
Após ter sido gerado uma lista com todos os jogos possíveis dentre os n jogadores, o algoritmo tenta preencher rodada por rodada da seguinte forma:

* Uma ponteiro vai varando jogo por jogo, na lista com todos os jogos, e tentando colocar ele na rodada. Sempre que ele consegue colocar um jogo na rodada, o ponteiro continua onde ele estava. para tentar colocar o próximo jogo (ele não retorna para o começa da lista com todos os jogos). Esse processo só acaba quando a rodada estiver completa.

* Caso ele não consiga colar nenhum jogo na rodada, é excluído o último jogo que foi colocado na rodada e o ponteiro retorna no jogo posterior a esse que foi excluído.

* Caso o jogo a ser excluído da rodada seja o último da lista com todos os jogos, é excluído os dois últimos jogos que estão na rodada e o ponteiro retorna no jogo posterior do penúltimo jogo que está sendo excluído.

* Caso a rodada tenha somente um jogo e é necessário excluir dois jogos da rodada, o código para e recomeça com um novo arranjo para a lista com todos os jogos.

* Quando uma rodada é completa, os jogos dessa rodada são removidos da lista que contém todos os jogos, e é tentando preencher a próxima rodada. Esse processo é repetido até preencher todas as rodadas.