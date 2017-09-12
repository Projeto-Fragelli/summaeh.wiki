## Descrição

<p align = "justify"> A partir das técnicas de elicitação utilizadas (<i>Entrevista Direta e Indireta</i>) foi possível fazer uma rastreabilidade do problema principal que o cliente deseja atacar, suas principais necessidades e quais as funcionalidades do sistema requerido. Para isso usou-se a <b>Matriz de Rastreabilidade de Requisitos</b>, onde, a parti dela, possa ser observado de onde provém cada funcionalidade e para que seja mais fácil sua manutenção caso haja mudança de requisito por parte do cliente. </p>

### Siglas

* *PR* - Problema
* *NE* - Necessidade
* *RF* - Requisito Funcional

## Rastreabilidade

### Problemas

|*Id*|*Problema*|*Afeta*|*Cujo Impacto*|*Uma boa solução seria*|
| :---: | :---:| :---:| :---:| :---:|
|**PR01**|Realizar e controlar um Summaê|O organizador e os participantes|É a não realização de eventos Summaê|Um sistema onde seria possível a criação de Summaê’s por qualquer pessoa em qualquer lugar além da  disponibilização de vídeos educativos pertencentes ao evento.|

### Necessidades

|*Id*|*Necessidade*|*Solução Atual*|*Solução Proposta*|
| :---: | :---:| :---:| :---:|
| **NE01** | Oferecer a disponibilidade de qualquer usuário criar um Summaê | Um sistema de baixa qualidade que não oferece suporte a qualquer pessoa queira criar um evento | Um sistema intuitivo e de alta qualidade que visa facilitar o procedimento de criação de um Summaê por cada usuário |
| **NE02** | Oferecer a disponibilidade de qualquer usuário participar de um Summaê | Um sistema que permite a participação de qualquer usuário, porém com uma deficiência de controle por parte do mesmo | Um sistema que permite a participação de qualquer usuário mantendo-a de forma organizada e controlada |
| **NE03** | Ter a opção de enviar um vídeo a um determinado Summaê | O envio dos vídeos é feito pelo próprio sistema | O envio dos vídeos será feito pelo próprio sistema de forma otimizada |
| **NE04** | Oferecer um gerenciamento dos vídeos disponíveis | Inexistência de uma organização vigente | Disponibilização de uma área própria de cada evento para o gerenciamento de vídeos relacionados |
| **NE05** | Ter a opção de fazer uma avaliação a determinado vídeo | A avaliação dos vídeos é feita no site em que está  hospedado (*YouTube*) | Disponibilização de um elemento gráfico que permita a avaliação individual de cada vídeo |
| **NE06** | Ter a opção de enviar vídeos resposta aos vídeos divulgados | Opção de envio de vídeo-resposta, porém de uma forma não intuitiva | Opção de envio de vídeo-resposta com a aplicação de um design intuitivo |
| **NE07** | Ter a opção de realizar buscas no sistema | Área onde está disponível diversas opções de busca | Área que o usuário poderá escolher o tipo de busca que irá realizar |

### Requisitos Funcionais

|*Id*|*Descrição do Requisito*|
|:---:|:---:|
|**RF01**|O sistema deve permitir o cadastro de usuários.|
|**RF02**|O sistema deve permitir que um Administrador possa realizar login.|
|**RF03**|O sistema deve permitir um Usuário possa realizar login.|
|**RF04**|O sistema deve permitir que um Usuário possa criar um Summaê|
|**RF05**|O sistema deve permitir que Usuários participem de Summaê’s criados|
|**RF06**|O sistema deve permitir que um Participante possa enviar um vídeo a um determinado Summaê.|
|**RF07**|O sistema deve permitir que os vídeos cadastrados sejam organizados por categorias.|
|**RF08**|O sistema deve permitir que qualquer Usuário possa realizar uma denúncia de qualquer vídeo.|
|**RF09**|O sistema deve permitir que qualquer Usuário possa ver os melhores vídeos de cada curso.|
|**RF10**|O sistema deve permitir que o Participante possa editar os vídeos enviados.|
|**RF11**|O sistema deve permitir que o Realizador de um Summaê possa excluir qualquer vídeo do evento a qual é dono.|
|**RF12**|O sistema deve permitir que um Administrador possa editar qualquer evento criado.|
|**RF13**|O sistema deve permitir que um Administrador possa editar qualquer vídeo enviado.|
|**RF14**|O sistema deve permitir que um Usuário possa realizar uma avaliação de qualquer vídeo enviado.|
|**RF15**|O sistema deve permitir que qualquer pessoa possa ver todos os vídeo e vídeos resposta enviados.|
|**RF16**|O sistema deve permitir que qualquer Usuário possa enviar um vídeo resposta a um vídeo enviado.|
|**RF17**|O sistema deve permitir que qualquer pessoa realize uma busca de um vídeo ou evento específico.|


### Matriz de Rastreabilidade

![Modelagem](https://raw.githubusercontent.com/wiki/Projeto-Fragelli/summaeh/images/Matriz.png)
[Clique aqui para visualizar a imagem maior](https://raw.githubusercontent.com/wiki/Projeto-Fragelli/summaeh/images/Matriz.png)