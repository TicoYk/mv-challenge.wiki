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
2.Execute o comando: <pre>$git clone https://github.com/TicoYk/mv-challenge.git</pre>
3.Execute o comando: <pre>$mvn clean install</pre>
4.Altere os seguintes valores do arquivo de acordo com seu banco de dados**application-dev.properties**:
 4.* spring.datasource.url=URLBANCODEDADOS
 4.* spring.datasource.username=USUARIOBANCODEDADOS
 4.* spring.datasource.password=SENHAUSUARIO