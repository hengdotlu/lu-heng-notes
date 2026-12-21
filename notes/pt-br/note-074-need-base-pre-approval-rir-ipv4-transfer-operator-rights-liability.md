---
title: "Nota 74: Base de necessidade e pré-aprovação — O veto dos RIRs às transferências de IPv4"
author: "Lu Heng (卢恒)"
note: 74
language: pt-br
published: 2026-09-18
source: https://heng.lu/pt-br/need-base-pre-approval-rir-ipv4-transfer-operator-rights-liability/
license: CC BY 4.0
credit: "Lu Heng (卢恒), heng.lu"
---

# Nota 74: Base de necessidade e pré-aprovação — O veto dos RIRs às transferências de IPv4

Lu Heng (卢恒) — heng.lu — 2026-09-18

Por que ISPs e operadoras de telecomunicações não deveriam precisar da permissão de seu guardião de registros para investir

Um provedor de serviços de Internet (ISP) não procura um registry para transformá-lo em seu comitê de investimentos.

Considere um operador que expande sua rede. Seus engenheiros projetaram a implantação. Sua equipe financeira arranjou o dinheiro. Um vendedor está pronto para transferir os recursos IPv4. As partes identificaram o bloco, verificaram umas às outras e concordaram com os termos comerciais.

Então o registry pede que o operador justifique sua necessidade empresarial.

Este é o problema tratado aqui: “base de necessidade”, ou avaliação de transferência de IPv4 baseada em necessidade, e os processos de pré-aprovação construídos em torno dela. O assunto não é autenticar uma transferência. É exigir que um comprador satisfaça a avaliação de um Registro Regional da Internet (RIR) sobre quanto espaço de endereços deveria adquirir e quando deveria utilizá-lo.

Para o operador, a pergunta vem antes da velocidade de processamento ou da compensação: de onde o mantenedor do registro adquiriu o direito de tomar essa decisão de investimento?

Minha resposta, sob a Primazia do Código em Execução, é que a função de registry não fornece tal direito. Verificação técnica e permissão comercial são funções diferentes. A existência da primeira não estabelece a legitimidade da segunda. Esse é o limite desenvolvido nas Notas 64 e 65 e declarado no Artigo VI da Nota 72, A Declaração de Direitos da Coordenação da Unicidade.[^doctrine]

O teste dos primeiros princípios: mude a previsão, mantenha a rede constante

Comece pelo problema real de coordenação, não pela descrição preferida que a instituição faz de si mesma.

Os registros de recursos numéricos precisam distinguir mudanças autorizadas de instruções forjadas e reivindicações incompatíveis. Os participantes precisam de evidência confiável de controle, histórico auditável e informações de segurança coerentes. Esses requisitos dizem respeito a saber se uma mudança é confiável.

Agora compare duas transferências propostas. O prefixo é idêntico. As partes e sua autoridade são idênticas. O instrumento de transferência é autêntico. Não há reivindicação conflitante. O roteamento proposto e a transição de segurança são idênticos.

Apenas a previsão do comprador muda: implantação em dezoito meses num caso, implantação ao longo de trinta e seis meses no outro.

O que mudou no problema da unicidade?

Nada.

Uma avaliação de necessidade pode produzir um resultado de elegibilidade comercial diferente. Mas a evidência que autentica a mudança de controle não ficou mais fraca. Nenhum segundo titular apareceu. Nenhuma assinatura forjada se tornou genuína. Nenhum defeito de segurança de roteamento foi corrigido pelo encurtamento de uma previsão empresarial.

Quando uma regra muda a elegibilidade comercial sem mudar as condições técnicas relevantes, sua justificativa não pode ser simplesmente “unicidade”.

Isso não apaga a história. A RFC 7020 descreve gestão de um conjunto finito, alocação hierárquica e registro como funções distintas do Sistema de Registro de Números da Internet. A necessidade operacional fazia parte desse quadro de alocação.[^rfc7020] A pergunta é se essa história estabelece um direito contínuo de julgar compras de recursos já detidos por outra pessoa. Ela não estabelece esse direito apenas por repetição.

Uma regra para distribuir um conjunto não alocado é uma regra para decidir como esse conjunto é emitido. Uma transferência no mercado secundário é outro evento. O registry não fornece a contraprestação do vendedor nem financia o investimento do comprador. Aplicar a ela um teste da era da alocação exige uma justificativa separada.

