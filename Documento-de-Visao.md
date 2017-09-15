## 1. Introdução  
<p align="Justify"> &emsp;&emsp; O Summaê, idealizado e criado pelo professor Ricardo Fragelli da Universidade de Brasília - UnB, é um evento educacional que têm como objetivo incentivar os participantes a aprenderem determinado assunto através da dinâmica de competição e entretenimento. Basicamente, os participantes devem enviar os vídeos feitos para a plataforma do Youtube e, em seguida, cadastrar o vídeo no site do Summaê para participar do evento, organizando pela área reservada pelo organizador do evento. Logo, com o cadastro dos vídeos feito pelos participantes, organizador pode fazer um controle de vídeos que serão escolhidos para o evento.</p>
<p align="Justify"> &emsp;&emsp; Com isso, a finalidade deste documento é coletar, analisar e definir necessidades e recurso de nível superior do site do Summaê. Ele se concentra nos recursos necessários aos envolvidos e aos usuários-alvo e nas razões que levam a essas necessidades. Os detalhes de como a nova proposta do site satisfaz as necessidades apresentadas podem ser apresentadas no documento de arquitetura relacionado ao projeto. </p>

### 1.1 Referências

> Escola-X, **Documento de Visão**, Disponível em: <https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Documento-de-Visão>, Acesso em: 14 de setembro de 2017.

## 2. Posicionamento

### 2.1 Descrição do Problema

<table border="1">
      <tr><td> <p align = "Center"> <b>O problema de</b> </td> <td> <p align = "Center"> Realizar um Summaê </td> </tr>
      <tr><td> <p align = "Center"> <b>afeta</b> </td> <td> <p align = "Center"> Os organizadores e os participantes </td> </tr>
      <tr><td> <p align = "Center"> <b>cujo impacto é</b> </td> <td> <p align = "Center"> A não realização de eventos Summaê </td> </tr>
      <tr><td> <p align = "Center"> <b>uma boa solução seria</b> </td> <td> <p align = "Center"> Um sistema onde seria possível a criação de Summaê’s por qualquer pessoa em qualquer lugar, além da disponibilização de vídeos educativos pertencentes ao evento. </td> </tr>
</table>

### 2.2 Sentença de Posição do Produto

<table border="1">
   <tr><td> <p align="Center"> <b>Para</b> </td> <td> <p align="Center"> Qualquer pessoa </td> </tr>
   <tr><td> <p align="Center"> <b>Que</b> </td> <td> <p align="Center"> Queira criar ou participar de um Summaê </td> </tr>
   <tr><td> <p align="Center"> <b>O</b> </td> <td> <p align="Center"> Summaê é um evento educacional </td> </tr>
   <tr><td> <p align="Center"> <b>Que</b> </td> <td> <p align="Center"> Tem como intuito incentivar os participantes do evento a se dedicarem e estudarem para determinado assunto </td> </tr>
</table>

## 3. Descrições dos Envolvidos e dos Usuários

<table border="1">
   <tr><td> <b>Nome</b> </td> <td> <b>Descrição</b> </td>  <td> <b>Responsabilidades</b> </td> </tr>
   <tr><td> Equipe de desenvolvimento do software </td> <td> Estudantes da Universidade de Brasília - UnB, Faculdade Gama - FGA. </td>  <td> Desenvolve funcionalidades e testes descritos nas documentações relacionadas ao projeto. </td> </tr>
   <tr><td> Equipe de supervisão e suporte aos desenvolvedores </td> <td> Professores que lecionam na Universidade de Brasília - UnB, Faculdade Gama - FGA. </td>  <td> Supervisiona a equipe de desenvolvimento e dá suporte caso ocorra eventuais problemas, além de monitorar o andamento do projeto. </td> </tr>
   <tr><td> Cliente </td> <td> Professor que leciona na Universidade de Brasilia - UnB, Faculdade Gama - FGA, criador e idealizador do site a ser descrito no documento. </td>  <td> Esclarece a respeito das funcionalidades básicas do projeto, acompanhando seu andamento e determina eventuais mudanças e complementos ao projeto. </td> </tr>
