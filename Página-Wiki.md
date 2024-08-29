# CAMPUS 3D INTERATIVO

## INTRODUÇÃO

É notório que ao longo dos últimos anos as tecnologias vêm desempenhando um crescente e significativo papel no que diz respeito a transformação das formas de ensino tradicionais. Uma vertente não tão comum, mas com grande potencial, é a simulação tridimensional (3D), que pode trazer uma roupagem revolucionária para as interações dentro das instalações do Instituto Federal de Santa Cataria Campus Itajaí.

Através de uma simulação 3D é possível recriar os espaços físicos do Campus com a precisão máxima, modelando espaços como salas de aula, bibliotecas, áreas de convívio, secretaria e até laboratórios o que permite ao usuário explorar virtualmente as dependências do Campus independente de sua localização física.

Esse motivo nos incentivou a desenvolver esta ferramenta que oferece um leque de opções de uso e fins, visto que, alunos novos que desejam entrar na instituição podem explorar o Campus virtualmente, quebrando possivelmente a ansiedade gerada pelo desconhecido e contrapondo-a com um sentimento de pertencimento para com a instituição. De igual forma, a interação existente entre usuário e as dependências do campus traz uma abordagem totalmente inovadora na área da educação superior, que pode, ao longo do tempo, sanar as lacunas de interação física que pelos mais deliberados motivos possam ter ocorrido. De mesmo modo, a interação dos usuários com o Chatbot dos servidores pode trazer mais conhecimento aos usuários e mais fluidez aos processos burocráticos da instituição.

Durante o semestre de 2023.2 na disciplina de Projeto Integrador II apareceu a oportunidade de dar inicio a esse projeto, mas no final dos seis meses houve a percepção de diversas possibilidades de aprimorar a ideia inicial, a partir disso, deu-se início ao projeto atual.


## Revisão da literatura
### 2023.2
Para a elaboração do projeto inicial usamos alguns artigos focados em criação de ambientes 3D.