Meu princípio é mais estreito que a afirmação de que toda transação de mercado é sábia: o juízo comercial não pertence à camada obrigatória de coordenação, a menos que a escolha realmente ameace um invariante técnico compartilhado.[^doctrine]

Fraude exige controles de evidência. Reivindicações conflitantes exigem resolução. Restrições jurídicas vinculantes exigem conformidade daqueles a elas sujeitos. Nenhuma dessas coisas cria um mandato geral para que o registry decida se o plano de expansão de um ISP é suficientemente convincente.

O que “base de necessidade” significa nas regras publicadas

As diferenças entre registries importam. “Base de necessidade” não é uma regra idêntica aplicada em todo lugar.

A APNIC explicita a distinção na seção 11.1.3 de suas Políticas de Recursos Numéricos da Internet, APNIC-127, versão 015, datada de 20 de fevereiro de 2025. Os destinatários de transferências devem demonstrar um plano detalhado para usar os recursos em vinte e quatro meses. Os titulares atuais também devem mostrar uso passado e conformidade relativa a delegações anteriores. A seção 11.2.3 aplica essas condições dos destinatários às transferências inter-RIR recebidas.[^apnic-policy]

A ARIN separa a transferência inicial mínima de aquisições maiores. Seu Manual de Políticas de Recursos Numéricos, seção 8.5.5, oferece uma via para um bloco inicial maior ou adicional por meio de documentação de uso de pelo menos 50% em vinte e quatro meses. A seção 8.5.6 exige utilização eficiente de pelo menos 50% das posses acumuladas para organizações com alocação da ARIN que buscam endereços adicionais. Outras disposições fornecem alternativas e exceções específicas. Essas não são apenas verificações de que o vendedor autorizou a transferência.[^arin-policy]

As Políticas de Transferência de Recursos da RIPE NCC, de outubro de 2023, não impõem uma demonstração geral de necessidades futuras para transferências comuns dentro da região. A seção 3.2 exige separadamente um plano para usar pelo menos 50% em cinco anos em transferências recebidas de regiões que exigem que a região receptora mantenha políticas baseadas em necessidade. Permanecem outras restrições de transferência; a ausência de um teste geral de necessidade não é ausência de regras.[^ripe-policy]

Essa variação não prova que toda restrição seja ilegal. Prova algo mais fundamental para o argumento técnico: um exame geral de necessidade não é inseparável da manutenção de um registry de transferências funcional.

Um teste de necessidade também pode viajar por condições de compatibilidade entre registries. Essa é uma condição ligada à cooperação institucional, não evidência de que a previsão do comprador faça parte da identidade técnica de um endereço.

A distinção importa aos operadores porque nossos planos de implantação não se tornam mais ou menos autênticos quando a origem de um bloco muda de registry.

O registro histórico já contém a objeção

Este argumento não começou com a presente nota.

Na APNIC 31, em 2011, Geoff Huston, falando explicitamente como indivíduo, alertou que barreiras artificiais à entrada no registry poderiam empurrar as transações para fora do registry e prejudicar sua precisão. Na mesma transcrição, Nigel Titley explicou que as condições baseadas em necessidade haviam sido mantidas na política anterior de transferência da RIPE para garantir sua aprovação: “Foi uma concessão.”[^apnic31]

Isso é evidência de uma escolha institucional contestada, não de uma exigência atemporal de engenharia.

Em setembro de 2017, a APNIC discutiu a prop-118, que propunha remover a avaliação de necessidade para transferências, sujeita a uma exceção inter-RIR. O resumo da Secretaria registrou argumentos sobre manutenção de registros, a distinção em relação à distribuição do conjunto livre e divulgação de informações empresariais sensíveis. Também registrou as preocupações opostas: especulação, acumulação, abuso e fraude. A proposta não chegou a consenso naquela reunião e acabou abandonada em fevereiro de 2019.[^prop118-history][^prop118-discussion]

O resumo também registrou a defesa de que apenas uma transferência havia sido recusada por falta de demonstração de necessidade nos doze meses anteriores.[^prop118-discussion]

Uma baixa contagem de recusas não mede o custo do processo. Não revela o tempo consumido por candidatos aprovados, compromissos reorganizados, candidaturas reduzidas ou transações nunca tentadas.

Nem uma preocupação com transferências fraudulentas responde à distinção entre autenticar a instrução de um vendedor e avaliar a previsão de demanda de um comprador. Um controle proposto deve ser testado contra a falha específica que afirma prevenir.

