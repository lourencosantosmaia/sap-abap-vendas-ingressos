REPORT ZVENDAS_INGRESSOS.

* Definição da estrutura para um ingresso
TYPES: BEGIN OF ty_ingresso,
         nome_cliente    TYPE string,        " Nome do cliente
         tipo_ingresso   TYPE c LENGTH 10,   " Tipo do ingresso (inteira/meia)
         quantidade      TYPE i,             " Quantidade de ingressos
         valor_unitario  TYPE p DECIMALS 2,  " Valor unitário do ingresso
         valor_total     TYPE p DECIMALS 2,  " Valor total da compra
       END OF ty_ingresso.

* Declaração da variável de trabalho para a estrutura do ingresso
DATA: wa_ingresso TYPE ty_ingresso.

* Parâmetros de entrada na tela de seleção
PARAMETERS: p_nome TYPE string,        " Nome do cliente
            p_tipo TYPE c LENGTH 10,   " Tipo do ingresso (ex: 'inteira', 'meia')
            p_qtd  TYPE i.             " Quantidade de ingressos

* Configuração da tela de seleção
SELECTION-SCREEN SKIP 1.
SELECTION-SCREEN PUSHBUTTON /1(20) b_compr USER-COMMAND COMPRAR.

* Bloco de inicialização: Define o texto do botão
INITIALIZATION.
  b_compr = 'Comprar'.

* Bloco AT SELECTION-SCREEN: Processa as ações na tela de seleção
AT SELECTION-SCREEN.
  IF sy-ucomm = 'COMPRAR'. " Verifica se o botão 'Comprar' foi pressionado

    " Validação inicial dos campos obrigatórios
    IF p_nome IS INITIAL OR p_tipo IS INITIAL OR p_qtd <= 0.
      MESSAGE 'Preencha todos os campos corretamente.' TYPE 'E'. " Mensagem de erro
    ENDIF.

    " Declaração de variável local para o tipo de ingresso padronizado
    DATA: lv_tipo TYPE string.

    " Converte o tipo de ingresso para minúsculas e remove espaços em branco
    " Isso garante que 'Inteira', ' INTEIRA ', 'inteira' sejam tratados da mesma forma.
    lv_tipo = to_lower( condense( p_tipo ) ).

    " Valida se o tipo de ingresso é 'meia' ou 'inteira'
    IF lv_tipo <> 'meia' AND lv_tipo <> 'inteira'.
      MESSAGE 'Tipo inválido. Use: inteira ou meia.' TYPE 'E'. " Mensagem de erro
    ENDIF.

    " Atribui o valor unitário com base no tipo de ingresso padronizado (lv_tipo)
    CASE lv_tipo.
      WHEN 'inteira'.
        wa_ingresso-valor_unitario = 50.
      WHEN 'meia'.
        wa_ingresso-valor_unitario = 25.
    ENDCASE.

    wa_ingresso-nome_cliente  = p_nome.
    wa_ingresso-tipo_ingresso = p_tipo. " Mantém o tipo original inserido pelo usuário
    wa_ingresso-quantidade    = p_qtd.
    wa_ingresso-valor_total   = wa_ingresso-valor_unitario * p_qtd.

    MESSAGE 'Compra realizada com sucesso!' TYPE 'S'.
  ENDIF.