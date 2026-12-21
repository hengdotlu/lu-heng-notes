---
title: "Nota 74: Base da necessidade e pré-aprovação — o veto dos RIR às transferências de IPv4"
author: "Lu Heng (卢恒)"
note: 74
language: pt-pt
published: 2026-09-18
source: https://heng.lu/pt-pt/need-base-pre-approval-rir-ipv4-transfer-operator-rights-liability/
license: CC BY 4.0
credit: "Lu Heng (卢恒), heng.lu"
---

# Nota 74: Base da necessidade e pré-aprovação — o veto dos RIR às transferências de IPv4

Lu Heng (卢恒) — heng.lu — 2026-09-18

Porque é que os ISPs e operadores de telecomunicações não deveriam precisar da autorização do seu guardião de registos para investir

Um fornecedor de serviços de Internet (ISP) não recorre a um registo para que este se torne o seu comité de investimento.

Consideremos um operador que está a expandir a sua rede. Os seus engenheiros conceberam a implantação. A sua equipa financeira arranjou o dinheiro. Um vendedor está pronto para transferir os recursos IPv4. As partes identificaram o bloco, verificaram-se mutuamente e acordaram os termos comerciais.

Depois o registo pede ao operador que justifique a sua necessidade empresarial.

É esta a questão tratada aqui: a “base da necessidade”, ou avaliação das transferências de IPv4 baseada nas necessidades, e os processos de pré-aprovação construídos em torno dela. O assunto não é a autenticação de uma transferência. É a exigência de que um comprador satisfaça a avaliação de um Registo Regional da Internet (RIR) sobre a quantidade de espaço de endereços que deve adquirir e quando deve utilizá-lo.

Para o operador, a pergunta vem antes da rapidez do processamento ou da compensação: onde adquiriu o guardião de registos o direito de tomar essa decisão de investimento?

A minha resposta, ao abrigo da Primazia do Código em Execução, é que a função de registo não fornece tal direito. A verificação técnica e a autorização comercial são funções diferentes. A existência da primeira não estabelece a legitimidade da segunda. Esse é o limite desenvolvido nas Notas 64 e 65 e enunciado no Artigo VI da Nota 72, A Carta de Direitos da Coordenação da Unicidade.[^doctrine]

O teste dos primeiros princípios: altere a previsão, mantenha a rede constante

Comece pelo problema real de coordenação, não pela descrição que a instituição prefere fazer de si própria.

Os registos de recursos numéricos precisam de distinguir alterações autorizadas de instruções falsificadas e de reivindicações incompatíveis. Os participantes precisam de provas fiáveis de controlo, de um histórico auditável e de informação de segurança coerente. Estes requisitos dizem respeito à possibilidade de confiar numa alteração.

Compare agora duas transferências propostas. O prefixo é idêntico. As partes e a sua autoridade são idênticas. O instrumento de transferência é autêntico. Não existe nenhuma reivindicação conflituante. O encaminhamento proposto e a transição de segurança são idênticos.

Apenas muda a previsão do comprador: implantação no prazo de dezoito meses num caso, implantação ao longo de trinta e seis meses no outro.

O que mudou no problema da unicidade?

Nada.

Uma avaliação da necessidade pode produzir um resultado de elegibilidade comercial diferente. Mas as provas que autenticam a alteração de controlo não se tornaram mais fracas. Não apareceu um segundo titular. Nenhuma assinatura falsificada se tornou genuína. Nenhum defeito de segurança do encaminhamento foi corrigido por encurtar uma previsão empresarial.

Quando uma regra altera a elegibilidade comercial sem alterar as condições técnicas relevantes, a sua justificação não pode ser simplesmente “unicidade”.

Isto não apaga a história. A RFC 7020 descreve a gestão de um conjunto finito, a alocação hierárquica e o registo como funções distintas do Sistema de Registo de Números da Internet. A necessidade operacional fazia parte desse quadro de alocação.[^rfc7020] A questão é saber se essa história estabelece um direito continuado de julgar compras de recursos já detidos por outra pessoa. Não estabelece esse direito apenas pela repetição.

Uma regra para distribuir um conjunto não alocado é uma regra para decidir como esse conjunto é emitido. Uma transferência no mercado secundário é um acontecimento diferente. O registo não fornece a contrapartida do vendedor nem financia o investimento do comprador. Aplicar-lhe um teste da era da alocação exige uma justificação separada.

