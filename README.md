# Guia De Desenvolvimento da Central de Monitoramento

Esse repositório vai servir como um guia geral de como contribuir para os projetos da central de monitoramento

Todo projeto possuirá(e SEMPRE que um novo projeto for criado, essas sessões precisarão ser criadas também) uma série de sessões de informação que vão falar sobre o projeto. Essas sessões podem estar em arquivos diferentes, ou em um mesmo arquivo. 
A única sessão que SEMPRE deverá possuir um arquivo para sí é a README, que deverá possuir um arquivo chamado README.md na raiz do repositório em questão.

| README | Tecnologias | Guia do Projeto | Guia de Estilo | Guia de segurança |
| ------ | ------ | ------ | ------ | ------ |
| O arquivo README é uma visão geral do projeto. Este arquivo possuirá uma descrição simples do que o projeto é e o que ele busca realizar. Este arquivo também deverá possuir partes que indiquem onde se encontram as outras sessões do projeto(ou, caso pertinente, incluir em si próprio essas outras sessões. | A sessão de "Tecnologias" descreverá quais são as tecnologias utilizadas. Não é necessário descrever as linguagens de programação que estão sendo utilizadas, pois se espera que para a pessoa contribuir para o projeto em questão, ela já possua conhecimento prévio sobre a linguagem sendo utilizada. Esta descrição pode incluir coisas como: qual o framework que está sendo utilizado, o que este framework pretende alcançar e qual o motivo deste mesmo ter sido escolhido, quais as bibliotecas mais importantes para o projeto, e como utilizá-las. Preferencialmente, coloque uma descrição básica de como utilizar as tecnologias ou links para recursos disponíveis para que essas mesmas sejam ensinadas(recursos internos ou externos) | O guia do projeto deve descrever de forma mais aprofundada que o README o que é o projeto, qual o seu objetivo, qual a organizaão geral do código no projeto além dos diagramas do projeto(ou uma indicação de onde esses podem ser encontrados). Este arquivo não deve descrever de maneira profunda o funcionamento do projeto, pois isso pode estar sujeito a alterações frequentes, apenas uma visão superficial de como o mesmo está organizado. Sempre que ocorrer uma mudança mais profunda, esta sessão deverá ser atualizada para refletir a nova organização do projeto | O guia de estilo deverá conter os guias gerais para a organização do código nos projetos. Desde estilos de nomeação, como "qual o padrão de nomeação de variáveis, funções, classes, etc..." até estilos de organização de código como "funções não deverão ter mais de 40 linhas". Todas as regras de como o código deverá ser organizado que não são pertinentes ao guia do projeto deverão estar disponíveis no guia de estilo. Além das coisas citadas acima, o guia de estilo também deverá conter um guia para como as contribuições para o projeto devem ser formatadas, como um guia para commits, como mudanças devem ser integradas ao projeto, etc... | O guia de segurança deverá conter regras para que seja mantida a segurança do projeto. Essa segurança pode ser a segurança do desenvolvimento(como "nunca utilizar o código do projeto X ou partes do módulo Y com chats de IA" ou "Todas as mudanças desse projeto devem ser feitas apenas no servidor git interno à rede da central") até orientações de segurança para como o programa deve ser organizado para evitar falhas na segurança no ambiente de produção(como "Nenhuma página com informação sensível deve ser renderizada no cliente" ou "Todos os endpoints devem passar por uma verificação de um middleware para validação das credenciais")   | 


As sessões acima poderão estar em arquivos dentro do repositório ou dentro de uma wiki criada para o projeto.

## Tecnologias
  - Esta seção deverá conter uma explicação das tecnologias mais importantes para o projeto em questão. Sejam elas frameworks, bibliotecas, etc...
  - Para cada tecnologia, ela deverá ter uma explicação sobre o que ela é, por que está sendo utilizada, como ela é organizada e explicações ou links para explicações de como ser utilizdas. 

## Guia do Projeto 
  - Esta seção deverá conter uma explicação mais aprofundada sobre o projeto que o README. Ela deve explicar a organização do código do projeto, onde cada seção do código deve estar contida, qual a função de cada parte do programa, além uma explicação sobre as features atuais e planejadas.

## Guia de Estilo
  - O guia de estilo deverá conter no mínimo 2 seções, sendo elas: Estilo de Código e Estilo de Contribuição. O guia de estilo poderá conter outras seções conforme a necessidade do projeto, alguns exemplos são: Estilo de Interface, Estilo de Endpoints, etc...
    - Estilo de Código: Esta seção deverá conter como o código deverá ser estruturado. Isso inclui nomeação de arquivos, classes, funções e variáveis, como os blocos de código devem ser organizados, qual a organização dos arquivos do projeto, espaçamento, tabulação, etc...
    - Estilo de Contribuição: Esta seção deverá conter todas as intruções de como as contribuições aos projetos devem ser feitas. Caso o projeto esteja em algum repositório, essas instruções conterão informações como: qual o padrão de mensagem de commit, como os commits devem estar organizados, se o projeto permitirá commits diretamente ou se serão necessários Pull Requests/Merge Requests.
    - Estilo de Interface: Esta seção poderá conter um guia sobre o padrão da interface do programa e como novas interfaces deverão se parecer.
    - Estilo de Endpoint: Esta seção poderá conter um guia sobre como os endpoints dos projetos devem ser expostos externamente, qual a estrutura dos links possívis e como eles serão organizados

## Guia de Segurança
  - Esta seção deverá conter os padrões de segurança do projeto e todas as ações que devem ou não devem ser tomadas para que o projeto se mantenha seguro.


# Decisões de projeto

As decisões tomadas para a organização dos projetos podem ser documentadas utilizando o padrão ADR (que está descrito nesse [Repositório](https://github.com/joelparkerhenderson/architecture-decision-record)