A questão histórica, portanto, não é se alguém percebeu o limite. O registro mostra que os participantes perceberam. A questão não resolvida é por que a revisão da demanda comercial permaneceu como condição para registrar transferências.

Um operador compra prontidão, não apenas utilização atual

A janela de previsão do registry e o horizonte de investimento de um operador não são a mesma coisa.

Considere um ISP regional que se prepara para atender a um novo cliente empresarial. O cliente quer evidência de que haverá capacidade antes de se comprometer com a migração. O ISP quer adquirir os recursos antes de prometer a entrega. Uma avaliação de necessidade que insista em evidência mais forte de demanda comprometida pode colocar o insumo depois do compromisso para o qual ele é necessário.

Isso não prova que toda candidatura encontre esse problema. Identifica um caminho de falha: exigir o negócio concluído como evidência para adquirir um insumo necessário para construí-lo.

A mesma lógica se aplica à capacidade de reserva, à expansão de rede em etapas e a aquisições feitas para evitar compras repetidas. Capacidade não utilizada hoje pode ter valor de opção amanhã. Seu custo de manutenção dá ao operador uma razão para não adquiri-la casualmente. Um limiar de utilização do registry não pode, por si só, determinar se essa opção vale seu preço.

A desvantagem comercial permanece com o operador. Se a previsão estiver errada, o operador fica com inventário excedente. Se estiver certa, mas a aquisição atrasar, o operador pode perder o cliente. O registry não assume nenhum dos lados dessa posição de investimento.

Esse é o ponto da Decisão Futura Localizada: essas escolhas comerciais devem permanecer fora das regras comuns de validação, e não ser devolvidas ao operador somente após aprovação central.[^doctrine]

Disposição para pagar não é teste completo de benefício social. É evidência de que uma parte identificada está pronta para comprometer capital. Uma alegação de acumulação também não é teste completo de dano. Quando houver fraude real, manipulação de mercado ou conduta anticompetitiva, os fatos e padrões jurídicos relevantes devem ser examinados. Comprar antes da implantação não é, por si só, prova de qualquer um deles.

Há também o lado do vendedor. Um operador que vende endereços excedentes pode converter capacidade ociosa em financiamento para fibra, trânsito ou equipamentos. Bloquear o comprador pode, portanto, atrasar simultaneamente as decisões de capital de dois negócios.

O vendedor também pode ser membro do registry. A instituição não pode estabelecer que protege membros simplesmente restringindo o que um membro pode comprar de outro.

A pré-aprovação não responde à questão da autoridade

A pré-aprovação antecipa uma avaliação. Não estabelece por que a avaliação pertence ali.

A APNIC oferece aos destinatários a opção de ter suas necessidades avaliadas antes de localizar um vendedor. Seu guia afirma que a aprovação dura vinte e quatro meses e que uma transferência dentro do tamanho aprovado não exige que o destinatário forneça novamente a justificativa.[^apnic-preapproval]

A ARIN igualmente oferece pré-aprovação baseada na necessidade projetada para vinte e quatro meses e diz que pedidos de transferência qualificados apresentados nesse período não estarão sujeitos a nova verificação da avaliação de necessidade.[^arin-preapproval]

Esses são compromissos úteis dentro do processo existente. Um operador deve preservá-los ao fazer acordos comerciais. Uma disputa posterior sobre reabrir uma questão já resolvida é diferente da objeção mais ampla à revisão obrigatória de necessidade.

Mas mesmo uma pré-aprovação perfeitamente respeitada deixa intocada a pergunta subjacente: por que o plano de aquisição do operador deveria exigir o assentimento comercial do guardião do registro?

Há também distinção entre prazo de resposta e prazo de conclusão. A página de pré-aprovação da ARIN promete respostas em dois dias úteis, incluindo ciclos posteriores de perguntas e respostas; isso não é promessa de concluir toda a avaliação em dois dias.[^arin-preapproval]

Um processo pode cumprir cada meta de resposta e ainda levar muito mais tempo para resolver. Se uma duração específica é justificada depende dos pedidos e das evidências reais. Um operador não pode avaliar o risco de execução apenas pela velocidade de resposta.

Permissão mais rápida não é o mesmo produto que liberdade de uma exigência de permissão desnecessária.

A filiação não torna o registry o principal do membro

Um membro de um RIR tem várias relações separadas: com clientes, fornecedores, investidores e o registry. Colapsá-las em “comunidade” obscurece quem assumiu qual compromisso e quem arca com qual perda.