O meu princípio é mais estreito do que afirmar que todas as transações de mercado são sensatas: o juízo comercial não pertence à camada obrigatória de coordenação, salvo quando a escolha ameaça efetivamente um invariante técnico partilhado.[^doctrine]

A fraude exige controlos de prova. As reivindicações conflituantes exigem resolução. As restrições jurídicas vinculativas exigem cumprimento por quem a elas está sujeito. Nenhuma destas situações cria um mandato geral para que o registo decida se o plano de expansão de um ISP é suficientemente convincente.

O que significa “base da necessidade” nas regras publicadas

As diferenças entre registos importam. A “base da necessidade” não é uma regra idêntica aplicada em todo o lado.

APNIC torna explícita a distinção na secção 11.1.3 das suas Políticas de Recursos de Números da Internet, APNIC-127, versão 015, datada de 20 de fevereiro de 2025. Os destinatários de transferências devem demonstrar um plano detalhado para utilizar os recursos no prazo de vinte e quatro meses. Os titulares existentes também devem mostrar a utilização anterior e o cumprimento relativo a delegações anteriores. A secção 11.2.3 aplica essas condições dos destinatários às transferências inter-RIR recebidas.[^apnic-policy]

ARIN separa a transferência inicial mínima de aquisições maiores. O seu Manual de Políticas de Recursos Numéricos, secção 8.5.5, prevê uma via para um bloco inicial ou adicional maior através da documentação de uma utilização de pelo menos 50% no prazo de vinte e quatro meses. A secção 8.5.6 exige uma utilização eficiente de pelo menos 50% das detenções cumulativas para organizações com uma alocação ARIN que procurem endereços adicionais. Outras disposições fornecem alternativas e exceções específicas. Não são simplesmente verificações de que o vendedor autorizou a transferência.[^arin-policy]

As Políticas de Transferência de Recursos da RIPE NCC, de outubro de 2023, não impõem uma demonstração geral de necessidades futuras para transferências intrarregionais comuns. A secção 3.2 exige separadamente um plano para utilizar pelo menos 50% no prazo de cinco anos para transferências recebidas de regiões que exigem que a região destinatária mantenha políticas baseadas em necessidades. Mantêm-se outras restrições às transferências; a ausência de um teste geral de necessidade não significa ausência de regras.[^ripe-policy]

Esta variação não prova que todas as restrições sejam ilegais. Prova algo mais fundamental para o argumento técnico: um exame geral da necessidade não é inseparável da manutenção de um registo de transferências funcional.

Um teste de necessidade também pode circular através de condições de compatibilidade entre registos. Trata-se de uma condição ligada à cooperação institucional, não de uma prova de que a previsão do comprador faça parte da identidade técnica de um endereço.

A distinção importa para os operadores porque os nossos planos de implantação não se tornam mais ou menos autênticos quando a origem de um bloco muda de registo.

O registo histórico já contém a objeção

Este argumento não começou com a presente nota.

Na APNIC 31, em 2011, Geoff Huston, falando explicitamente como indivíduo, advertiu que barreiras artificiais à entrada no registo poderiam empurrar as transações para fora do registo e prejudicar a sua exatidão. Na mesma transcrição, Nigel Titley explicou que as condições baseadas em necessidades tinham sido mantidas na política de transferências anterior da RIPE para garantir a sua aprovação: “Foi uma concessão.”[^apnic31]

Isso é prova de uma escolha institucional contestada, não de uma exigência de engenharia intemporal.

Em setembro de 2017, a APNIC discutiu a prop-118, que propunha eliminar a avaliação de necessidades para transferências, sujeita a uma exceção inter-RIR. O resumo do Secretariado registou argumentos sobre manutenção de registos, a distinção relativamente à distribuição do conjunto livre e a divulgação de informações empresariais sensíveis. Registou também as preocupações opostas: especulação, açambarcamento, abuso e fraude. A proposta não chegou a consenso nessa reunião e acabou abandonada em fevereiro de 2019.[^prop118-history][^prop118-discussion]

O resumo registou igualmente a defesa de que apenas uma transferência fora recusada por falta de demonstração de necessidade nos doze meses anteriores.[^prop118-discussion]

Um número baixo de recusas não mede o custo do processo. Não revela o tempo consumido por candidatos aprovados, os compromissos reorganizados, os pedidos reduzidos ou as transações nunca tentadas.

