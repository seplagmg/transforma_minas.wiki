# Introdução

O projeto multidisciplinar para construção de uma comunidade de software livre com a plataforma Transforma Minas, vem da vontade de oferecer para estados e municípios uma solução digital para recrutamento voltada para o setor público. Pela sua forte atuação na área de formação de lideranças para o governo, a  Fundação Lemann junto a secretaria de planejamento e gestão (SEPLAG) do estado de Minas Gerais, tem atuado com a Pencillabs na criação de um ecossistema que permita a adoção da plataforma por outras entidades que queiram se beneficiar do projeto. Este ecossistema será formado por duas frentes de trabalho: A frente de comunidade, que irá dar suporte às atividades não técnicas que potencializam a adoção da plataforma pelos estados e municípios e a frente de desenvolvimento, que irá dar suporte às atividades técnicas relacionadas ao código e implantação da plataforma. Nesse sentido, o escopo desta proposta será dividido em dois subprojetos: O primeiro, voltado para atividades focadas na criação da comunidade de software livre e demais artefatos correlatos e o segundo, voltado para atividades focadas na melhoria da qualidade do produto. Ambas as frentes de trabalho (subprojetos) serão organizadas em fases com metas definidas que vão se desenvolver de forma concomitante.

## Projeto para a comunidade

O processo de abertura do código de um software como o Transforma é apenas o primeiro passo para o fomento de uma comunidade vibrante que dissemine seu uso para mais organizações ao redor do país (e do mundo) e que acolha as opiniões e necessidades dos diferentes tipos de usuários e participantes do processo de construção colaborativa do software. Uma comunidade de software livre não é formada apenas por pessoas desenvolvedoras. Quanto mais vibrante é uma comunidade, mais interações e contribuições são feitas por uma grande diversidade de usuários que reúnem competências e saberes dos mais diversos tipos. A principal motivação do trabalho da frente de comunidade aqui proposto será lançar as bases para que o transforma e seus conceitos possam se tornar mais conhecidos e comece a ser mantido por uma comunidade de pessoas e organizações. Para isso, trabalharemos com os seguintes objetivos específicos:

1. Assessorar a Fundação Lemann e a SEPLAG/MG na definição de uma marca para o software, independente do programa/política pública onde foi originalmente criado;
2. Construção de conteúdos básicos de apresentação do software a partir dos seus principais objetivos e valores, utilizando técnicas de escuta com as pessoas e organizações atualmente envolvidas no processo de desenvolvimento;
3. Reunir conteúdos institucionais sobre o software e o processo permanente de escuta dos usuários numa landing page;
4. Alimentar um blog de notícias e outros conteúdos (vídeos explicativos, webinários etc) sobre o software e a nascente comunidade com um processo de participação na construção dos conteúdos que envolva os usuários mais ativos do software;
5. Estabelecer um processo para que os usuários possam dar feedback sobre o uso e documentação do software de modo que ela possa ser constantemente aprimorada a partir da visão de quem usa;
6. Realizar um evento para o planejamento das ações da comunidade envolvendo as principais organizações usuárias e interessadas no uso do software.

Considerando esses objetivos, a proposta de roadmap para a frente de comunidade seria:

### Fase 1

A primeira fase será focada na construção da identidade do Transforma enquanto software livre que dá sustentação a atividades de recrutamento e a publicação da primeira versão da sua landing page. Vamos fazer um mapeamento básico de atores que trabalham atualmente com a plataforma (utilizando as informações já sistematizadas pela Fundação Lemann e SEPLAG/MG, mas também utilizando técnicas para que os próprios gestores e usuários indiquem), pedir que respondam um questionário seguido com a realização de entrevistas com alguns deles. A partir daí vamos propor uma marca, identidade e uma proposta de landing page para que o software tenha uma trajetória própria. Para a proposta da landing page, faremos um benchmarking de outros softwares livres que utilizam dessa mesma estratégia para divulgação do valor entregue pelo sistema. Ao final dessa fase, publicaremos a primeira versão da landing page do Transforma, a partir dos conteúdos produzidos.


## Projeto de qualidade do produto

Para o projeto de qualidade do produto utilizaremos como base o relatório que foi escrito em uma das consultorias prestadas pela Pencillabs para a Fundação Lemann. O relatório pode ser encontrado nesse link. A partir do relatório propomos um roadmap que será guiado por métricas de qualidade, testes automatizados e melhorias na arquitetura da aplicação. Nossos principais objetivos serão:
1. desenvolver uma suite de testes de aceitação, que permitam que o time refatore partes da aplicação sem que a interface quebre para o usuário final;
2. aplicar uma série de conceitos como single responsability, open closed, reuso de código e outras técnicas de refatoração nos arquivos mais problemáticos apontados pelas ferramentas de análise estática;
3. construção de um pipeline de deploy contínuo e integração contínua para o repositório público do projeto.
Dado esses objetivos, trazemos então a seguinte proposta de roadmap:

### Fase 1

A primeira fase do roadmap será focada na construção de testes de aceitação utilizando a ferramenta Cypress. Na versão atual do código não é possível fazer testes da camada de controle, então iniciaremos este processo com testes “caixa-preta”, em que testamos os fluxos do usuário ao longo da aplicação. A ideia é construir uma suite de testes que cubra a maior parte das telas e jornada do usuário. Junto aos testes também iremos montar um ambiente para integração contínua, em que a cada novo commit executaremos a os testes desenvolvidos pelo time. Também iremos corrigir o estilo do código utilizando a ferramenta PHP-CS-Fixer.