Um funcionário técnico pode estar autorizado a manter registros no registry sem estar autorizado a delegar a estratégia de compras da empresa. O alcance de qualquer autoridade deve ser estabelecido a partir da nomeação ou do acordo efetivo. Participar de uma discussão não substitui essa investigação.

Da mesma forma, a filiação não significa que todo outro membro tenha direito de aprovar o investimento de um operador. Concorrentes comerciais podem compartilhar um sistema de referência técnica sem compartilhar um comitê de investimentos.

A fonte prática da alavanca do registry é a substituição. O operador pode obter a mesma atualização reconhecida de outro provedor preservando o recurso e sua continuidade? Ou deve abandonar a transação, substituir os recursos ou aceitar uma posição operacional diferente?

Comprar um ativo diferente não é o mesmo que substituir o administrador do ativo já contratado.

Essa distinção é central para o argumento de portabilidade da Nota 67: a portabilidade no nível do recurso diz respeito ao registro e à prova de controle, não apenas à mudança da filiação de uma empresa ou de seu endereço jurídico.[^portability]

Uma pequena instituição pode controlar uma dependência importante. O poder de mercado é avaliado por restrições competitivas e alternativas, não pelo número de funcionários. A Comissão Australiana de Concorrência e Consumo identifica expressamente barreiras à entrada e liberdade diante de restrições de clientes ou concorrentes como considerações relevantes.[^accc-market]

A capacidade de reter uma atualização estabelece alavanca prática. Ela não estabelece, por si só, um direito legal a toda condição imposta por meio dessa alavanca.

Exposição jurídica: conteste a conduta e a regra

O princípio da responsabilidade é direto: uma instituição que obstrui ilegalmente o comércio deve responder pela perda econômica recuperável que sua conduta causa. A legislação australiana de concorrência prevê expressamente uma via de indenização por perdas causadas por violações de suas disposições concorrenciais.[^cca-remedies]

Uma ação ainda precisa de causa de pedir, jurisdição, causalidade e prova. O argumento arquitetônico contra a aprovação baseada em necessidade não substitui esses elementos. Ele identifica o que deveria ser contestado; o direito determina o remédio disponível.

Há duas disputas diferentes. Uma diz respeito a conduta que se afasta de contrato ou compromisso aplicável. A outra diz respeito a uma restrição que pode ser ilícita por si mesma, mesmo quando os funcionários a aplicam exatamente como escrita.

Obrigações contratuais e confiança

O acordo de filiação da APNIC exige que ela forneça direitos e serviços de acordo com o anexo de filiação e outros documentos da APNIC. O acordo também escolhe a lei e os tribunais de Queensland, sujeito ao seu documento de resolução de disputas.[^apnic-agreement]

O arquivo jurídico do membro deve, portanto, identificar o acordo efetivamente assinado, os documentos incorporados e a aprovação específica. O registry exigiu algo não previsto nesses instrumentos? Reabriu uma avaliação que o compromisso aplicável havia resolvido? Deixou de cumprir uma obrigação que já se tornara devida?

Essas são questões de interpretação e execução contratual, não apenas de saber se um candidato permaneceu educado em um chamado de suporte.

Indenizações contratuais normalmente comparam a posição efetiva do autor com a posição que o cumprimento correto teria produzido, sujeitas aos limites aplicáveis, incluindo limitação por danos remotos e mitigação. Não ficam automaticamente limitadas ao preço do serviço administrativo.[^contract-damages]

Invocar um compromisso existente para mitigar a exposição não significa conceder que a aprovação baseada em necessidade seja justificada como arquitetura permanente. Operadores podem fazer cumprir as obrigações de hoje enquanto contestam o desenho que as tornou necessárias.

Poder de mercado e dano à concorrência

A seção 46 da Lei Australiana de Concorrência e Consumo de 2010 proíbe a conduta de uma corporação com poder substancial de mercado quando ela tem o propósito, efeito ou provável efeito de reduzir substancialmente a concorrência em um mercado abrangido pela seção.[^cca46]

A investigação deve identificar o mercado relevante e sua conexão com os serviços do registry. Deve examinar substitutos, barreiras à entrada e consequências competitivas da restrição. A mera inconveniência de um operador não prova violação da lei concorrencial. A ACCC deixa clara a distinção: ter poder de mercado não é ilegal por si só, e a recusa de contratar não é automaticamente proibida.[^accc-market]