Nem uma preocupação com transferências fraudulentas responde à distinção entre autenticar a instrução de um vendedor e avaliar a previsão de procura de um comprador. Um controlo proposto deve ser testado contra a falha específica que afirma prevenir.

A questão histórica não é, portanto, saber se alguém reparou no limite. O registo mostra que os participantes repararam. A questão por resolver é por que razão a análise da procura comercial permaneceu uma condição para registar transferências.

Um operador compra prontidão, não apenas utilização atual

A janela de previsão do registo e o horizonte de investimento de um operador não são a mesma coisa.

Considere-se um ISP regional que se prepara para servir um novo cliente empresarial. O cliente quer provas de que haverá capacidade antes de se comprometer com a migração. O ISP quer adquirir os recursos antes de prometer a entrega. Uma avaliação da necessidade que insista em provas mais fortes de procura comprometida pode fazer com que o recurso só fique disponível depois de obtido o compromisso que ele próprio é necessário para garantir.

Isto não prova que todas as candidaturas encontrem esse problema. Identifica uma via de falha: exigir o negócio concluído como prova para adquirir um input necessário para o construir.

A mesma lógica aplica-se à capacidade de reserva, à expansão faseada da rede e às aquisições feitas para evitar compras repetidas. A capacidade não utilizada hoje pode ter valor de opção amanhã. O seu custo de manutenção dá ao operador uma razão para não a adquirir casualmente. Um limiar de utilização do registo não pode, por si só, determinar se essa opção vale o seu preço.

O lado negativo comercial permanece com o operador. Se a previsão estiver errada, o operador fica com inventário excedentário. Se estiver certa, mas a aquisição for atrasada, o operador pode perder o cliente. O registo não assume nenhum dos lados dessa posição de investimento.

Este é o ponto da Decisão Futura Localizada: estas escolhas comerciais devem permanecer fora das regras comuns de validação, e não ser devolvidas ao operador apenas depois de uma aprovação central.[^doctrine]

A vontade de pagar não é um teste completo de benefício social. É prova de que uma parte identificada está preparada para comprometer capital. Uma alegação de açambarcamento também não é um teste completo de dano. Quando existe fraude efetiva, manipulação de mercado ou conduta anticoncorrencial, os factos relevantes e os padrões jurídicos devem ser examinados. Comprar antes da implantação não é, por si só, prova de nenhuma dessas situações.

Há também o lado do vendedor. Um operador que venda endereços excedentários pode estar a converter capacidade inativa em financiamento para fibra, trânsito ou equipamento. Bloquear o comprador pode, portanto, atrasar simultaneamente as decisões de capital de duas empresas.

O vendedor pode também ser membro do registo. A instituição não pode provar que protege os membros apenas restringindo o que um membro pode comprar a outro.

A pré-aprovação não responde à questão da autoridade

A pré-aprovação antecipa uma avaliação. Não estabelece por que razão a avaliação pertence ali.

A APNIC oferece aos destinatários a opção de avaliar as suas necessidades antes de localizar um vendedor. O seu guia afirma que a aprovação dura vinte e quatro meses e que uma transferência dentro do tamanho aprovado não exige que o destinatário volte a fornecer a justificação.[^apnic-preapproval]

A ARIN também oferece pré-aprovação com base na necessidade projetada para vinte e quatro meses e afirma que os pedidos de transferência qualificados apresentados nesse período não serão sujeitos a nova verificação da avaliação de necessidades.[^arin-preapproval]

São compromissos úteis dentro do processo existente. Um operador deve preservá-los ao fazer acordos comerciais. Uma disputa posterior sobre reabrir uma questão já resolvida é diferente da objeção mais ampla à análise obrigatória das necessidades.

Mas mesmo uma pré-aprovação perfeitamente respeitada deixa intocada a questão subjacente: por que deveria o plano de aquisição do operador exigir o assentimento comercial do guardião de registos?

Há também uma distinção entre prazo de resposta e prazo de conclusão. A página de pré-aprovação da ARIN promete respostas no prazo de dois dias úteis, incluindo ciclos subsequentes de perguntas e respostas; isso não é uma promessa de concluir toda a avaliação em dois dias.[^arin-preapproval]

