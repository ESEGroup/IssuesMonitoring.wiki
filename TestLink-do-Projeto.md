Uma versão do TestLink foi instalada em um servidor do LENS. Ela pode ser acessada pela URL http://lens.cos.ufrj.br/testlink.

Lá estão centralizadas as informações sobre os casos de teste que devem ser executados, e pode-se inserir os resultados dos casos executados.

Dentro do sistema, foram criados três perfis de usuários com diferentes funções:

* Líderes de Teste: Yago e Silvia

  * Permissões: 

    * Manter e executar plano de teste;
    * Manter e executar casos de testes;
    * Criar uma build de testes (por ex: criar uma build para os testes referentes a R1, R2, R3-SP1);
    * Associar casos de testes a um plano de testes; associar testes a uma build;
    * Visualizar relatórios de testes. 

    (Pode tudo!)

O ideal é que esse perfil desempenhe somente as funções de criar o plano de testes, as builds de testes e atribuir responsáveis para cada caso de teste.

* Designer/Projetista de Teste: Débora

  * Permissões:

    * Executar plano de teste; 
    * Manter e executar casos de testes;
    * Associar casos de testes a um plano de testes;
    * Visualizar relatórios de testes.

O ideal é que esse perfil desempenhe as funções de criar suíte e casos de testes e adicioná-los ao plano de teste.

* Testadores: Bruno Alves, Bruno Dias, Brian Confessor, Carlos Eduardo, Eduardo Castanho, Lucas e Paulo

  * Permissões:

    * Visualizar todas as suítes e casos de testes;
    * Visualizar casos de testes atribuídos;
    * Executar casos de testes.

O ideal é que esse perfil use somente as funcionalidades para visualizar os casos de testes atribuídos a cada um deles, executar e relatar os resultados dos casos de teste, de acordo com os passos de cada caso de teste. Lembrem-se de colocar o Selenium IDE para rodar enquanto executam os casos de testes. O script gerado pelo Selenium pode ser anexado na hora de reportar o resultado.