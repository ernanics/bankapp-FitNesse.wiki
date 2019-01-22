# Let's start

**Passo 1 - Criando o projeto no Eclipse**
* No eclipse, baixe o master do Projeto e crie uma branch chamada: **FitEx002**.
> Como criar o projeto no Eclipse?
> Clique com o botão direito no **Project Explorer**, no menu de contexto clique em **Import**, escolha a opção **Project from Git** e clique em **Next**. Na sequência, escolha a opção **Clone URI**.No campo **URI** informe: https://github.com/ernanics/bankapp-FitNesse.git. Clique em **Next**, **Next**, **Next**.
>
> Feito o clone do repositório, selecione a opção **Import using the New Project wizard** e clique em **Finish**
>
> No **Project Wizard** selecione a opção **Java Project** e clique em **Next**.
>
> Desmarque a opção **Use default location** e preencha o campo **Location** com o caminho onde o eclipse fez o clone do projeto Git, por exemplo: C:\Users\username\git\bankapp-FitNesse, automaticamente o campo **Project name** será preenchido com bankapp-FitNesse. Clqie em **Finish**
>
> No *Project Explorer*, clique com o botão direito sobre o projeto. No menu de contexto clique em: **Build Path** -> **Configure Build Path**. Verifique se a Library JUnit está adicionado ao projeto, se não estiver: Clique em **Add Library**, selecione **JUnit**, clique em **Next** e selecione JUnit4. Verifique também se todos os jars da pasta lib do projeto também estão no build path. Para isso, clique em **Add JARSs...**, abra a pasta **lib** do projeto **bankapp-FitNesse** e verifique que todos os jars já estão no build path.
>
> Finalizada a configuração, faça um clean no projeto (**Project**-> **Clean**).
>
> Agora clique com o botão direito sobre o projeto. No menu de contexto acione: **Team**->**Switch To**->**New Branch...**
>
> Preencha o campo **Branch name** com **FitEx002** e clique em **Finish**
>
> Pronto! O Projeto está configurado e você está trabalhando em uma branch própria.


**Passo 2 - Executar o fitnesse-stadalone**
* Os testes de aceitação escritos utilizado o Fit ficam armazenados em uma Wiki, e sua execução também é realizada a partir desta Wiki. A versão standalone do Fit permite rodar essa Wiki localmente, para fazer isto, siga as instruções abaixo:
> Abra um terminal (Prompt de Comando) e vá para a raiz do projeto: **cd C:\Users\username\git\bankapp-FitNesse**
>
> Então execute o comando **java -jar fitnesse-standalone.jar**
>
> O serviço da Wiki será iniciado na porta 80, caso a porta 80 da sua máquina esteja ocupada, selecione uma outra porta usando o argumento -p <número da porta>, exemplo, **java -jar fitnesse-standalone.jar -p 8080**
>
> Quando aparecer a mensagem no terminal **Starting FitNesse on port: 8080**, abra um navegado e acesse a url http://localhost:<número da porta>. Atenção, não feche o terminal, senão você irá finalizar o serviço.

**Passo 3 - Configurar Wiki**
* Na página principal, clique em **Testes de Aceitação - BankApp**
* Clique no botão **Edit** e altere os seguintes valores, para valores correspondentes da sua máquina:
> Localização das Fixtures (glue code)
> classpath: /Users/ernani/Documents/GitHub/bankapp-FitNesse/bankapp
>
> Biblioteca FitLibrary[?] e dependências
> classpath: /Users/ernani/Documents/GitHub/bankapp-FitNesse/fitnesse-standalone.jar
> classpath: /Users/ernani/Documents/GitHub/bankapp-FitNesse/fitlibrary-2.0.jar
> classpath: /Users/ernani/Documents/GitHub/bankapp-FitNesse/lib/*.jar

**Passo 4 - Execução de Testes**
* Na página do projeto **Testes de Aceitação - BankApp** (http://localhost:<numero da porta>/BankApp), clique em: **C A I X A_ E L E T R O N I C O_ Sacar Dinheiro**
* Clique em **Suite**, então o sistema irá executar todos os testes de aceitação. Você pode executar teste a teste clicando nos links dentro da Suite de testes e clicando no botão **Test**

**Passo 5 - Codificação do glue code**
* Quando utilizamos Fit Tables chamamos o glued code de Fixtures. Então, agora é a hora de criar as Fixtures no seu projeto. O nome das classes está definido no próprio teste, por exemplo br.ufsc.fit.fixtures.WithDrawActionFixtureTest, esta classe deverá estender ActionFixture. Dê uma olhada nos exemplos na branch FitEx001. Execute os testes até obter sucesso em todos. 

Mais informações em: http://fitnesse.org