Um processo pode cumprir todos os prazos de resposta e, ainda assim, demorar muito mais a resolver-se. A justificação de uma determinada duração depende dos pedidos e das provas efetivos. Um operador não pode avaliar o risco de execução apenas pela rapidez da resposta.

Uma autorização mais rápida não é o mesmo produto que a liberdade de uma exigência de autorização desnecessária.

A qualidade de membro não torna o registo o principal do membro

Um membro de um RIR tem várias relações separadas: com os seus clientes, fornecedores, investidores e registo. Colapsá-las em “comunidade” obscurece quem assumiu cada compromisso e quem suporta cada perda.

Um funcionário técnico pode estar autorizado a manter registos do registo sem estar autorizado a delegar a estratégia de aprovisionamento da empresa. O âmbito de qualquer autoridade tem de ser estabelecido a partir da nomeação ou do acordo efetivo. A participação na discussão não substitui essa análise.

Da mesma forma, a qualidade de membro não significa que todos os outros membros tenham direito a aprovar o investimento de um operador. Concorrentes comerciais podem partilhar um sistema de referência técnica sem partilharem um comité de investimento.

A fonte prática da alavancagem do registo é a substituição. Pode o operador obter a mesma atualização reconhecida de outro fornecedor, preservando o recurso e a sua continuidade? Ou tem de abandonar a transação, substituir os recursos ou aceitar uma posição operacional diferente?

Comprar um ativo diferente não é o mesmo que substituir o administrador do ativo que já foi contratado.

Essa distinção é central para o argumento da portabilidade na Nota 67: a portabilidade ao nível do recurso diz respeito ao registo e à prova de controlo, não apenas à mudança da qualidade de membro da empresa ou do seu endereço legal.[^portability]

Uma pequena instituição pode controlar uma dependência importante. O poder de mercado é avaliado através de restrições concorrenciais e alternativas, não pelo número de funcionários. A Comissão Australiana da Concorrência e do Consumidor identifica explicitamente as barreiras à entrada e a ausência de restrições por parte de clientes ou concorrentes como considerações relevantes.[^accc-market]

A capacidade de reter uma atualização estabelece alavancagem prática. Não estabelece, por si só, o direito legal a todas as condições impostas através dessa alavancagem.

Exposição jurídica: contestar a conduta e a regra

O princípio da responsabilidade é simples: uma instituição que obstrua ilegalmente o comércio deve responder pela perda económica recuperável que a sua conduta cause. A legislação australiana da concorrência prevê expressamente uma via de indemnização pela perda causada por infrações às suas disposições de concorrência.[^cca-remedies]

Uma ação judicial continua a precisar de causa de pedir, jurisdição, causalidade e provas. O argumento arquitetural contra a aprovação baseada em necessidades não substitui esses elementos. Identifica aquilo que deve ser contestado; o direito determina a reparação disponível.

Existem dois litígios diferentes. Um diz respeito a uma conduta que se afasta de um contrato ou compromisso aplicável. O outro diz respeito a uma restrição que pode ser ilegal em si mesma, mesmo quando o pessoal a aplica exatamente como está escrita.

Obrigações contratuais e confiança

O acordo de adesão da APNIC publicado exige que esta forneça direitos e serviços de acordo com o seu plano de adesão e outros documentos da APNIC. O acordo também escolhe o direito e os tribunais de Queensland, sujeito ao seu documento de resolução de litígios.[^apnic-agreement]

O processo jurídico do membro deve, portanto, identificar o acordo efetivamente assinado, os documentos incorporados e a aprovação específica. O registo exigiu algo que esses instrumentos não exigiam? Reabriu uma avaliação que o compromisso aplicável já tinha resolvido? Não cumpriu uma obrigação que se tinha tornado devida?

Estas são questões de interpretação e execução contratual, não apenas de saber se um candidato permaneceu educado num pedido de apoio.

As indemnizações contratuais comparam normalmente a posição efetiva do lesado com a posição que o cumprimento adequado teria produzido, sujeita aos limites aplicáveis, incluindo os limites relativos à causalidade remota e à mitigação. Não se limitam automaticamente ao preço do serviço administrativo.[^contract-damages]

Invocar um compromisso existente para reduzir a exposição não significa admitir que a aprovação baseada em necessidades seja justificada como arquitetura permanente. Os operadores podem fazer cumprir as obrigações de hoje enquanto contestam a conceção que as tornou necessárias.

Poder de mercado e dano à concorrência

