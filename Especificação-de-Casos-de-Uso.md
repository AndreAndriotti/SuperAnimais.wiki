# Caso de Uso: _Inserir Sequência_

## Histórico de Revisão

| Data | Versão | Descrição | Autores |
| ---- | ------ | --------- | ----- |
| 26/04/2022 | 1.0 | Especificação do Cenário | André Philipe Andriotti de Moraes <br/> Claudionor Domingues da Silva <br/> Gabriel Kazuiti Aiura <br/> Thayná Gomes da Silva |

***

> Esta seção diz respeito ao caso de uso "Inserir Sequência" do jogo _Super Ani+_ e suas especificações.

|     |     |
| --- | --- |
| Identificador      | UC001          |
| Nome               | Inserir Sequência |
| Atores             | Jogador (principal) |
| Sumário            | Permitir o jogador inserir sequências no decorrer da partida |
| Complexidade       | Alta |
| Pré-condições      | Partida inicializada  <br/> Sequência original apresentada ao jogador |
| Pós-condições      | Sequência registrada e validada no sistema |
| Pontos de Inclusão | Não há |
| Pontos de Extensão | Não há |

***

## Fluxo Principal

| Ações do Ator                                            | Ações do Sistema                                         |
| -------------------------------------------------------- | -------------------------------------------------------- |
| 1. Jogador desliza o dedo sobre a tela de acordo com a sequência dos animais. | 2. Sistema armazena a direção inserida. <br/> 3. Sistema converte a direção em seu respectivo animal e o armazena na sequência do jogador. <br/> 4. Sistema compara a sequência original à sequência do jogador. <br/> 5. Sistema notifica de modo audiovisual se o jogador acertou ou não a sequência. <br/> 6. Sistema insere um animal à sequência original. <br/> 7. Sistema incrementa a pontuação. |

***

## Fluxos Alternativos

#### Fluxo Alternativo - Passo 6 - Jogador insere uma sequência incorreta.

| Ações do Ator                                            | Ações do Sistema                                         |
| -------------------------------------------------------- | -------------------------------------------------------- |
| | 6. Sistema exibe a pontuação final. <br/> 7. Sistema encerra a partida. |

***
