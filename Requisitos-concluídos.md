Crud Cliente

![](https://ibb.co/FJkNtwL)

Crud Conta, Telefone, Endereço

![](https://ibb.co/XXY80h2)

Transações

`
`public Transacao registrarTransacao(Long contaId, Transacao transacao){`
   `Conta contaAtual = this.contaRepository.findById(contaId).get();`
   `Double valor = this.creditarXPTO(contaAtual);`
   `// Adicionando Taxa a o valor da transação`
   `if( transacao.getTipo().equals(TipoTransacao.DESPESA)){`
       `transacao.setValor(transacao.getValor() + valor);`
   `} else {`
       `transacao.setValor(transacao.getValor() - valor);`
   `}`
        
   `transacao.setIdentificador("");`
   `transacao.setConta(contaAtual);`
   `return this.transacaoRepository.save(transacao);`
`}`

private Double creditarXPTO(Conta conta){
    Integer numeroTransacoes = 
        this.transacaoRepository.findTransacaoCountByClienteAndDate(
            conta.getCliente().getId(), 
            LocalDate.now(), 
            30
            );
    Cliente xpto = this.clienteRepository.findByNome("XPTO");
    Double valor;
    Conta contaXPTO = xpto.getContas().get(0);

    if(numeroTransacoes <= 10) {
        valor = Double.valueOf(1);
    } else if(numeroTransacoes <= 20) {
        valor = Double.valueOf(0.75);
    } else {
        valor = Double.valueOf(0.50);
    }
    
    this.transacaoRepository.save(
        new Transacao(TipoTransacao.RECEITA, valor, contaXPTO, conta.getCliente().getId().toString())
        );
    return valor;
}
`