### Versionamento de Código
Para o bom funcionamento da esteira de desenvolvimento em qualquer projeto de software, faz-se necessário a instalação de um processo que rege a produção dos artefatos de software, como código fonte, script de bancos de dados, desenhos e documentações quando necessário. Atualmente o Git é a ferramenta mais utilizada no mercado.

O Git é uma ferramenta open-source voltada para versionamento e gestão distribuída voltada para velocidade e eficiência na execução dessas atividades. Ele permite o controle total da evolução do software, independentemente da quantidade e do tamanho dos projetos envolvidos.

Por ser uma ferramenta flexível e adaptativa a qualquer cenário, precisamos criar um fluxo de trabalho para padronizar as entrega dos artefatos.

### Processo SKT
O processo de versionamento de código SKT para trabalhar com GIT consiste em duas principais branchs.
A "**main**" será armazenado a última versão em ambiente de produção, sua atualização é feita apenas pelo **TechLead** ou **Gerente** do projeto.
A "develop" é a branch principal de trabalho, só deverá ser atualizada via PR, onde o responsável **TechLead** deve realizar a prática de Code Review, ponderando e analisando a qualidade da entrega do seu time.

### Nomenclatura de branchs
Ainda podemos ter mais 3 branchs para auxiliar no desenvolvimento entre os membros do time, facilitar o rastreamento de recursos, preparar lançamentos de produção e ajudar na correção rápida de problemas de produção e/ou homologação. São elas:
* feature
* release
* hotfix
