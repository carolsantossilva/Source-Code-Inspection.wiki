![Titulo do documento](https://github.com/anacarolinasantos/Source-Code-Inspection/blob/ae41d101e0ee549b100d2e6392cb6a4c23c54274/IMG/Titulo.png)
<br>
1. [Engenharia de Requisitos](#engenharia-de-requisitos)<br>
2. [Projeto Orientado a Objeto](#projeto-orientado-a-objetos)<br>
3. [Inspeção](#inspe%C3%A7%C3%A3o)<br>
4. [Referências](#refer%C3%AAncias)

## Engenharia de Requisitos

As estações de trem frequentemente fornecem máquinas de vender bilhetes que imprimem um bilhete quando um cliente insere a quantia correta para pagar a passagem. As máquinas mantêm uma soma do saldo do cliente durante a sessão do mesmo.

### Catálogo dos Atores
<table>
<tr>
<th>Ator</th>
<th>Descrição</th>
</tr>
<tr>
<td>Cliente</td>
<td>Usuário da máquina de vender bilhetes.</td>
</tr>
</table>

### Diagrama dos Casos de Uso
![Diagrama de Caso de Uso](https://github.com/anacarolinasantos/Source-Code-Inspection/blob/ae41d101e0ee549b100d2e6392cb6a4c23c54274/IMG/Caso-de-Uso.png)

### Especificação dos Casos de Uso
<h4>CSU01 – Inserir dinheiro</h4>
<table>
<tr>
<td><b>Identificador</b></td>
<td>CSU01</td>
</tr>
<tr>
<td><b>Nome</b></td>
<td>Inserir dinheiro</td>
</tr>
<tr>
<td><b>Atores</b></td>
<td>Cliente</td>
</tr>
<tr>
<td><b>Sumário</b></td>
<td>Uma quantia de dinheiro é inserida na máquina. É importante ressaltar que essa quantia sempre é representada por uma única nota de papel-moeda.</td>
</tr>
<tr>
<td><b>Complexidade</b></td>
<td>Médio</td>
</tr>
<tr>
<td><b>Regras de Negócio</b></td>
<td>N/D</td>
</tr>
<tr>
<td><b>Pré-condições</b></td>
<td>É exibida a mensagem do valor do ticket e que não é possível devolver troco em moedas.</td>
</tr>
<tr>
<td><b>Pós-condição</b></td>
<td>O valor inserido é adicionado ao saldo total disponível.</td>
</tr>
<tr>
<td><b>Pontos de Inclusão</b></td>
<td>N/D</td>
</tr>
<tr>
<td><b>Pontos de Extensão</b></td>
<td>N/D</td>
</tr>
</table>
 
<table>
<tr>
<th colspan="2">Fluxo Principal</th>
</tr>
<tr>
<th>Ações do Ator</th>
<th>Ações do Sistema</th>
</tr>
<tr>
<td>1. O Cliente insere uma nota de papel-moeda</td>
<td></td>
</tr>
<tr>
<td></td>
<td>2. O Sistema mostra uma mensagem informando para o Cliente aguardar alguns instantes.</td>
</tr>
<tr>
<td></td>
<td>3. O Sistema valida a nota de papel-moeda inserida.</td>
</tr>
<tr>
<td></td>
<td>4. O Sistema adiciona o valor ao saldo disponível.</td>
</tr>
<tr>
<td></td>
<td>5. O Sistema informa que a nota de papel-moeda foi aceita.</td>
</tr>
<tr>
<td></td>
<td>6. O sistema informa o saldo atual. Caso de Uso é encerrado.</td>
</tr>
</table>

<table>
<tr>
<th colspan="2">Fluxo de Exceção 1: 3a. O Sistema não valida a nota de papel-moeda.</th>
</tr>
<tr>
<th>Ações do Ator</th>
<th>Ações do Sistema</th>
</tr>
<tr>
<td></td>
<td>1. O Sistema devolve a nota de papel-moeda.</td>
</tr>
<tr>
<td></td>
<td>2. Enquanto o Cliente não retirar a nota de papel-moeda, o Sistema informa que a nota de papel-moeda é inválida.</td>
</tr>
<tr>
<td>3. O Cliente retira a nota de papel-moeda.</td>
<td></td>
</tr>
<tr>
<td></td>
<td>4. Volta ao passo 6 do Fluxo Principal.</td>
</tr>
</table>

<h4>CSU02 – Solicitar bilhete</h4>
<table>
<tr>
<td><b>Identificador</b></td>
<td>CSU02</td>
</tr>
<tr>
<td><b>Nome</b></td>
<td>Solicitar bilhete</td>
</tr>
<tr>
<td><b>Atores</b></td>
<td>Cliente</td>
</tr>
<tr>
<td><b>Sumário</b></td>
<td>Um único bilhete de transporte é impresso.</td>
</tr>
<tr>
<td><b>Complexidade</b></td>
<td>Fácil</td>
</tr>
<tr>
<td><b>Regras de Negócio</b></td>
<td>N/D</td>
</tr>
<tr>
<td><b>Pré-condições</b></td>
<td>N/D</td>
</tr>
<tr>
<td><b>Pós-condição</b></td>
<td>Um bilhete é impresso e seu valor é debitado do saldo disponível.</td>
</tr>
<tr>
<td><b>Pontos de Inclusão</b></td>
<td>N/D</td>
</tr>
<tr>
<td><b>Pontos de Extensão</b></td>
<td>N/D</td>
</tr>
</table>
 
<table>
<tr>
<th colspan="2">Fluxo Principal</th>
</tr>
<tr>
<th>Ações do Ator</th>
<th>Ações do Sistema</th>
</tr>
<tr>
<td>1. O Cliente solicita impressão do bilhete de transporte.</td>
<td></td>
</tr>
<tr>
<td></td>
<td>2. O Sistema verifica o saldo e emite o bilhete.</td>
</tr>
<tr>
<td></td>
<td>3. O sistema informa o saldo atual. Caso de Uso é encerrado.</td>
</tr>
</table>

<table>
<tr>
<th colspan="2">Fluxo de Exceção 1: 2a. O saldo é insuficiente para emissão do bilhete.</th>
</tr>
<tr>
<th>Ações do Ator</th>
<th>Ações do Sistema</th>
</tr>
<tr>
<td></td>
<td>1. O Sistema informa que o saldo é insuficiente.</td>
</tr>
<tr>
<td></td>
<td>2. Volta ao passo 3 do Fluxo Principal.</td>
</tr>
</table>

<h4>CSU03 – Solicitar troco</h4>
<table>
<tr>
<td><b>Identificador</b></td>
<td>CSU03</td>
</tr>
<tr>
<td><b>Nome</b></td>
<td>Solicitar troco</td>
</tr>
<tr>
<td><b>Atores</b></td>
<td>Cliente</td>
</tr>
<tr>
<td><b>Sumário</b></td>
<td>O troco é devolvido. Vale ressaltar que o troco também é em nota de papel-moeda.</td>
</tr>
<tr>
<td><b>Complexidade</b></td>
<td>Fácil</td>
</tr>
<tr>
<td><b>Regras de Negócio</b></td>
<td>N/D</td>
</tr>
<tr>
<td><b>Pré-condições</b></td>
<td>N/D</td>
</tr>
<tr>
<td><b>Pós-condição</b></td>
<td>O valor em nota de papel-moeda é devolvido e o saldo disponível é zerado.</td>
</tr>
<tr>
<td><b>Pontos de Inclusão</b></td>
<td>N/D</td>
</tr>
<tr>
<td><b>Pontos de Extensão</b></td>
<td>N/D</td>
</tr>
</table>
 
<table>
<tr>
<th colspan="2">Fluxo Principal</th>
</tr>
<tr>
<th>Ações do Ator</th>
<th>Ações do Sistema</th>
</tr>
<tr>
<td>1. O Cliente solicita devolução do saldo restante como troco.</td>
<td></td>
</tr>
<tr>
<td></td>
<td>2. O Sistema verifica o saldo e devolve a quantidade do saldo em notas de papel-moeda.</td>
</tr>
<tr>
<td></td>
<td>3. O Sistema zera o valor do saldo</td>
</tr>
<tr>
<td></td>
<td>3. O sistema informa o saldo atual. Caso de Uso é encerrado.</td>
</tr>
</table>

### Protótipos
<h4>Tela principal</h4>
![Tela Principal](https://github.com/anacarolinasantos/Source-Code-Inspection/blob/ae41d101e0ee549b100d2e6392cb6a4c23c54274/IMG/Tela-principal.png)

## Projeto Orientado a Objetos
### Diagrama de Classes Principal
![Diagrama de Classes Principal](https://github.com/anacarolinasantos/Source-Code-Inspection/blob/ae41d101e0ee549b100d2e6392cb6a4c23c54274/IMG/Classe-Principal.png)

### Diagrama de Classes de interação
![Diagrama de Classes de interação](https://github.com/anacarolinasantos/Source-Code-Inspection/blob/ae41d101e0ee549b100d2e6392cb6a4c23c54274/IMG/Classe-Interacao.png)

### Diagrama de Seqüência – Inserir dinheiro
![Diagrama de Seqüência – Inserir dinheiro](https://github.com/anacarolinasantos/Source-Code-Inspection/blob/ae41d101e0ee549b100d2e6392cb6a4c23c54274/IMG/Sequencia-Inserir.png)

### Diagrama de Seqüência – Solicitar bilhete
![Diagrama de Seqüência – Solicitar bilhete](https://github.com/anacarolinasantos/Source-Code-Inspection/blob/ae41d101e0ee549b100d2e6392cb6a4c23c54274/IMG/Sequencia-Solicitar.png)

### Diagrama de Seqüência – Solicitar troco
![Diagrama de Seqüência – Solicitar troco](https://github.com/anacarolinasantos/Source-Code-Inspection/blob/ae41d101e0ee549b100d2e6392cb6a4c23c54274/IMG/Sequencia-Troco.png)

É importante salientar que estes diagramas representam apenas o fluxo principal dos casos
de uso.

## Inspeção
Crie um relatório com o resultado da inspeção deste documento. Liste os defeitos e apresente onde foram encontrados. Classifique os defeitos por categoria (veja tabela abaixo) e quanto à severidade (baixa/média/alta).

### Tabela 1. Defeitos de requisitos [Shull 1998].
<table>
<tr>
<th>Tipos de Defeito</th>
<th>Descrição</th>
</tr>
<tr>
<td>Omissão</td>
<td>Deve-se à omissão ou negligência de alguma informação necessária ao desenvolvimento do software.</td>
</tr>
<tr>
<td>Ambiguidade</td>
<td>Ocorre quando uma determinada informação não é bem definida, permitindo assim uma interpretação subjetiva, que pode levar a múltiplas interpretações.</td>
</tr>
<tr>
<td>Fato incorreto</td>
<td>Informações dos artefatos do sistema que são contraditórias com o conhecimento que se tem do domínio da aplicação.</td>
</tr>
<tr>
<td>Inconsistência</td>
<td>Ocorre quando duas ou mais informações são contraditórias entre si.</td>
</tr>
<tr>
<td>Informação estranha</td>
<td>Informação desnecessária incluída nos requisitos do software que esta sendo desenvolvido.</td>
</tr>
</table>

### Tabela 2. Defeitos de código [Jones 2009].
<table>
<tr>
<th>Tipos de Defeito</th>
<th>Descrição</th>
</tr>
<tr>
<td>Comissão</td>
<td>Ocorre quando existe algum segmento de código que foi implementado incorretamente, i.e., cuja implementação é diferente do que foi especificado.</td>
</tr>
<tr>
<td>Inicialização</td>
<td>Ocorre quando se tenta acessar uma variável que não foi inicializada.</td>
</tr>
<tr>
<td>Computação</td>
<td>Similar ao defeito de comissão; ocorre quando um valor é definido erroneamente para uma variável.</td>
</tr>
<tr>
<td>Desempenho</td>
<td>Algumas rotinas executam comandos ou laços (loops) desnecessários.</td>
</tr>
<tr>
<td>Controle</td>
<td>Ocorre quando um comando de desvio condicional é usado de forma incorreta.</td>
</tr>
<tr>
<td>Excesso</td>
<td>Existem trechos de código irrelevantes e desnecessários.</td>
</tr>
<tr>
<td>Dados</td>
<td>Ocorre quando uma estrutura de dados é manipulada de forma incorreta (por exemplo, quando se tenta acessar um índice inexistente de um vetor/matriz).</td>
</tr>
</table>

## Referências
Pötter, H.; Schots, M. , 2011. InspectorX: _Um Jogo para o Aprendizado em Inspeção de Software._ Anais do FEES11 - Fórum de Educação em Engenharia de Software, São Paulo-SP, Brasil.
Jones, C., 2009. _Software Engineering Best Practices_, McGraw-Hill Inc., New York, USA.
Shull, F., 1998. _Developing Techniques for Using Software Documents_: _A Series of Empirical Studies_, Ph.D. Thesis, University of Maryland, College Park.
