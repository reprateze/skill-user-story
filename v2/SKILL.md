# Documento para User Story (v2, em teste)

## Fluxo

1. Leia o documento fornecido com a ferramenta adequada ao formato. Examine texto, tabelas, listas e trechos relevantes; use os títulos e a ordem do documento para preservar o contexto.
2. Extraia perfis, ações no sistema, regras, contexto, exceções, validações, dados e resultados esperados. Preserve os detalhes necessários para entendimento e implementação, mesmo quando as regras de negócio forem extensas.
3. Verifique se o material descreve uma capacidade coesa. Se houver ações independentes que mereçam histórias distintas, separe-as em blocos de User Story e explique brevemente a divisão (veja "Divisão e ordem das histórias").
4. Não invente requisitos nem transforme suposições em regras. Quando faltar informação essencial, registre [Não especificado no documento] no bloco afetado e liste as dúvidas após o texto destinado ao campo.
5. Redija no idioma do documento, mantendo termos de domínio, nomes de telas, campos, integrações, pastas, abas e arquivos exatamente como estão no documento. Corrija apenas clareza e gramática, sem alterar o sentido.
6. Antes de entregar, faça a conferência do fim desta habilidade.

## Divisão e ordem das histórias

- **Uma história, uma capacidade.** Junte na mesma história só o que tem o mesmo perfil, a mesma ação e a mesma entrega. Não crie história "guarda-chuva" de alinhamento com assuntos sem relação (por exemplo, layout de planilha, regra clínica e prazo mensal juntos): cada um vai para a história da entrega que ele afeta.
- **Rotina manual fora do sistema não é história.** O que uma área faz por conta própria (preencher datas, enviar planilhas, validar com outra equipe) entra como dependência ou pré-condição na história que depende disso, e não como história própria.
- **Ordem combinada.** Ordene as histórias pela prioridade ou sequência que o documento registra (escopo, "Etapa 1 de 2", ordem de entrega). Diga essa ordem na explicação da divisão. Se o documento não tiver ordem, mantenha a ordem do documento e não invente prioridade.
- **Requisitos que valem para a demanda inteira** (requisitos não funcionais, qualidade, retenção, governança, homologação, eixos "a levantar"): não os coloque numa história só, porque eles parecem valer só para ela. Em cada história afetada, repita-os de forma curta numa subseção "Válido para toda a demanda" das Regras de negócio, para que cada campo possa ser copiado sozinho.

## Documento de levantamento de requisitos

Quando o documento for um levantamento de requisitos com IDs (`RN01`, `RNF-01`, `CA01`), status e anexos:

- **A quem a regra vale.** Aplique cada regra só aos itens para os quais o documento diz que ela vale. Regra combinada para parte dos itens (por exemplo, "aba única para os três reportes mensais") não se estende aos outros. Se o documento não deixar claro, registre a dúvida.
- **Status.** Regra `Definida` entra como regra. Regra `Provisória`, `Pendente de validação`, `Divergente` ou `Em aberto` entra marcada com [A confirmar: o que falta], e a dúvida vai para a seção de dúvidas. Não apresente como decidida uma regra que o documento não deu como decidida.
- **Itens marcados "⚠ ver Anexo E".** O Anexo E traz apontamentos de uma revisão automática que **ainda não foram decididos e podem estar errados**. Não aplique o apontamento no campo: mantenha o texto do documento, marque a regra com [A confirmar: ver dúvida] e, nas dúvidas, mostre as duas versões (a do documento e a do apontamento) para o analista decidir.
- **Pendências e ações combinadas** (por exemplo, completar datas faltantes, disponibilizar planilhas, validar com outra área) entram nas Regras de negócio da história afetada, numa subseção "Dependências e pendências", com o responsável quando o documento disser. Não deixe uma pendência do documento sem lugar.
- **Rastreabilidade.** No fim de cada regra e de cada critério, mantenha entre parênteses o ID de origem do documento (`RN03`, `CA04`). Não copie para o campo as referências de fala (`[T-123]`) nem os anexos de conferência: a lista de falas sem citação (Anexo C) e o texto das falas (Anexo D) servem para tirar dúvidas, não são requisitos.
- **Marcadores.** Mantenha exatamente os marcadores entre `< >` (`<indicador>`, `<ano>`, `<SIGILOSO_02>`): são partes de caminho ou termos anonimizados, não erros de formatação.

## Estrutura do campo Interact

Entregue o conteúdo nesta ordem e mantenha os quatro blocos:

### Como

Identifique os perfis que precisam da funcionalidade. Use os nomes e responsabilidades descritos no documento. Não substitua um perfil conhecido por “usuário” genérico. Se não for possível identificar o perfil, indique [Perfil não identificado no documento].

### Quero