Uma alegação séria perguntaria se as condições contestadas impedem operadores capazes de entrar ou expandir, excluem um modelo de oferta concorrente ou restringem a mobilidade de recursos de maneira que prejudique materialmente a concorrência. São hipóteses a testar por meio de transações, provas de clientes e análise de mercado — não conclusões estabelecidas por este ensaio.

A comparação relevante não é “nenhuma coordenação”. É coordenação com controle autenticado e registros precisos, mas sem a restrição comercial de necessidade contestada. Essa comparação testa se a limitação adicional contribui com algo necessário ou apenas restringe a participação.

Quando a infração legal e a perda são estabelecidas, a seção 82 permite ação de indenização. A seção 80 fornece mecanismo de liminar para infrações relevantes.[^cca-remedies] Um membro não precisa tratar uma discussão interna de política como o único lugar concebível para contestar uma restrição comercial.

A cláusula de exclusão é outra questão, não a resposta

O acordo da APNIC busca uma ampla exclusão de responsabilidade, na medida permitida pela lei e sujeita a exceções especificadas. Ao mesmo tempo, exige que os membros a indenizem por perdas resultantes de suas violações.[^apnic-agreement]

A redação estabelece a alocação de risco que a instituição busca. Sua exigibilidade e aplicação a uma reivindicação específica ainda precisam ser testadas.

Para contratos australianos padronizados de pequenas empresas elegíveis, o regime de cláusulas contratuais abusivas é particularmente relevante. O quadro posterior a novembro de 2023 inclui empresas com menos de 100 empregados ou faturamento anual inferior a A$ 10 milhões, sujeito aos requisitos do contrato e de início de vigência. Examina desequilíbrio significativo, necessidade de proteger interesses legítimos e prejuízo. Um tribunal considera o contrato como um todo; um termo desfavorável não é automaticamente inválido.[^accc-contracts]

Um operador deve examinar um suposto veto comercial junto com a alegada capacidade de alterar suas condições, a saída disponível e a limitação do remédio. O efeito combinado importa mais que qualquer cláusula lida isoladamente.

A defesa não pode terminar em “você assinou”. Da mesma forma, a alegação não pode terminar em “não tínhamos alternativa”. Ambos devem ser testados contra o acordo real e a lei aplicável.

Instituições técnicas privadas já enfrentaram responsabilidade

A proposição mais ampla de que conhecimento técnico ou status sem fins lucrativos retira a conduta comercial do escrutínio jurídico já foi testada em outros lugares.

Em American Society of Mechanical Engineers v. Hydrolevel Corp., 456 U.S. 556 (1982), a Suprema Corte dos Estados Unidos considerou a organização de normas sem fins lucrativos civilmente responsável, segundo a lei antitruste, pelas violações antitruste de seus agentes cometidas com autoridade aparente. Uma interpretação técnica fora usada contra um produto concorrente.[^hydrolevel]

Em Allied Tube & Conduit Corp. v. Indian Head, Inc., 486 U.S. 492 (1988), a Corte rejeitou a imunidade antitruste Noerr para a manipulação, por um fabricante, de um processo privado de normas. A influência da associação e a adoção de seu código por autoridades públicas não transformaram a conduta privada contestada em ação governamental protegida.[^allied-tube]

Nenhuma das duas decisões determina a validade de um teste de necessidade de um RIR. Elas estabelecem que mecanismos privados de normas não são um porto seguro jurídico geral. O caso de um operador deve provar a conduta relevante, não importar o resultado de uma disputa diferente.

A ausência de contestação bem-sucedida a uma prática específica de registry não pode ser tratada como decisão que a confirma. A não aplicação é uma circunstância, não uma imunidade.

A perda pertence a um arquivo de evidências

Uma demora do registry deve ser analisada pelo caminho crítico do operador.

Suponha que um operador tenha comprometido US$ 2 milhões em recursos emprestados que não podem ser devolvidos ou empregados durante uma retenção adicional de sessenta dias. A uma taxa de financiamento anual presumida de 10%, os juros simples nesse período são aproximadamente US$ 32.877. Esta é uma ilustração, não uma perda observada de transferência nem uma cotação de financiamento atual.

Uma reivindicação real estabeleceria se o dinheiro estava de fato imobilizado, que juros foram incorridos e se a conduta contestada causou o período adicional. Capital que permaneceu livremente disponível não pode ser tratado como imobilizado apenas para aumentar a reivindicação.