</table>

### 3.2 Resumo dos Usuários

<table border="1">
    <tr><td> <b>Nome</b> </td> <td> <b>Descrição</b> </td> <td> <b>Responsabilidades</b> </td> <td> <b>Envolvido</b> </td> </tr>
    <tr><td> <p align="Center">Participantes </td> <td> <p align="Center"> Representa a pessoa que envia um vídeo para determinado evento Summaê. </td>  <td> <p align="Center"> Enviar um vídeo relacionado a um determinado tema, colocando o código do link do Youtube no cadastro do vídeo e informando a área que representa a qual Summaê pertence o vídeo. </td> <td> <p align="Center"> Organizadores do evento são responsáveis por analisar e avaliar os vídeos dos participantes. </td> </tr>
    <tr><td> Organizadores </td> <td> Representa o organizador ou realizador do evento Summaê em determinada instituição. </td>  <td> Organizar um evento Summaê relacionado a um tema para que as pessoas convidadas a participar enviem vídeos relacionados ao tema proposto. </td> <td>  </td> </tr>
</table>

### 3.3 Ambiente do Usuário

<p align="Justify"> &emsp;&emsp; O projeto visa envolver qualquer pessoa que tenha o interesse de participar ou criar um Summaê em sua instituição vigente. Como o site possui vários fluxos a serem seguidos, normalmente, cada um despende mais tempo do que o necessário. Logo, a implementação da nova versão do site do Summaê tem como propósito melhorar a interatividade com o usuário, levando em conta todos os fluxos existentes a fim de facilitar o trabalho de interação com a nova interface, realizando a aplicação de codificações padrões a fim de evitar erros gráficos entre outros problemas.  
&emsp;&emsp; A utilização da ferramenta é restringida a qualquer tipo de eletrônico que possua internet, podendo ser por computadores, tablets, celulares ou qualquer tecnologia que tenha suporte a navegadores web. </p>

### 3.4 Principais Necessidades dos Usuários ou dos Envolvidos

<table border="1">
    <tr><td> <p align="Center"> <b>ID</b> </td> <td> <p align="Center"> <b>Necessidade</b> </td>  <td> <p align="Center"> <b>Prioridade</b>  </td> <td> <p align="Center"> <b>Solução atual</b> </td> <td> <p align="Center"> <b>Soluções propostas</b> </td></tr>
    <tr><td><p align="Center"> NE01 </td> <td><p align="Center"> Oferecer a disponibilidade de qualquer usuário criar um Summaê. </td>  <td><p align="Center">   </td> <td><p align="Center"> Um sistema de baixa qualidade que não oferece suporte a qualquer pessoa queira criar um evento. </td> <td><p align="Center"> Um sistema intuitivo e de alta qualidade que visa facilitar o procedimento de criação de um Summaê por cada usuário. </td></tr>
    <tr><td><p align="Center"> NE02 </td> <td><p align="Center"> Oferecer a disponibilidade de qualquer usuário participar de um Summaê. </td> <td><p align="Center">  </td> <td><p align="Center"> Um sistema que permite a participação de qualquer usuário, porém com uma deficiência de controle por parte do mesmo. </td> <td><p align="Center"> Um sistema que permite a participação de qualquer usuário mantendo-a de forma organizada e controlada. </td></tr>
    <tr><td><p align="Center"> NE03 </td> <td><p align="Center"> Ter a opção de enviar um vídeo a um determinado Summaê. </td>  <td><p align="Center">  </td> <td><p align="Center"> O envio dos vídeos é feito pelo próprio sistema. </td> <td><p align="Center"> O envio dos vídeos será feito pelo próprio sistema de forma otimizada. </td></tr>
    <tr><td><p align="Center"> NE04 </td> <td><p align="Center"> Oferecer um gerenciamento dos vídeos disponíveis. </td>  <td><p align="Center">  </td> <td><p align="Center"> Inexistência de uma organização vigente. </td> <td><p align="Center"> Disponibilização de uma área própria de cada evento para o gerenciamento de vídeos relacionados </td></tr>
    <tr><td><p align="Center"> NE05 </td> <td><p align="Center"> Ter a opção de fazer uma avaliação a determinado vídeo. </td>  <td><p align="Center">  </td> <td><p align="Center"> A avaliação dos vídeos é feita no site em que está  hospedado (YouTube). </td> <td><p align="Center"> Disponibilização de um elemento gráfico que permita a avaliação individual de cada vídeo.</td></tr>
    <tr><td><p align="Center"> NE06 </td>  <td><p align="Center"> Ter a opção de enviar vídeos-resposta aos vídeos divulgados. </td><p align="Center">  <td>  </td> <td><p align="Center"> Opção de envio de vídeo-resposta, porém de uma forma não intuitiva. </td> <td><p align="Center"> Opção de envio de vídeo-resposta com a aplicação de um design intuitivo </td></tr>
    <tr><td><p align="Center"> NE07 </td> <td><p align="Center"> Ter a opção de realizar buscas no sistema. </td><p align="Center">  <td> </td> <td><p align="Center"> Área onde está disponível diversas opções de busca. </td> <td><p align="Center"> Área que o usuário poderá escolher o tipo de busca que irá realizar. </td></tr>
