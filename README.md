# FarmaControl

Projeto acadêmico em Java para cadastrar medicamentos, consultar estoque e simular vendas no terminal. As operações usam um vetor de até 50 itens e mantêm os dados em memória durante a execução.

## O que dá para testar

- Cadastrar um medicamento com código único, preço, quantidade e mês de validade.
- Consultar um item, listar estoques e registrar vendas com baixa de quantidade.
- Bloquear a venda de um item vencido ou de uma quantidade acima do estoque.
- Conferir alertas de validade e estoque baixo e consultar o resumo de vendas e faturamento.

## Como executar

Com o JDK 17 ou mais recente instalado, rode a partir da raiz do repositório.

```shell
javac --release 17 -encoding UTF-8 -d out src/FarmaControl.java
java -cp out FarmaControl
```

## Exemplo de uso

1. Informe `122026` como mês de referência. O formato é `MMAAAA`.
2. Selecione `1` e cadastre o código `101`, nome `Item de exemplo`, preço `10`, quantidade `12` e validade `062027`.
3. Selecione `4`, informe o código `101` e venda duas unidades. O estoque cai para 10 e a venda soma R$ 20 ao faturamento.
4. Use `2` para consultar o item e `6` para abrir o relatório geral.

O menu e o fluxo de validação estão em [`src/FarmaControl.java`](src/FarmaControl.java).