A secção 46 da Competition and Consumer Act 2010 da Austrália proíbe a conduta de uma empresa com poder de mercado substancial quando tenha por objetivo, efeito ou provável efeito reduzir substancialmente a concorrência num mercado abrangido pela secção.[^cca46]

A análise deve identificar o mercado relevante e a sua ligação aos serviços do registo. Deve examinar substitutos, barreiras à entrada e as consequências concorrenciais da restrição. O incómodo de um operador, por si só, não prova uma violação do direito da concorrência. A ACCC deixa clara a distinção: ter poder de mercado não é, por si só, ilegal, e a recusa de contratar não é automaticamente proibida.[^accc-market]

Uma alegação séria perguntaria se as condições contestadas impedem operadores capazes de entrar ou expandir-se, excluem um modelo de oferta concorrente ou restringem a mobilidade dos recursos de formas que prejudiquem materialmente a concorrência. São hipóteses a testar através de transações, provas de clientes e análise de mercado — não conclusões estabelecidas por este ensaio.

A comparação relevante não é “ausência de coordenação”. É coordenação com controlo autenticado e registos exatos, mas sem a restrição comercial baseada em necessidades que está a ser contestada. Essa comparação testa se a limitação adicional contribui com algo necessário ou se simplesmente restringe a participação.

Quando a infração legal e a perda forem demonstradas, a secção 82 permite ações de indemnização. A secção 80 fornece um mecanismo de injunção para infrações relevantes.[^cca-remedies] Um membro não precisa de tratar uma discussão interna de política como o único lugar concebível para contestar uma restrição comercial.

A cláusula de exclusão é outra questão, não a resposta

O acordo da APNIC procura uma exclusão ampla de responsabilidade, na medida permitida pela lei e sujeita a exceções especificadas. Simultaneamente, exige que os membros a indemnizem pelas perdas resultantes das violações dos membros.[^apnic-agreement]

A redação estabelece a distribuição de risco que a instituição procura. A sua aplicabilidade e aplicação a uma reclamação específica continuam por testar.

Para contratos australianos elegíveis, celebrados em formulário padrão com pequenas empresas, o regime das cláusulas contratuais abusivas é especialmente relevante. O quadro posterior a novembro de 2023 inclui empresas com menos de 100 trabalhadores ou um volume de negócios anual inferior a 10 milhões de dólares australianos, sujeito aos requisitos relativos ao contrato e à entrada em vigor. Examina o desequilíbrio significativo, a necessidade de proteger interesses legítimos e o prejuízo. Um tribunal considera o contrato no seu conjunto; uma cláusula desfavorável não é automaticamente inválida.[^accc-contracts]

Um operador deve examinar um alegado veto comercial juntamente com a capacidade invocada de alterar as suas condições, a saída disponível e a limitação da reparação. O efeito combinado importa mais do que qualquer cláusula lida isoladamente.

A defesa não pode terminar em “assinou”. Do mesmo modo, a alegação não pode terminar em “não tínhamos alternativa”. Ambas têm de ser testadas à luz do acordo efetivo e do direito aplicável.

Instituições técnicas privadas já enfrentaram responsabilidade

A proposição mais ampla de que a especialização técnica ou o estatuto sem fins lucrativos afastam a conduta comercial do escrutínio jurídico já foi testada noutros contextos.

Em American Society of Mechanical Engineers v. Hydrolevel Corp., 456 U.S. 556 (1982), o Supremo Tribunal dos Estados Unidos considerou a organização de normalização sem fins lucrativos civilmente responsável, ao abrigo do direito antitrust, pelas violações antitrust dos seus agentes cometidas com autoridade aparente. Uma interpretação técnica tinha sido usada contra um produto concorrente.[^hydrolevel]

Em Allied Tube & Conduit Corp. v. Indian Head, Inc., 486 U.S. 492 (1988), o Tribunal rejeitou a imunidade antitrust de Noerr para a manipulação, por um fabricante, de um processo privado de normalização. A influência da associação e a adoção do seu código pelas autoridades públicas não transformaram a conduta privada contestada em ação governamental protegida.[^allied-tube]

Nenhuma das decisões determina a validade de um teste de necessidades de um RIR. Estabelecem que a maquinaria privada de normalização não é um porto seguro jurídico geral. O caso de um operador tem de provar a conduta relevante, não importar o resultado de um litígio diferente.