O artigo “[O estudo da engine unity 3D e blender aplicada em um observatório virtual](https://revistas.unipam.edu.br/index.php/perquirere/article/view/3500/1041)” escrito por J. D. Azevêdo e P. M. Souza, aborda a criação de um modelo de Campus virtual utilizando o Unity 3D e Blender, ele integra as Engines para desenvolver um ambiente virtual imersivo simulando o Campus real, o que permite que os usuários explorem os espaços do Campus através de avatares, obtendo interações na forma de informações sobre alguns cursos disponíveis na Instituição.   

O artigo “[Um Ambiente Virtual Interativo em 3D para o Projeto Tamar-ICMBio / Praia do Forte - BA](https://periodicos.univali.br/index.php/acotb/article/view/6392)” L. R. Bisolo e C. H. Bughi, descreve o desenvolvimento de um ambiente virtual interativo em 3D acessado via Internet, que simula um ambiente real. É concebido utilizando conceitos e ferramentas de desenvolvimento de jogos, com o objetivo de permitir o conhecimento do ambiente real sem a necessidade de presença física. Para isso, o ambiente virtual desenvolvido possui grande abrangência de detalhes de maneira a fazer o usuário se sentir estimulado a explorá-lo.

O artigo “[Modelagem e Interação em Ambiente 3D Utilizando Blender e Unity](http://riut.utfpr.edu.br/jspui/bitstream/1/13391/1/MD_COADS_2015_2_11.pdf)” escrito por R. Novelli, propõe a virtualização de ambientes, permitindo a exploração de instituições de ensino através de visitas virtuais interativas. O foco recai na criação de um ambiente virtual para um bloco da UTFPR, Campus Medianeira, onde os usuários podem navegar, interagir e acessar informações sobre o curso, disciplinas e pesquisas. A criação do projeto se vale das ferramentas Unity e Blender, que possibilitam a construção de ambientes 3D e a integração de elementos interativos.

### 2024.1 - PI3
Para o semestre atual os artigos utilizados trazem maior conhecimento sobre as possíveis formas de interação em um ambiente 3D criado com objetivos institucionais de aprendizagem e/ou recreação.

### Desenvolvendo um Jogo Para Ensinar Física com Unity 3D - Autor: Ricella Delunardo Torres (2015)
Nesse artigo Torres D. traz à tona a realidade educativa dos jogos virtuais, aos quais, segundo a autora, oportunizam o aprendizado e desenvolvimento de novas habilidades. Assim, baseando-se na arquitetura básica de jogos famosos como DK, Tomb Raider e Silent Hill, o Game desenvolvido pela autora mescla um tom de aventura com um ensino indireto de conceitos de Física e matemática básica.
Dessa forma, o usuário é exposto a situações problemáticas, onde, para superálas e avançar no game, o mesmo deve utilizar a física e matemática. Com isso, o jogador deverá passar por alguns diferentes cenários visando explorar os ambientes virtualmente criados e concluir os objetivos do game.

De forma análoga, utilizaremos os conceitos de desenvolvimento de cenário, movimentação de personagem, interação com ambientes, física de colisão e
informativos sobre os cenários.

### Estratégias de Aprendizado Tangencial Aplicadas em um Jogo de Modelagem 3D para Animação - Autor: Denis Marcelino; Nicholas Bruggner Grassi (2023)
Este artigo relata o desenvolvimento de um protótipo de jogo para computador que tem como intuito facilitar o aprendizado sobre práticas corretas de modelagem 3D. A principal abordagem do autor é o aprendizado tangencial, que consiste em ensinar através de uma experiência não formal e descontraída, o que, segundo o mesmo, impulsionando o jogador a buscar além do material contido no jogo. O jogo consiste em dois momentos principais: informativo e prático avaliado. Assim, utilizando a plataforma Unity o jogo pode ser desenvolvido, trazendo uma experiência básica sobre modelagem 3D através de um jogo.

De igual forma, utilizaremos esse artigo para a implementação dos métodos de diálogo com usuário, apresentação de conteúdos e lógicas de menu.

### Desenvolvimento de Sistema Web e Mobile Educacional para Ambiente de Aprendizagem 3D - Autor: Shósthenes Oliveira Lima; Janeise de Lima Meira (2023)
O autor traz neste artigo uma investigação sobre a eficácia de um sistema educacional web e mobile baseado em ambientes virtuais 3D. Esse estudo foi aplicado nos alunos do curso de Sistemas de Informação com o intuito de estimular a inteligência e o interesse dos mesmo. Utilizando metodologias que permitem o aprendizado individual, visto que, a experiência do usuário é diferenciada e individual. Todavia, os resultados revelaram uma melhoria satisfatória na aprendizagem dos alunos, destacando a importância das simulações em 3D no processo de ensino-aprendizagem.

Do artigo em questão é possível extrair informações sobre as ferramentas úteis do Unity para conclusão dos objetivos, além de ser uma ótima base para entender a aplicabilidade e as vantagens do uso de Realidade Virtual para ensino e aprendizagem.

### META C8: Uma Experiência em Realidade Virtual para Divulgar o Campus 8 da Universidade de Caxias do Sul. - Autor: Yago Quadri Dornelles (2023)
Nesse artigo, o autor busca criar uma experiência de realidade virtual envolvente para promover o Campus 8 da Universidade de Caxias do Sul. O autor aborda os conceitos de realidade virtual, imersão e presença virtual, visando assim, esclarecer as concepções de uma aplicação imersiva, e assim, embasar-se para produzir uma. Dessa forma, alguns jogos foram analisados para averiguar como essas técnicas foram aplicadas e qual a funcionalidade das mesmas no decorrer da experiência. Com base nisso, uma modelagem 3D do Campus 8 da UCS foi construída, e, posteriormente, integrada a uma realidade virtual, assim, o produto foi testado com usuários para entender o quanto eles se sentiam imersos no ambiente virtual e os resultados foram computados como forma de feedback ao projeto.

Assim como o nosso projeto, esse autor decidiu oferecer aos usuários um ambiente virtual imersivo, através desse artigo podemos aprender táticas para manter os usuários conectados com nosso aplicativo através de uma simulação dinâmica e divertida.


## Materiais e Métodos

### MATERIAIS

Como o projeto final é um aplicativo  os materiais utilizados serão apenas os seguintes softwares:

* Unity;

* Microsoft Visual Studio;

* Photon Engine

* Mixamo.

### MÉTODOS

Ao final da disciplina de PI 2 deu-se início ao planejamento de possíveis melhorias ao resultado final obtido. Após algumas discussões percebeu-se que o melhor caminho era encontrar alternativas que aumentassem a satisfação do usuário com a experiência ofertada.
Pensando nisso traçamos alguns objetivos e prazos para evitar problemas futuros relacionados ao tempo de execução.

[Clique aqui](https://sites.google.com/view/ifsc-itj-del-eng-pi2-23-2-pm/desenvolvimento) para descobrir os avanços iniciais do aplicativo.

Após todas as definições teóricas, como objetivos, cronograma, etc. finalmente serem concluídas. 

O primeiro passo foi a criação de uma nova cena de "cadastro" onde o usuário informa seu nome que é de total importância para que seja possível identificar os usuários já que são ofertados apenas dois personagens não editáveis e também, nessa cena é possível escolher entre três tipos de usuário: visitante, aluno ou servidor. Nesse primeiro momento a definição do modo de usuário não impacta na experiência, mas um dos objetivos é oferecer experiências personalizadas dependentes dessa informação. Para a criação dessa cena foram usados alguns componentes de UI como InputField, Button e Dropdown e, também uma imagem de fundo e o logo do IFSC.

![Cadastro](https://github.com/Pamela-ra/PI-3/assets/134747459/2ecc230a-4d21-41e9-87aa-5a18563d5090)

[Clique aqui](https://github.com/Pamela-ra/PI-3/blob/main/Interface%20de%20Usu%C3%A1rio%20PI2/Assets/SCRIPTS/CadastroController.cs) para acessar o código  utilizado para permitir que a informação do nome seja exibida acima da cabeça do usuário no cenário principal.

O segundo passo foi integrar ao cenário principal um minimapa feito a partir do uso de uma câmera posicionada acima de cada personagem ortogonalmente a ele, a renderização da imagem é feita a partir de um recurso de UI chamado Raw Image. Além disso, como o edifício do Campus é composto por mais de um andar houve a necessidade da criação de um Layer denominado "MinimapIgnore" que contem os objetos 3D usados como teto de cada andar.

![jogo](https://github.com/Pamela-ra/PI-3/assets/134747459/0044e8c6-d7fa-4d6f-84aa-6fa14b8e3595)

Além do minimapa criou-se um InputFild onde o usuário poderá digitar sua mensagem e um botão de envio dessa mensagem. Esse campo fica oculto até que o usuário pressione a tecla X. Com essa abordagem foi necessária também algumas modificações de script que impedem que o personagem se mova caso o usuário pressionar as teclas de movimentação (A,W,S,D) com o chat ativo.

Em paralelo a essas atividades estamos realizando diversos testes a fim de aprimorar o método utilizado para oferecer o uso em rede do aplicativo.
No último teste realizado, utilizando a ferramenta de análise do próprio Photon, percebemos que apesar de ter mais de dois usuários conectados ao servidor ao mesmo tempo e utilizando a mesma rede não é possível efetivar a interação entre eles.

![photon](https://github.com/Pamela-ra/PI-3/assets/134747459/d6550e7f-10fd-4833-af17-2a107d29f060)

Para permitir uma experiência única para os visitantes foi necessária a implementação de uma nova função, em um dos scripts que antes era usado apenas para armazenar o Nickname e agora guarda, também, a informação do tipo de usuário escolhido pelo jogador na cena de cadastro. 
A experiência única citada anteriormente é a possibilidade de um tuor guiado por um NPC pelas dependências do Campus a fim de mostrar de maneira sucinta a infraestrutura presente.

Para escolha do NPC usamos novamente o mixamo. Dessa vez, o personagem escolhido foi o Joe.
![joe](https://github.com/user-attachments/assets/6f5ae254-3574-478f-8feb-40be505b8870)

A implementação de um novo modelo 3D trás consigo a necessidade da configuração de um componente chamado animator (responsável por controlar as condições para a ativação/desativação de uma animação). Para o Joe, achamos interessante implementar duas animações: andando e falando.

![Controller Joe](https://github.com/user-attachments/assets/e3c25b6f-8548-4726-9fea-cfcc44eb2b88)

Quando o usuário escolhe o modo visitante, ao chegar na cena de jogo, é possível ver o NPC e é necessário aproximar-se dele para que ele possa oferecer um tuor. Conforme imagem abaixo:

![image](https://github.com/user-attachments/assets/d88ed965-e22d-4886-8902-9793a1361fd7)

Se o jogador recusar ele pode continuar usando as outras funcionalidades presentes no nosso app. Já se ele aceitar, o NPC deve dar início as falas programadas anteriormente pelos desenvolvedores para serem ditas em cada ponto.
Para permitir a navegação do NPC pelo Campus, inicialmente tentamos usar um Asset da Unity chamado AI Navigation, que é um sistema de navegação que permite a criação de personagens que podem se mover de forma inteligente pelo ambiente. Mas depois de algumas tentativas falhas decidimos controlar a movimentação do NPC através de um script.
 
![problema 1, navmesh](https://github.com/user-attachments/assets/cfedf556-cca7-486c-9311-8e6d9aefa41d)

![problema 2, navmesh](https://github.com/user-attachments/assets/ad795c54-0312-46ef-8d8b-670823711a0d)

![problema 3, navmesh](https://github.com/user-attachments/assets/a02d2ae6-c339-4c50-aacc-4991a9df5e54)

Diante disso, pré definimos alguns "TuorPoints" em diferentes pontos por onde achamos conveniente a ida do usuário acompanhado do NPC. Integrando todas essas informações e configurando o que chamamos de chatLines foi possível completar mais esse objetivo do projeto.

![Tuor](https://github.com/user-attachments/assets/651daef0-f947-4e04-ad68-4b7fdc3f644b)

Conforme o planejado, o próximo passo foi criar "instruções" integradas a cena para permitir que novos usuários consigam desfrutar de todos os recursos ofertados pelo nosso projeto. Essas instruções são ativadas por teclas do teclado.
Na cena de escolha do personagem a tecla "H" é responsável por ativar/desativar o painel com instruções de como alternar entre as duas opções: feminino e masculino.

![press H](https://github.com/user-attachments/assets/f90b6447-5797-40fb-9090-d6f523ff0011)

![Help Panel](https://github.com/user-attachments/assets/984cc19f-6f6e-48fb-9453-d3cc950e8dd1)

Já na cena de jogo optamos por usar a tecla "Z" como gatilho para abrir as instruções presentes.

![Press Z](https://github.com/user-attachments/assets/2ec5fa0b-9fe8-45c7-a73f-e8ba98b65a5f)

Para otimizar nossa cena, depois de acionar uma vez a tecla Z, a instrução informando que essa é a tecla responsável por ativar o painel de ajuda some da tela, mas de igual forma a tecla continua sendo responsável por essa função.

![Z](https://github.com/user-attachments/assets/1880870c-a40d-443e-a0d9-f3ac0cb791b7)

## Resultados

Após a implementação das melhorias propostas, o projeto alcançou vários avanços significativos:
* A introdução de uma nova cena de cadastro permitiu uma identificação mais personalizada dos usuários, possibilitando a escolha entre três tipos de usuário: visitante, aluno e servidor. Esse cadastro permite personalizar a experiência do usuário.  A interface utiliza componentes como InputField, Button, Dropdown, e imagens para oferecer uma experiência amigável e intuitiva.

* A inclusão de um minimapa no cenário principal, utilizando uma câmera ortogonal e a UI de Raw Image, melhorou a navegação e orientação dos jogadores dentro do ambiente virtual. A adição da camada "MinimapIgnore" garantiu que elementos indesejados, como tetos dos andares, fossem corretamente ignorados pelo minimapa.

* Foi implementado um sistema de chat que permite comunicação entre os usuários. A tecla X ativa o campo de chat, permitindo que o usuário digite mensagens, enquanto desativa a movimentação do personagem para evitar conflitos de entrada. Essa funcionalidade foi integrada para proporcionar uma experiência mais imersiva e interativa.

* Um dos grandes avanços foi a criação de uma experiência guiada por um NPC (Joe) para os visitantes. O NPC conduz os usuários em um tour pelos pontos de interesse do campus, oferecendo uma visão geral da infraestrutura. Para isso, foi necessária a criação de um novo modelo 3D para o NPC e a configuração de um Animator que controla suas animações de andar e falar. Inicialmente, tentamos utilizar o sistema AI Navigation da Unity para controlar a movimentação do NPC. No entanto, problemas com a implementação levaram à decisão de controlar a movimentação via script. Foram definidos pontos de tour pelo campus, que o NPC segue para realizar o tour guiado. Isso proporcionou maior controle sobre o comportamento do NPC e uma experiência mais previsível para o usuário.

* Para facilitar a usabilidade, foram criadas instruções que podem ser ativadas durante o jogo. A tecla H exibe um painel de ajuda na cena de escolha de personagem, enquanto a tecla Z ativa instruções na cena de jogo. A otimização foi feita para que, após a primeira ativação da tecla Z, a mensagem de instrução sumisse, mas a funcionalidade do painel de ajuda permanecesse ativa.


## Conclusão

O projeto alcançou significativos avanços ao implementar melhorias focadas em aumentar a satisfação do usuário. A criação de uma cena de cadastro personalizada, a integração de um minimapa e um sistema de chat, e a implementação de um tour guiado por um NPC são exemplos de funcionalidades que enriquecem a experiência do usuário. Além disso, a introdução de instruções integradas facilita a navegação e o uso dos recursos disponíveis, proporcionando uma experiência mais intuitiva e acessível.

### Dificuldades encontradas

Durante o desenvolvimento do projeto, enfrentamos algumas dificuldades, principalmente relacionadas à falta de materiais de consulta específicos para algumas tecnologias utilizadas. A implementação do sistema de navegação AI Navigation apresentou desafios inesperados, o que levou à decisão de optar por uma abordagem mais controlada via script. Além disso, a integração de várias funcionalidades novas em um projeto existente exigiu um cuidado extra para evitar conflitos e garantir uma experiência de usuário coesa.

### Sugestões para trabalhos futuros
Para trabalhos futuros, sugerimos:

* Desenvolver experiências mais personalizadas para cada tipo de usuário (visitante, aluno, servidor), ajustando os conteúdos e as interações baseadas na escolha feita no cadastro.

* Continuar aprimorando a funcionalidade de uso em rede, garantindo que múltiplos usuários possam interagir simultaneamente no ambiente virtual sem problemas de conectividade.

* Explorar o uso de inteligência artificial para melhorar a interação do NPC com os usuários, tornando o tour mais dinâmico e responsivo às ações do jogador.

* **Expansão do Conteúdo Educacional:** Incluir mais pontos de interesse no tour guiado, integrando informações educativas e interativas para enriquecer a experiência dos usuários, especialmente para os visitantes.

## Referências
* Unity Documentation. "NavMesh - Unity Documentation". Disponível em: https://docs.unity3d.com/Manual/class-NavMesh.html.

* Photon Engine. "Photon Unity Networking - PUN 2". Disponível em: https://www.photonengine.com/en-US/PUN.

* Mixamo. "Mixamo Character Animation". Disponível em: https://www.mixamo.com/.

* IFSC. "Instituto Federal de Santa Catarina". Disponível em: https://www.ifsc.edu.br/.