A mesma disciplina se aplica a custos de endereços substitutos, implementação reagendada e negócios perdidos com clientes. Receita perdida não é automaticamente lucro perdido. O preço de compra não é automaticamente uma perda se o comprador retém seu dinheiro. Custos evitados e mitigação bem-sucedida devem ser contabilizados.[^contract-damages]

O registro decisivo conecta quatro coisas: os requisitos e as evidências; a ação do registry e o motivo declarado; a transação que de outro modo teria prosseguido; e as consequências financeiras incrementais.

Preserve as versões das regras e da aprovação invocadas. Separe o tempo gasto para obter evidência autenticadora ausente do tempo gasto respondendo a perguntas de necessidade comercial. Estabeleça quando o vendedor, o financiamento e a implantação posterior estavam prontos. Registre obstáculos independentes com o mesmo cuidado que os criados pelo registry.

Para uma reivindicação concorrencial, acrescente evidência de efeitos além de um único balanço: se a escolha dos clientes, a entrada ou a expansão foram prejudicadas. Para uma reivindicação contratual, identifique a obrigação específica violada. As reivindicações podem se sobrepor nos fatos sem se tornarem juridicamente intercambiáveis.

Mais importante, não confunda uma aprovação final com ausência de perda. Uma despesa financeira já paga ou uma oportunidade comercial realmente perdida não desaparece quando um chamado é encerrado.

O montante deve ser provado. A instituição não deve ser presumida isenta de responder por ele.

Responsabilidade não compra o direito de governar

Há uma armadilha em parar na compensação.

Um registry poderia aceitar mais responsabilidade e manter o mesmo veto comercial desnecessário. Isso precificaria algumas consequências. Não corrigiria o problema da autoridade.

Minha posição não é que os RIRs possam aprovar nossos planos empresariais quando carregarem seguro suficiente. É que a aprovação do plano de negócios não pertence à função comum de coordenação. Responsabilidade diz respeito ao dano já causado; arquitetura diz respeito à remoção do mecanismo que pode causá-lo novamente.

Os três princípios continuam sendo as restrições de design. A Especificação Inicial Mínima limita regras comuns aos requisitos verificáveis de unicidade, controle, segurança e interoperabilidade. A Decisão Futura Localizada deixa investimento, momento da implantação e acordos comerciais fora dessas regras comuns. A Adoção Voluntária impede que preferências institucionais posteriores se tornem obrigatórias apenas pela publicação.[^doctrine]

O objetivo de longo prazo é um estado portável e verificável de forma independente — não um comitê substituto que administre o mesmo teste de necessidade. A validade ordinária não deveria exigir a opinião permanente de uma instituição sobre o plano comercial de um operador.

Esse objetivo traz obrigações de engenharia. Autenticação, históricos conflitantes, chaves comprometidas, replay, sucessão segura e limites de compatibilidade precisam ser resolvidos. A Nota 64 reconhece expressamente riscos de segurança e fragmentação; não promete que a descentralização elimine todo modo de falha.[^doctrine]

Durante a transição, os registries existentes podem continuar mantendo registros úteis e serviços de publicação. Essas funções devem permanecer separáveis da adjudicação comercial. A simples replicação de um banco de dados não é suficiente para a sucessão do RPKI: assinatura, certificados e continuidade das partes confiantes também exigem uma transição operacional. Essa distinção é desenvolvida na Nota 70.[^continuity]

O objetivo não é remover evidências. É remover a discricionariedade desnecessária do guardião do registro sobre o que as evidências podem descrever.

A conclusão do operador

Para um ISP, uma operadora de telecomunicações ou outro operador de rede, a questão não é saber se um departamento de aprovação baseado em necessidade pode tornar-se mais flexível. É saber se um fornecedor de coordenação deve ocupar o ponto de decisão.

Nós arcamos com o custo de aquisição, capacidade não utilizada, implantação e entrega ao cliente. O trabalho do registry não é substituir nossa previsão pela sua. Seu papel útil é tornar o controle legível e as transferências confiáveis sem tornar-se o principal comercial.

Base de necessidade não é prova de controle. Pré-aprovação não é a fonte do direito de um operador investir. Filiação não é delegação do negócio do membro ao seu guardião de registros.

Quando uma obstrução acionável causa perda econômica, a instituição responsável deve enfrentar a reivindicação nos termos do direito aplicável. Isso não legitima a obstrução depois que um preço lhe é atribuído.