A ausência de uma contestação bem-sucedida a uma prática específica do registo não pode ser tratada como uma decisão que a confirma. A ausência de execução coerciva é uma circunstância, não uma imunidade.

A perda deve ser documentada num processo probatório

Um atraso do registo deve ser analisado através do caminho crítico do operador.

Suponha-se que um operador comprometeu 2 milhões de dólares americanos de fundos emprestados que não podem ser devolvidos ou utilizados durante um bloqueio adicional de sessenta dias. A uma taxa de financiamento anual presumida de 10%, os juros simples desse período são aproximadamente 32 877 dólares americanos. Trata-se de uma ilustração, não de uma perda de transferência observada nem de uma cotação de financiamento atual.

Uma reclamação real teria de demonstrar se o dinheiro ficou efetivamente imobilizado, que juros foram incorridos e se a conduta contestada causou o período adicional. Capital que permaneceu livremente disponível não pode ser tratado como preso apenas para aumentar a reclamação.

A mesma disciplina aplica-se aos custos de endereços substitutos, à implementação reagendada e aos negócios perdidos com clientes. Receita perdida não é automaticamente lucro perdido. O preço de compra não é automaticamente uma perda se o comprador conservar o seu dinheiro. Os custos evitados e a mitigação bem-sucedida têm de ser contabilizados.[^contract-damages]

O registo decisivo liga quatro elementos: os requisitos e as provas; a ação do registo e a razão indicada; a transação que, de outro modo, teria prosseguido; e as consequências financeiras incrementais.

Preserve as versões das regras e da aprovação invocadas. Separe o tempo gasto a obter provas de autenticação em falta do tempo gasto a responder a perguntas sobre necessidades comerciais. Estabeleça quando o vendedor, o financiamento e a implantação a jusante estavam prontos. Registe os obstáculos independentes com o mesmo cuidado que os criados pelo registo.

Para uma reclamação concorrencial, acrescente provas de efeitos para além de um único balanço: se a escolha dos clientes, a entrada ou a expansão foram prejudicadas. Para uma reclamação contratual, identifique a obrigação específica violada. As reclamações podem sobrepor-se factualmente sem se tornarem juridicamente intercambiáveis.

Mais importante ainda, não confunda uma aprovação eventual com ausência de perda. Um encargo de financiamento já pago ou uma oportunidade comercial realmente perdida não desaparece quando um pedido é encerrado.

O montante tem de ser provado. A instituição não deve ser presumida isenta de responder por ele.

A responsabilidade não compra um direito de governar

Há uma armadilha em parar na compensação.

Um registo poderia aceitar mais responsabilidade mantendo o mesmo veto comercial desnecessário. Isso atribuiria um preço a algumas consequências. Não corrigiria o problema da autoridade.

A minha posição não é que os RIR possam aprovar os nossos planos empresariais quando tiverem seguro suficiente. É que a aprovação do plano empresarial não pertence à função comum de coordenação. A responsabilidade diz respeito ao dano já causado; a arquitetura diz respeito à remoção do mecanismo que o pode causar novamente.

Os três princípios continuam a ser as restrições de conceção. A Especificação Inicial Mínima limita as regras comuns aos requisitos verificáveis de unicidade, controlo, segurança e interoperabilidade. A Decisão Futura Localizada deixa o investimento, o calendário de implantação e os acordos comerciais fora dessas regras comuns. A Adoção Voluntária impede que preferências institucionais posteriores se tornem obrigatórias apenas por serem publicadas.[^doctrine]

O objetivo de longo prazo é um estado verificável de forma independente e portátil — não um comité substituto que administre o mesmo teste de necessidade. A validade ordinária não deveria exigir a opinião permanente de uma instituição sobre o plano comercial de um operador.

Esse objetivo acarreta obrigações de engenharia. A autenticação, os históricos conflituantes, as chaves comprometidas, o replay, a sucessão segura e os limites de compatibilidade têm de ser resolvidos. A Nota 64 reconhece expressamente os riscos de segurança e fragmentação; não promete que a descentralização elimine todos os modos de falha.[^doctrine]

Durante a transição, os registos existentes podem continuar a manter registos úteis e serviços de publicação. Essas funções devem permanecer separáveis da decisão comercial. A replicação de uma base de dados, por si só, não é suficiente para a sucessão do RPKI: a assinatura, os certificados e a continuidade das partes confiantes também exigem uma transição operacional. Essa distinção é desenvolvida na Nota 70.[^continuity]