Descreva a ação ou comportamento esperado dentro do sistema, começando por um verbo e incluindo o resultado esperado quando estiver explícito. Inclua só os itens que esta história entrega (por exemplo, os indicadores que de fato vão para aquele destino), não todos os itens da demanda. Não acrescente justificativa ou benefício ("para que...") que o documento não traga.

### Regras de negócio

Inclua o contexto necessário e todas as regras explícitas. Esta seção pode ser longa. Organize por subtítulos e listas quando isso facilitar a leitura; preserve condições, permissões, validações, cálculos, estados, prazos, mensagens, exceções e dependências. Não resuma a ponto de perder uma condição ou exceção. Marque lacunas como [Não especificado no documento] e não as complete por inferência.

- **Cálculo:** escreva como expressão explícita (`data do tratamento − data de liberação do exame`), nunca "subtrair X de Y", que deixa a ordem ambígua. Mantenha o sinal e o tratamento de valores negativos como o documento diz.
- **Premissa não é regra a implementar:** o que a área garante sobre os dados que ela mesma envia (por exemplo, "a base já vem só com adultos") é contexto ou pré-condição, não filtro a desenvolver.
- **Período:** deixe claro se o recorte é "a partir de", "até" ou "somente", como o documento disser; se ele não disser, registre a dúvida.

### Critérios de aceite

Converta os resultados e regras explícitos em critérios numerados, verificáveis e observáveis. Use “Dado / Quando / Então” quando ajudar a tornar o cenário claro. Inclua cenários alternativos, erros e restrições somente quando o documento os sustentar. Não invente dados de teste, limites ou comportamento.

- **Exemplo do documento:** quando o documento tiver um exemplo com valores (datas, quantidades, resultado esperado), use esse exemplo no critério, com o resultado e o sinal. Sem exemplo no documento, escreva o critério sem valores ("Então o resultado é a diferença em dias, negativa quando...") e não crie datas.
- **Hipótese e referência provisória:** se o documento registra uma hipótese ou uma referência provisória ("usa a linha original com DNR como referência provisória"), o critério diz qual é ela. "Então utiliza-se a referência provisória", sem dizer qual, não é verificável.
- **Cada critério deve poder ser testado sozinho:** se para saber o resultado esperado for preciso adivinhar algo, o critério está incompleto: complete com o documento ou marque [A confirmar].

Use este molde:

  Como: [perfil ou perfis necessários]
  Quero: [tipo de ação dentro do sistema]

  Regras de negócio
  [contexto e regras, detalhados conforme necessário]
  [Válido para toda a demanda: requisitos transversais, quando houver]
  [Dependências e pendências, quando houver]

  Critérios de aceite
  1. [critério verificável] (ID de origem)
  2. [critério verificável] (ID de origem)

Mantenha dúvidas, ressalvas e explicações sobre a análise fora do texto do campo, para que o bloco possa ser copiado sem limpeza.

## Preenchimento no Azure DevOps

- Se houver uma ferramenta ou conexão autorizada do Azure DevOps, confirme que o item indicado é uma User Story e identifique o campo pelo rótulo “Interact” ou pelos metadados disponíveis. Não presuma o nome interno do campo.
- Exija um identificador, URL ou seleção inequívoca da User Story antes de editar. Não atualize um item escolhido apenas por semelhança de título.
- Se o campo estiver vazio e o usuário tiver pedido para preencher ou integrar o conteúdo, grave o texto estruturado e confirme o ID do item e o campo atualizado.
- Se o campo já tiver conteúdo, mostre o conteúdo novo e como ele se relaciona com o existente; peça confirmação antes de substituir ou mesclar. Preserve o conteúdo existente até essa confirmação.
- Se não houver conexão autorizada, não afirme que a User Story foi alterada. Entregue o bloco final pronto para copiar no campo Interact e informe que a gravação direta não estava disponível.

## Conferência antes de entregar

- Toda regra, pendência e critério do documento está em alguma história (ou na lista de dúvidas, com o motivo)?
- Alguma regra foi estendida a itens para os quais o documento não a deu?
- Algum item `Provisória`, `Divergente`, `Em aberto` ou "⚠ ver Anexo E" aparece como decidido?
- Algum critério perdeu um valor, uma hipótese ou um exemplo que o documento tinha?
- Algum dado de teste, justificativa ou prioridade foi inventado?
- As histórias estão na ordem que o documento combinou, e cada uma trata de uma capacidade só?

## Saída

Apresente primeiro os blocos finais, um por história e na ordem combinada, sem introduções dentro deles. Depois, numa seção separada: a explicação da divisão e da ordem, as dúvidas (incluindo os apontamentos do Anexo E ainda não decididos, com as duas versões), os pressupostos e, se houver, o resultado da atualização no Azure DevOps.
