# Documento para User Story

## Fluxo

1. Leia o documento fornecido com a ferramenta adequada ao formato. Examine texto, tabelas, listas e trechos relevantes; use os títulos e a ordem do documento para preservar o contexto.
2. Extraia perfis, ações no sistema, regras, contexto, exceções, validações, dados e resultados esperados. Preserve os detalhes necessários para entendimento e implementação, mesmo quando as regras de negócio forem extensas.
3. Verifique se o material descreve uma capacidade coesa. Se houver ações independentes que mereçam histórias distintas, separe-as em blocos de User Story e explique brevemente a divisão.
4. Não invente requisitos nem transforme suposições em regras. Quando faltar informação essencial, registre [Não especificado no documento] no bloco afetado e liste as dúvidas após o texto destinado ao campo.
5. Redija no idioma do documento, mantendo termos de domínio, nomes de telas, campos e integrações. Corrija apenas clareza e gramática, sem alterar o sentido.

## Estrutura do campo Interact

Entregue o conteúdo nesta ordem e mantenha os quatro blocos:

### Como

Identifique os perfis que precisam da funcionalidade. Use os nomes e responsabilidades descritos no documento. Não substitua um perfil conhecido por “usuário” genérico. Se não for possível identificar o perfil, indique [Perfil não identificado no documento].

### Quero

Descreva a ação ou comportamento esperado dentro do sistema, começando por um verbo e incluindo o resultado esperado quando estiver explícito.

### Regras de negócio

Inclua o contexto necessário e todas as regras explícitas. Esta seção pode ser longa. Organize por subtítulos e listas quando isso facilitar a leitura; preserve condições, permissões, validações, cálculos, estados, prazos, mensagens, exceções e dependências. Não resuma a ponto de perder uma condição ou exceção. Marque lacunas como [Não especificado no documento] e não as complete por inferência.

### Critérios de aceite

Converta os resultados e regras explícitos em critérios numerados, verificáveis e observáveis. Use “Dado / Quando / Então” quando ajudar a tornar o cenário claro. Inclua cenários alternativos, erros e restrições somente quando o documento os sustentar. Não invente dados de teste, limites ou comportamento.

Use este molde:

  Como: [perfil ou perfis necessários]
  Quero: [tipo de ação dentro do sistema]

  Regras de negócio
  [contexto e regras, detalhados conforme necessário]

  Critérios de aceite
  1. [critério verificável]
  2. [critério verificável]

Mantenha dúvidas, ressalvas e explicações sobre a análise fora do texto do campo, para que o bloco possa ser copiado sem limpeza.

## Preenchimento no Azure DevOps

- Se houver uma ferramenta ou conexão autorizada do Azure DevOps, confirme que o item indicado é uma User Story e identifique o campo pelo rótulo “Interact” ou pelos metadados disponíveis. Não presuma o nome interno do campo.
- Exija um identificador, URL ou seleção inequívoca da User Story antes de editar. Não atualize um item escolhido apenas por semelhança de título.
- Se o campo estiver vazio e o usuário tiver pedido para preencher ou integrar o conteúdo, grave o texto estruturado e confirme o ID do item e o campo atualizado.
- Se o campo já tiver conteúdo, mostre o conteúdo novo e como ele se relaciona com o existente; peça confirmação antes de substituir ou mesclar. Preserve o conteúdo existente até essa confirmação.
- Se não houver conexão autorizada, não afirme que a User Story foi alterada. Entregue o bloco final pronto para copiar no campo Interact e informe que a gravação direta não estava disponível.

## Saída

Apresente primeiro o bloco final, sem introduções dentro dele. Depois, se necessário, apresente dúvidas, pressupostos ou o resultado da atualização no Azure DevOps em uma seção separada.