</table>

## 4. Visão Geral do Produto

### 4.1 Perspectiva do Produto

<p align="Justify"> &emsp;&emsp; O sistema irá fornecer uma melhor usabilidade no controle de registro de usuários e vídeos, tendo uma interface mais intuitiva para que o fluxo de casos seja apresentado de forma simples. O usuário do site poderá atuar como visitante ou participante de algum Summaê, onde todo usuário só se torna participante se realizar o cadastro no site. Para os visitantes, os vídeos de todos os Summaês ficam disponíveis para visualização, tanto os vídeos-pergunta quanto os vídeos-resposta. Já, para os participantes, eles têm o direito de fazer o cadastro de um vídeo colocando sua URL, sua área definida (identificador do Summaê correspondente). </p>

### 4.2 Suposições e Dependências

## 5. Recursos do Produto

### 5.1 Manter Participantes

<p align="Justify"> &emsp;&emsp; O sistema irá manter os participantes que realizam o cadastro no site, postam um ou mais vídeos-pergunta em determinado Summaê, podem denunciar e realizar avaliações em vídeos, fazem comentários e postam um ou mais vídeos-resposta com cada um relacionado a um vídeo-pergunta. </p>

### 5.2 Manter Organizadores

<p align="Justify"> &emsp;&emsp; O sistema irá manter os organizadores que realizam determinado Summaê, permitindo o controle sobre os vídeos postados referenciando o Summaê onde ele é responsável, podendo avaliar os vídeos ou retirá-los de seu Summaê. </p>

### 5.3 Armazenar vídeos-pergunta e vídeos-resposta

<p align="Justify"> &emsp;&emsp; O sistema irá armazenar os vídeos-pergunta e vídeos-resposta enviados pelos organizadores e participantes, organizando cada vídeo em seu Summaê correspondente. </p>

## 6. Outros Requisitos do Produto

### 6.1 Requisitos de Usabilidade

<p align="Justify"> &emsp;&emsp; A interface do sistema deve ser prática, intuitiva e fluida, para que qualquer usuário que tenha acesso possa percorrer seu fluxo de forma fácil para que não comprometa com a usabilidade do sistema para diversos tipos de usuário. </p>

### 6.2 Requisitos de Sistema

<p align="Justify"> &emsp;&emsp; O site deve ser acessado de forma rápida e segura por qualquer usuário através do uso de algum recurso que tenha disponível um navegador com acesso à internet, sendo de preferência de qualidade, e com um sistema operacional que tenha suporte ao navegador utilizado. </p>

### 6.3 Requisitos de Desempenho

<p align="Justify"> &emsp;&emsp; O servidor deve ser capaz de suportar uma quantidade volumosa de dados em momentos específicos, como por exemplo, durante o fluxo de uma grande quantidade de pessoas realizando o cadastro dos vídeos. </p>

### 6.4 Requisitos de Confiabilidade