Guarde as evidências. Preserve a unicidade e a continuidade. Remova o veto comercial.

Nossas redes precisam de registros confiáveis. Não precisam da permissão de um registry para ter um futuro.

Fontes e registro histórico

As fontes de política abaixo estabelecem requisitos publicados e debates registrados, não conclusões proferidas por decisão de que um registro específico agiu ilegalmente. As autoridades jurídicas identificam testes e remédios aplicáveis; a análise não relata decisão que invalide a avaliação de transferências baseada em necessidade dos RIRs. Os documentos foram revisados em 18 de setembro de 2026. As datas abaixo identificam o documento ou evento, sem presumir que uma página atual descreva toda transação anterior.

[^doctrine]: Lu Heng, [Nota 64: Especificação Inicial Mínima, Decisão Futura Localizada e Adoção Voluntária]

[Nota 65: Primazia do Código em Execução]

[Nota 72: A Declaração de Direitos da Coordenação da Unicidade] 1º de julho de 2026, especialmente o Artigo VI. Os princípios autorais foram retirados do *Heng.lu Notes Full Export* fornecido, exportado em 3 de julho de 2026; esses princípios são o quadro analítico, não decisões judiciais.

[^rfc7020]: R. Housley, J. Curran, G. Huston e D. Conrad, [RFC 7020: O Sistema de Registro de Números da Internet], agosto de 2013, especialmente a seção 2. Descreve gestão de recursos finitos, alocação hierárquica e registro; é uma descrição técnica histórica, não decisão sobre responsabilidade privada em transferências.

[^apnic-policy]: APNIC, [Políticas de Recursos Numéricos da Internet da APNIC], APNIC-127, versão 015, 20 de fevereiro de 2025, seções 11.1.3 e 11.2.3. Página marcada como ativa quando revisada.

[^arin-policy]: ARIN, [Manual de Políticas de Recursos Numéricos], seções 8.5.2–8.5.7. A página recuperada exibia “Versão 2025.1 – 3 de março de 2026”; ambos os elementos desse cabeçalho são preservados aqui sem reconciliação silenciosa. Elegibilidade mínima inicial, transferências maiores/adicionais e critérios alternativos são disposições separadas.

