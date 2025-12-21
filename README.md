# Controle de Investimentos com Excel
Utilizado o Excel para criar uma ferramenta para Análise de Investimendo em FII
foram colocadas em prática a utilização células nomeadas, função VF, uso de listas e formatações diferenciadas.


# Função VF Aplica-se a

VF, uma das funções financeiras, calcula o valor futuro de um investimento com base em uma taxa de juros constante. Você pode usar VF com pagamentos periódicos e constantes ou um pagamento de quantia única. 

# Sintaxe

VF(taxa;nper;pgto;[vp];[tipo])

A sintaxe da função VF tem os seguintes argumentos:

# Taxa
Obrigatório. A taxa de juros por período.

# Nper
Obrigatório. O número total de períodos de pagamento em uma anuidade.

# Pgto
Obrigatório. O pagamento feito a cada período; não pode mudar durante a vigência da anuidade. Geralmente, pgto contém o capital e os juros e nenhuma outra tarifa ou taxas. Se pgto for omitido, você deverá incluir o argumento vp.

# Vp
Opcional. O valor presente ou a soma total correspondente ao valor presente de uma série de pagamentos futuros. Se vp for omitido, será considerado 0 (zero) e a inclusão do argumento pgto será obrigatória.

# Tipo
Opcional. O número 0 ou 1 e indica as datas de vencimento dos pagamentos. Se tipo for omitido, será considerado 0.
