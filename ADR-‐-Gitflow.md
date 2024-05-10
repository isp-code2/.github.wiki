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

### Feature
São usadas para desenvolver novos recursos para o próximo lançamento. Ao iniciar o desenvolvimento de um recurso o seguinte processo deve acontecer:

`Não esquecer de atualizar a branch develop antes de criar uma nova branch.`
> git checkout -b feature/myfeature develop

A essência de um branch feature é que ele existe enquanto o recurso estiver em desenvolvimento, mas eventualmente será mesclado novamente develop(para adicionar definitivamente o novo recurso ao próximo lançamento) ou descartado (no caso de um experimento decepcionante).

Ao finalizar o processo, devem ser mesclado na develop, através do procedimento de Pull Request + Code Review (O desenvolvedor que abriu o PR não pode aprovar o próprio PR, alguém do time precisa realizar o Code Review aplicando as boas práticas das ADRs).

### Release
Preparam uma nova versão para lançamento em produção. Toda criação de release, é importante que se tenha o release-notes preparado para informar o que está sendo entregue.
Uma branch de release deve-se originar da develop, com base no conjunto de feature que foi desenvolvido. Para criar uma branch release o seguinte processo deve acontecer:
> git checkout -b release/nome-recurso develop

Somente devem ser incluídos na versão os recursos desejados para o lançamento, recursos futuros para versões futuras não devem ser adicionadas na release.
No repositório o processo de mesclagem da release para a branch main só deve ser realizada pelo **TechLead** ou **Gerente** do projeto, após o processo de validação em ambiente de homologação ser aprovado pela diretoria e demais interessdos.
No servidor de produção deve se fazer executar um _git pull origin main_ para branch main no servidor de produção pelo **TechLead** ou **Gerente** do projeto aplicando a nova release.

### Hotfix
São branchs que serão geradas na existência de incidentes em produção, uma branch hotfix não deve ser gerado da branch develop e sim da branch release que esta aplicada em produção, após o a correção deve ser feita a mesclagem na branch release em questão, depois na master e por ultimo na develop, garantindo assim que a correção aplicada esteja disponível em todas as branchs.

### Padrão de nomenclatura de branchs
* Utilizar padrao kebbab-case
* Para as branchs relacionadas as features, release, hotfix seguir exemplo abaixo:
- branch principal -> main
- branch de desenvolvimento -> develop
- branch de funcionalidades -> feature/<nome-da-funcionalidade>
- branch de entrega -> release/<nome-da-entrega>
- branch de correção -> hotfix/<nome-do-bug>

### Semantic Commits

Quando falamos sobre evolução das aplicações versionadas dentro do GIT e entendimento de todo ciclo de vida, uma peça fundamental é a padronização dos "commits" com mensagens coerentes e claras sobre cada tomada de decisão realizada.

Para isso iremos utilizar o padrão semântico, que visa padronizar com prefixos cada uma das mensagens relacionadas as modificações realizadas.

Os textos do commits devem ser em português sem acento
O padrão de escrita deve ser: <type>[optional scope]: #<description>

https://github.com/iuricode/padroes-de-commits

