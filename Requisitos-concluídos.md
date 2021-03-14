Crud Cliente

![](https://i.ibb.co/vmCg8P6/Untitled.png)

Crud Conta, Telefone, Endereço

![](https://i.ibb.co/8MYcvWK/img2.png)

Transações

![](https://i.ibb.co/SXVBCzq/img3.png)
![](https://i.ibb.co/yQyDf31/img4.png)

Relatórios

Podem se encontradas as imagens aqui: <a href="https://drive.google.com/drive/u/0/folders/1jPher8eL9-vPvWWj02n7euOqtMPGwFb3"> Imagens </a>

Função ORACLE

<pre>
CREATE OR REPLACE FUNCTION subtrairData(minhaData in DATE, diferencaDia in number)
return DATE
AS
begin
    return minhaData - NUMTODSINTERVAL(diferencaDia, 'day');
end;
</pre>

Utilizada em: 

<pre>
@Repository
public interface TransacaoRepository extends CrudRepository<Transacao, Long>{
    @Query(value="SELECT transacao FROM Transacao transacao WHERE transacao.dataCriacao > subtrairData(:date, :days)")
    List<Transacao> findTransacaoWithDayDifferenceByDay(@Param("date") LocalDate date, @Param("days")Integer days);
</pre>

Por favor, caso tenha interesse, criei diversas Queries na classe TransacaoRepository, caso queira olhar.