O objetivo não é eliminar provas. É eliminar a discricionariedade desnecessária do guardião de registos sobre aquilo que as provas podem descrever.

A conclusão do operador

Para um ISP, uma operadora de telecomunicações ou outro operador de rede, a questão não é saber se um departamento de aprovações baseado em necessidades pode tornar-se mais prestável. É saber se um fornecedor de coordenação deve ocupar o ponto de decisão.

Suportamos o custo da aquisição, da capacidade não utilizada, da implantação e da entrega ao cliente. O trabalho do registo não é substituir a nossa previsão pela sua. O seu papel útil é tornar o controlo legível e as transferências fiáveis sem se tornar o principal comercial.

A base da necessidade não é prova de controlo. A pré-aprovação não é a fonte do direito de um operador investir. A qualidade de membro não é uma delegação da atividade do membro ao seu guardião de registos.

Quando uma obstrução acionável causa perda económica, a instituição responsável deve enfrentar a reclamação ao abrigo do direito comum. Isso não legitima a obstrução depois de lhe ser atribuído um preço.

Conserve as provas. Preserve a unicidade e a continuidade. Remova o veto comercial.

As nossas redes precisam de registos fiáveis. Não precisam da autorização de um registo para ter um futuro.

Fontes e registo histórico

As fontes de política abaixo estabelecem requisitos publicados e debates registados, não conclusões judiciais de que um determinado registo tenha atuado ilegalmente. As autoridades jurídicas identificam os testes e as vias de recurso aplicáveis; a análise não relata uma decisão que invalide a avaliação das transferências baseada em necessidades dos RIR. Os documentos foram revistos em 18 de setembro de 2026. As datas abaixo identificam o documento ou acontecimento, sem presumir que uma página atual descreva todas as transações anteriores.

[^doctrine]: Lu Heng, [Nota 64: Especificação Inicial Mínima, Decisão Futura Localizada e Adoção Voluntária]

[Nota 65: Primazia do Código em Execução]

[Nota 72: A Carta de Direitos da Coordenação da Unicidade] 1 de julho de 2026, especialmente o Artigo VI. Os princípios autorais foram retirados da *Exportação Completa das Notas de Heng.lu*, exportada em 3 de julho de 2026; estes princípios são o quadro analítico, não decisões judiciais.

[^rfc7020]: R. Housley, J. Curran, G. Huston e D. Conrad, [RFC 7020: O Sistema de Registo de Números da Internet], agosto de 2013, especialmente a secção 2. Descreve a gestão de recursos finitos, a alocação hierárquica e o registo; é uma descrição técnica histórica, não uma decisão sobre a responsabilidade privada nas transferências.

[^apnic-policy]: APNIC, [Políticas de Recursos de Números da Internet da APNIC], APNIC-127, versão 015, 20 de fevereiro de 2025, secções 11.1.3 e 11.2.3. Página assinalada como ativa aquando da revisão.

[^arin-policy]: ARIN, [Manual de Políticas de Recursos Numéricos], secções 8.5.2–8.5.7. A página consultada apresentava “Versão 2025.1 – 3 de março de 2026”; ambos os elementos desse cabeçalho são preservados aqui sem os reconciliar silenciosamente. A elegibilidade para o tamanho inicial mínimo, as transferências maiores/adicionais e os critérios alternativos são disposições separadas.

[^ripe-policy]: RIPE, [Políticas de Transferência de Recursos da RIPE], outubro de 2023, secções 2 e 3.2. Nota de identificação arquivística: o URL consultado termina em `ripe-807.pdf`, enquanto a capa do PDF imprime “Document ID: ripe-806.” A política é, por isso, identificada pelo título, data, secções e URL de consulta. Esta fonte foi verificada visualmente nas três páginas.

[^apnic31]: APNIC 31, Hong Kong, [transcrição das sessões 1 e 2 do Policy SIG], 2011, discussão dos requisitos de necessidade nas transferências. Geoff Huston identificou explicitamente a sua intervenção como contribuição individual. As palavras citadas de Nigel Titley dizem respeito ao compromisso da política anterior da RIPE, não a uma decisão jurídica nem a uma declaração sobre toda a política posterior da RIPE.