[^ripe-policy]: RIPE, [Políticas de Transferência de Recursos da RIPE](https://www.ripe.net/media/documents/ripe-807.pdf), outubro de 2023, seções 2 e 3.2. Nota de identificador arquivístico: a URL recuperada termina em `ripe-807.pdf`, enquanto a capa do PDF imprime “Document ID: ripe-806.” A política é identificada aqui por título, data, seções e URL de recuperação. Esta fonte foi verificada visualmente nas três páginas.

[^apnic31]: APNIC 31, Hong Kong, [transcrição das sessões 1 e 2 do Policy SIG](https://conference.apnic.net/31/31/policy/transcript.html), 2011, discussão dos requisitos de necessidade para transferências. Geoff Huston identificou explicitamente sua intervenção como contribuição individual. As palavras citadas de Nigel Titley dizem respeito ao compromisso da política anterior da RIPE, não a decisão jurídica nem a declaração de toda política posterior da RIPE.

[^prop118-history]: APNIC, [prop-118: Política sem necessidade na região APNIC](https://www.apnic.net/community/policy/proposals/prop-118/), histórico da proposta: discussão na APNIC 44 em 14 de setembro de 2017; abandono em 28 de fevereiro de 2019.

[^prop118-discussion]: Secretaria da APNIC, [Discussão comunitária da prop-118](https://www.apnic.net/community/policy/proposals/prop-118/discussion-118/), resumo da discussão da APNIC 44 e das contribuições na lista, setembro de 2017. Os pontos favoráveis e contrários listados são argumentos registrados. A declaração de uma recusa refere-se aos doze meses anteriores naquela discussão histórica; não é estatística atual nem medida do dano comercial total.

[^apnic-preapproval]: APNIC, [Guia de Transferência de IPv4](https://www.apnic.net/manage-ip/manage-resources/transfer-resources/transfer-of-unused-ip-and-as-numbers/transfer-guide/), disposições de “pré-aprovação de transferência” e expiração, revisado em 18 de setembro de 2026.

[^arin-preapproval]: ARIN, [Envio de um pedido de pré-aprovação de transferência](https://www.arin.net/resources/registry/transfers/preapproval/), avaliação de necessidade projetada, reverificação, prazos de resposta e duração da aprovação, revisado em 18 de setembro de 2026.

[^portability]: Lu Heng, [Nota 67: Quando a companhia de água diz que sua casa pertence a ela](https://heng.lu/when-the-water-company-says-your-house-belongs-to-it/), 4 de junho de 2026. Portabilidade no nível do recurso distinguida da migração de filiação no material de notas fornecido.

[^accc-market]: Comissão Australiana de Concorrência e Consumo, [Abuso de poder de mercado](https://www.accc.gov.au/business/competition-and-exemptions/misuse-of-market-power), revisado em 18 de setembro de 2026. Poder de mercado, restrições competitivas, recusa de contratar e restrições a insumos essenciais.

[^cca46]: Austrália, [Lei de Concorrência e Consumo de 2010, seção 46](https://www.legislation.gov.au/C2004A00109/2026-08-27/2026-08-27/text/original/epub/OEBPS/document_1/document_1.html), compilação datada de 27 de agosto de 2026. Os requisitos de conexão com o mercado e de redução substancial da concorrência devem ser estabelecidos para cada reivindicação.

[^cca-remedies]: Austrália, [Lei de Concorrência e Consumo de 2010, seções 80 e 82](https://www.legislation.gov.au/C2004A00109/2026-08-27/2026-08-27/text/original/epub/OEBPS/document_2/document_2.html), compilação datada de 27 de agosto de 2026. Liminares relevantes e ações privadas de indenização; o remédio depende das condições legais e dos fatos.

[^apnic-agreement]: APNIC, [Acordo de Filiação](https://www.apnic.net/about-apnic/corporate-documents/documents/membership/membership-agreement/), cláusulas 3.1, 3.3, 5.2 e 5.3, revisado em 18 de setembro de 2026. Este é o modelo publicado; o reclamante deve estabelecer qual acordo executado e quais documentos incorporados regem sua própria relação.

[^accc-contracts]: Comissão Australiana de Concorrência e Consumo, [Contratos](https://www.accc.gov.au/business/selling-products-and-services/contracts), cláusulas contratuais abusivas, cobertura de pequenas empresas e mudanças iniciadas em 9 de novembro de 2023. Regras de início, requisito de formulário padrão, exclusões legais, aplicação territorial e circunstâncias de cada contrato exigem consideração separada.

[^contract-damages]: Suprema Corte de Nova Gales do Sul, [artigo sobre a medida de indenização por violação contratual](https://supremecourt.nsw.gov.au/documents/Publications/Speeches/2025-speeches/20254CLQ3-5.pdf), Commercial Law Quarterly, março–maio de 2025, especialmente a discussão do princípio compensatório, do contrafactual de cumprimento, do afastamento, da mitigação e da prova da perda. É material explicativo hospedado judicialmente, não caso de RIR.

[^hydrolevel]: Suprema Corte dos Estados Unidos, [American Society of Mechanical Engineers, Inc. v. Hydrolevel Corp., 456 U.S. 556](https://supreme.justia.com/cases/federal/us/456/556/), 1982, especialmente pp. 565–576. Decisão principal reproduzida pela Justia. Trata da responsabilidade antitruste por agentes que atuam com autoridade aparente; não é decisão sobre um RIR.

[^allied-tube]: Suprema Corte dos Estados Unidos, [Allied Tube & Conduit Corp. v. Indian Head, Inc., 486 U.S. 492](https://supreme.justia.com/cases/federal/us/486/492/), 1988, especialmente pp. 499–511. Decisão principal reproduzida pela Justia. Trata dos limites da imunidade Noerr para a conduta privada de definição de normas contestada, não de regra geral que invalide padrões técnicos.

[^continuity]: Lu Heng, [Nota 70: A Falácia da Continuidade do Registry — Proteja o Livro-Caixa, Não o Guardião](https://heng.lu/the-registry-continuity-fallacy-protect-the-ledger-not-the-gatekeeper/), 24 de junho de 2026. Continuidade da função de registry, isolamento de disputas e sucessão de RPKI, a partir do material de notas fornecido.

---

Lu Heng (卢恒) · Note 74 · https://heng.lu/pt-br/need-base-pre-approval-rir-ipv4-transfer-operator-rights-liability/ · CC BY 4.0

Lu Heng (卢恒) propôs a teoria da internet descentralizada, um ponto de virada na história da internet.
