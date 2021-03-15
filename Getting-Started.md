Depois de configurar seu ambiente e criar esta função em seu DB:
<pre>
CREATE OR REPLACE FUNCTION subtrairData(minhaData in DATE, diferencaDia in number)
return DATE
AS
begin
    return minhaData - NUMTODSINTERVAL(diferencaDia, 'day');
end;
</pre>

1.Abra o console

2.Execute o comando: <pre>$ git clone https://github.com/TicoYk/mv-challenge.git</pre>

3.Execute o comando: <pre>$ cd mv-challenge</pre>

4.Execute o comando: <pre>$ mvn clean install</pre>

5.Altere os seguintes valores do arquivo **application-dev.properties** de acordo com seu banco de dados: 
* spring.datasource.url=URLBANCODEDADOS
* spring.datasource.username=USUARIOBANCODEDADOS
* spring.datasource.password=SENHAUSUARIO

6.Execute o comando: <pre>$ ./mvnw spring-boot:run</pre>

7.Depois de iniciado, poderá acessar pela URL <a href="http://localhost:8080">MV-Challenge</a>