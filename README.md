# LNT · Treinamento e Eficácia (Hospital Amecor 2026/2027)

Sistema em **um único arquivo** (`index.html`), sem build e sem dependências externas.
Abra o arquivo no navegador ou publique-o em qualquer hospedagem estática.

## Como o processo funciona

Cada treinamento passa por cinco etapas, e o sistema sempre mostra em qual ele está:

1. **Planejar**: o gestor lança a necessidade (gerência, setor, participantes, indicador de eficácia e prazo).
2. **Validar**: o RH valida. Depois disso o gestor não edita nem exclui o plano.
3. **Executar**: registra-se quem realmente participou e se a lista de presença foi conferida.
4. **Avaliar reação**: nota de 0 a 10.
5. **Comprovar eficácia**: parecer com evidência (texto, link ou arquivo) dentro do prazo de 30, 60 ou 90 dias **após a execução**.

## Páginas

Cada página tem endereço próprio (`#/planejamento`, `#/eficacia`...), então dá para abri-la em outra aba do navegador (clique com o botão direito no item do menu).

| Página | Para quê |
|---|---|
| Início | Indicadores, funil das 5 etapas e lista do que precisa de atenção |
| Planejamento | Tabela da LNT, filtros e detalhe com a linha do tempo do treinamento |
| Execução | Registro de participantes efetivos e presença, agrupado por situação |
| Eficácia | O que avaliar agora, prazos vencidos e avaliações concluídas |
| Painel | Adesão, horas, meses e prioridades por gerência |
| Estrutura | Quadro oficial de gerências e setores (base do cálculo de participantes) |
| Configurações | Link para gestores, senha do RH, exportação e backup |

## Identidade visual

Cores oficiais do Hospital Amecor: verde-escuro `#084638` (títulos, botões e faixa lateral), verde principal `#14A983` (barras e destaques), vermelho-escuro `#9F3131` e vermelho `#E7304C` (alertas). Fundo branco. O logo é o arquivo oficial (versão branca, para fundo escuro), usado sem alterações. Só essas cores são usadas. Para distinguir aviso de erro sem uma cor extra: o erro é preenchido em vermelho-escuro e o aviso só tem contorno.

## Áreas por perfil

O RH é o dono do processo, então as duas áreas são diferentes:

| | RH | Gestor |
|---|---|---|
| Primeira tela | **Central do RH**: fila de validação, cobertura da LNT por gerência, pendências para cobrar | **Meu painel**: indicadores e pendências da própria gerência |
| Menu | Processo + **Gestão do RH** (Painel, Estrutura, Configurações), em tema escuro | Só Meu painel, Meus treinamentos, Execução e Eficácia |
| Dados vistos | Todas as gerências | Só a própria gerência e treinamentos de "todas as gerências" |
| Validar LNT | Sim, individual ou em lote | Não |
| Páginas do RH por endereço | Acesso | Redirecionado ao Meu painel |

## Regras de negócio

- **Adesão** = participantes efetivos ÷ previstos, contando só turmas realizadas ou em andamento. O original dividia por todos os previstos, inclusive turmas ainda não realizadas, e subestimava o resultado.
- **Eficácia** só pode ser avaliada depois que a execução está como “Realizado”. O prazo conta a partir da data de realização.
- Parecer de eficácia exige evidência (texto, link ou arquivo).
- Treinamentos de “todas as gerências” aparecem em linha própria no painel, sem somar em cada gerência.
- Gestor identificado só cria treinamentos da própria gerência.

## Limitações de segurança (leia antes de usar com dados reais)

Este é um sistema sem servidor. Por isso:

- A senha do RH fica salva **neste navegador**, como código irreversível (SHA-256). Ela impede o uso acidental, mas **não é uma proteção forte**: quem tem acesso ao computador e conhece o navegador consegue alterar os dados.
- Os dados ficam no `localStorage` do navegador. **Faça backup** (Configurações > Baixar backup).
- Anexos são limitados a 400 KB. Para arquivos maiores, use o link da evidência.
- Para vários usuários com permissões reais, o caminho correto é um backend com login (por exemplo Supabase com regras por perfil).

## Sincronização com Firebase (opcional, não testada)

No início do `<script>` há a variável `FIREBASE_CONFIG`. Preenchendo-a com a configuração do seu projeto Firebase, os treinamentos passam a sincronizar pelo Firestore. Essa integração foi escrita mas **não foi testada contra um projeto real**. Se for usar, configure também as regras do Firestore: com regras abertas, qualquer pessoa com o endereço consegue ler e alterar os dados.
