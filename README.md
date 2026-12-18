# LNT · Treinamento e Eficácia (Hospital Amecor 2026/2027)

Sistema em **um único arquivo** (`index.html`), sem build e sem dependências externas.
Abra o arquivo no navegador ou publique-o em qualquer hospedagem estática.

## Como o processo funciona

Cada treinamento passa por cinco etapas, e o sistema sempre mostra em qual ele está:

1. **Planejar**: o gestor lança a necessidade (quem ministra, quem recebe, participantes, indicador de eficácia e prazo). **Quem ministra** e **quem recebe** são separados: a Qualidade ou a TI podem dar um treinamento para outro setor ou gerência. Quem recebe é uma gerência com **um ou mais setores marcados**, e a quantidade prevista é a soma do quadro desses setores, e passar do quadro **só gera aviso**, nunca bloqueia (nem no plano, nem na execução). O treinamento continua pertencendo à gerência que ministra.
2. **Validar**: o RH valida. Depois disso o gestor não edita nem exclui o plano.
3. **Executar**: registra-se quem realmente participou e se a lista de presença foi conferida.
4. **Avaliar reação**: nota de 0 a 10.
5. **Comprovar eficácia**: parecer com evidência (texto, link ou arquivo) dentro do prazo de 30, 60 ou 90 dias **após a execução**.

## Páginas

Cada página tem endereço próprio (`#/planejamento`, `#/eficacia`...), então dá para abri-la em outra aba do navegador (clique com o botão direito no item do menu).

| Página | Para quê |
|---|---|
| Início | Indicadores, funil das 5 etapas e lista do que precisa de atenção |
| Planejamento | Quatro cartões por tipo (NR, ONA, Comportamental, Técnico) que filtram a tabela, mais filtros. Clicar numa linha abre a página do treinamento (`#/treinamento/<id>`) com a linha do tempo |
| Nova LNT / Editar | Formulário em página inteira (`#/nova`, `#/editar/<id>`) |
| Registrar execução / Avaliar eficácia | Também em página inteira (`#/executar/<id>`, `#/avaliar/<id>`); o menu mantém Execução ou Eficácia ativo |
| Execução | Registro de participantes efetivos e presença, agrupado por situação |
| Eficácia | O que avaliar agora, prazos vencidos e avaliações concluídas |
| Painel | Adesão, horas, meses e prioridades por gerência |
| Estrutura | Quadro oficial de gerências e setores (base do cálculo de participantes) |
| Gestores | (RH) Cadastro de quem acessa: usuário, gerência e senha inicial; redefinir e remover |
| Bloco de notas | Todos os participantes (RH e gestores) anotam ideias, problemas e dúvidas sobre o protótipo. Cada pessoa edita e exclui só as próprias notas (o RH edita e exclui todas). As notas ficam no navegador; para compartilhar, use "Baixar notas (.txt)". Entram no backup |
| Configurações | Endereço do sistema, minha senha, exportação e backup |

## Identidade visual

Cores oficiais do Hospital Amecor: verde-escuro `#084638` (títulos, botões e faixa lateral), verde principal `#14A983` (barras e destaques), vermelho-escuro `#9F3131` e vermelho `#E7304C` (alertas). Fundo branco. O logo é o arquivo oficial (versão branca, para fundo escuro), usado sem alterações. Só essas cores são usadas. Para distinguir aviso de erro sem uma cor extra: o erro é preenchido em vermelho-escuro e o aviso só tem contorno.

## Acesso (login único, no modelo da Lista Mestra da Qualidade)

Ao abrir o sistema aparece só a tela de login, sem nenhum dado por trás. O perfil é escolhido **uma vez, ali**; dentro do sistema não existe botão para trocar de perfil (para mudar, use **Sair**).

- **RH**: só senha. No primeiro acesso o sistema pede para criar a senha (mínimo de 8 caracteres; não existe senha pré-definida).
- **Gestor da área**: usuário e senha. O RH cadastra o gestor em **Gestores** com uma senha inicial; no primeiro acesso o gestor é obrigado a trocar essa senha.
- Mensagem de erro única ("Credenciais inválidas."), sem revelar se o usuário existe.
- Bloqueio de 15 minutos após 5 tentativas erradas (controle em memória, zera ao recarregar a página).
- Sessão de 1 hora, guardada só na aba; ao expirar volta para o login.
- Senhas guardadas apenas como PBKDF2-SHA256 (310.000 iterações, sal individual). Nunca em texto aberto.

## Áreas por perfil

O RH é o dono do processo, então as duas áreas são diferentes:

| | RH | Gestor |
|---|---|---|
| Primeira tela | **Central do RH**: fila de validação, cobertura da LNT por gerência, pendências para cobrar | **Meu painel**: indicadores e pendências da própria gerência |
| Menu | Processo + **Gestão do RH** (Painel, Estrutura, Gestores, Configurações), em tema escuro | Só Meu painel, Meus treinamentos, Execução e Eficácia |
| Dados vistos | Todas as gerências | Só a própria gerência e treinamentos de "todas as gerências" |
| Validar LNT | Sim, individual ou em lote | Não |
| Páginas do RH por endereço | Acesso | Redirecionado ao Meu painel |

## Campos do plano

Tipo (NR, ONA, Comportamental ou Técnico), objetivo esperado (obrigatório), metodologia (8 opções) e modalidade (Presencial, Semipresencial ou EAD). Na execução, o gestor marca também **quais setores participaram**. O Painel mostra o consolidado por tipo e o CSV traz todos esses campos.

## Regras de negócio

- **Adesão** = participantes efetivos ÷ previstos, contando só turmas realizadas ou em andamento. O original dividia por todos os previstos, inclusive turmas ainda não realizadas, e subestimava o resultado.
- **Eficácia** só pode ser avaliada depois que a execução está como “Realizado”. O prazo conta a partir da data de realização.
- Parecer de eficácia exige evidência (texto, link ou arquivo).
- Treinamentos de “todas as gerências” aparecem em linha própria no painel, sem somar em cada gerência.
- Gestor identificado só cria treinamentos da própria gerência.

## Limitações de segurança (leia antes de usar com dados reais)

Este é um sistema sem servidor. Por isso:

- Contas, senhas (só o hash) e dados ficam **neste navegador**. Um gestor cadastrado pelo RH em um computador **não existe** em outro, e o que o gestor lança não aparece na tela do RH em outro computador. O login impede o uso acidental, mas **não é proteção forte**: quem controla o navegador consegue ler ou alterar o `localStorage`.
- O backup (Configurações) inclui as contas, com os hashes das senhas: guarde o arquivo com cuidado.
- Contas e dados compartilhados de verdade, com bloqueio por servidor como na Lista Mestra, exigem um backend (por exemplo Supabase).
- Os dados ficam no `localStorage` do navegador. **Faça backup** (Configurações > Baixar backup).
- Anexos são limitados a 400 KB. Para arquivos maiores, use o link da evidência.

## Sincronização com Firebase (opcional, não testada)

No início do `<script>` há a variável `FIREBASE_CONFIG`. Preenchendo-a com a configuração do seu projeto Firebase, os treinamentos passam a sincronizar pelo Firestore. Essa integração foi escrita mas **não foi testada contra um projeto real**. Se for usar, configure também as regras do Firestore: com regras abertas, qualquer pessoa com o endereço consegue ler e alterar os dados.