[^prop118-history]: APNIC, [prop-118: Política sem necessidade na região APNIC], histórico da proposta: discussão na APNIC 44 em 14 de setembro de 2017; abandono em 28 de fevereiro de 2019.

[^prop118-discussion]: Secretariado da APNIC, [Discussão comunitária da prop-118], resumo da discussão da APNIC 44 e das contribuições na lista, setembro de 2017. Os pontos de apoio e oposição enumerados são argumentos registados. A declaração sobre uma recusa refere-se aos doze meses anteriores nessa discussão histórica; não é uma estatística atual nem uma medida do dano comercial total.

[^apnic-preapproval]: APNIC, [Guia de Transferências IPv4], disposições sobre “pré-aprovação de transferências” e caducidade, revisto em 18 de setembro de 2026.

[^arin-preapproval]: ARIN, [Apresentação de um pedido de pré-aprovação de transferência], avaliação da necessidade projetada, reverificação, tempos de resposta da análise e duração da aprovação, revisto em 18 de setembro de 2026.

[^portability]: Lu Heng, [Nota 67: Quando a Companhia da Água Diz que a Sua Casa lhe Pertence], 4 de junho de 2026. Portabilidade ao nível do recurso distinguida da migração de membros na exportação das notas fornecida.

[^accc-market]: Comissão Australiana da Concorrência e do Consumidor, [Abuso de poder de mercado], revisto em 18 de setembro de 2026. Poder de mercado, restrições concorrenciais, recusa de contratar e limitações sobre inputs essenciais.

[^cca46]: Austrália, [Competition and Consumer Act 2010, secção 46], compilação datada de 27 de agosto de 2026. Os requisitos de ligação ao mercado e de redução substancial da concorrência têm de ser demonstrados numa reclamação específica.

[^cca-remedies]: Austrália, [Competition and Consumer Act 2010, secções 80 e 82], compilação datada de 27 de agosto de 2026. Injunções relevantes e ações privadas de indemnização; a reparação depende das condições legais e dos factos.

[^apnic-agreement]: APNIC, [Acordo de Adesão], cláusulas 3.1, 3.3, 5.2 e 5.3, revisto em 18 de setembro de 2026. Este é o modelo publicado; o reclamante deve demonstrar qual o acordo celebrado e quais os documentos incorporados que regem a sua própria relação.

[^accc-contracts]: Comissão Australiana da Concorrência e do Consumidor, [Contratos], cláusulas contratuais abusivas, cobertura das pequenas empresas e alterações com início em 9 de novembro de 2023. As regras de entrada em vigor, o requisito de formulário padrão, as exclusões legais, a aplicação territorial e as circunstâncias de cada contrato exigem análise separada.

[^contract-damages]: Supremo Tribunal de Nova Gales do Sul, [texto sobre a medida das indemnizações por incumprimento contratual], Commercial Law Quarterly, março–maio de 2025, especialmente a discussão do princípio compensatório, do contrafactual de cumprimento, da distância causal, da mitigação e da prova da perda. Trata-se de material explicativo publicado pelo poder judicial, não de um caso RIR.

[^hydrolevel]: Supremo Tribunal dos Estados Unidos, [American Society of Mechanical Engineers, Inc. v. Hydrolevel Corp., 456 U.S. 556], 1982, especialmente pp. 565–576. Decisão principal reproduzida pela Justia. Trata da responsabilidade antitrust por agentes que atuam com autoridade aparente; não é uma decisão sobre um RIR.

[^allied-tube]: Supremo Tribunal dos Estados Unidos, [Allied Tube & Conduit Corp. v. Indian Head, Inc., 486 U.S. 492], 1988, especialmente pp. 499–511. Decisão principal reproduzida pela Justia. Diz respeito aos limites da imunidade Noerr para a conduta privada de normalização contestada, não a uma regra geral que invalide normas técnicas.

[^continuity]: Lu Heng, [Nota 70: A Falácia da Continuidade do Registo — Proteja o Livro-razão, Não o Guardião], 24 de junho de 2026. Continuidade da função de registo, isolamento de litígios e sucessão do RPKI, a partir da exportação das notas fornecida.

---

Lu Heng (卢恒) · Note 74 · https://heng.lu/pt-pt/need-base-pre-approval-rir-ipv4-transfer-operator-rights-liability/ · CC BY 4.0

Lu Heng (卢恒) propôs a teoria da Internet descentralizada, um ponto de viragem na história da Internet.
