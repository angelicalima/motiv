# Praça: o que muda junto ao publicar

Publicar a política nova (`privacy.html`, `privacy-en.html`, `privacy-es.html`) só no mesmo envio da praça.
A Apple e o Google recusam quando a política, os rótulos e o app não batem.

## 1. Antes de publicar a política

- Trocar a data no topo das 3 páginas: procurar `pub-date` (`[data da publicação]`, `[publication date]`, `[fecha de publicación]`).
- Resolver ou apagar todos os comentários `<!-- CONFERIR: ... -->` das 3 páginas (lista na seção 5).
- A versão 1.0 continua no ar ao mesmo tempo: a política já diz "a partir da 1.2" e "quem não entra na praça continua 100% local".

## 2. Apple: rótulos de privacidade (App Store Connect > Privacidade do app)

Tudo com finalidade **Funcionalidade do app**, **vinculado ao usuário: sim** (está preso ao id da conta da praça), **rastreamento: não**.

| Tipo de dado (Apple) | O que é no Motiv |
|---|---|
| Saúde e condicionamento > Condicionamento (Fitness) | passeou hoje, sequência, nível 0 a 4, metas de hoje, últimos 7 dias |
| Saúde e condicionamento > Saúde (Health) | passos de hoje e o valor da medida (passos, kcal ou metros), que vêm do HealthKit. CONFERIR se declara aqui também (o plano recomenda sim, com passos exatos) |
| Conteúdo do usuário > Outro conteúdo do usuário | nome do Mochi, cartas (frase pronta) e reações, denúncias |
| Identificadores > ID do usuário | id aleatório da praça e login anônimo do Firebase |
| Identificadores > ID do dispositivo | token de notificação (APNs). CONFERIR se a Apple pede declarar |
| Outros dados | amizades, pedidos, bloqueios, código de amigo. CONFERIR se cabe em "Outros dados" |

Junto:
- `Foco/PrivacyInfo.xcprivacy`: listar os mesmos tipos em `NSPrivacyCollectedDataTypes`. `NSPrivacyTracking` continua falso.
- Notas para a Revisão: o que vai, o que nunca vai, onde fica "Apagar meus dados da praça", como denunciar e bloquear.
- Questionário de idade: há conteúdo de usuário limitado (nome do Mochi, frases prontas) e interação entre usuários.

## 3. Google: formulário Data safety (Play Console)

- Coleta dados: **sim**. Criptografados em trânsito: **sim** (HTTPS). Pode pedir exclusão: **sim**.
- Coleta é **opcional** (só quem entra na praça). Finalidade: **Funcionalidade do app**.
- Compartilhado: **não** (o Google é prestador de serviço e os amigos veem por ação da própria pessoa). CONFERIR essa leitura na ajuda do Data safety.

| Categoria (Google) | O que é no Motiv |
|---|---|
| Saúde e condicionamento > Informações de condicionamento | passos, valor da medida (kcal ou metros), metas, nível, 7 dias, sequência, passeou hoje |
| Atividade no app > Outro conteúdo gerado pelo usuário | nome do Mochi, cartas e reações, denúncias |
| Atividade no app > Outras ações | amizades, pedidos, bloqueios |
| Informações pessoais > IDs do usuário | id aleatório da praça e login anônimo |
| IDs do dispositivo ou outros | token do FCM e o ID de instalação do Firebase (vem com o SDK `firebase-messaging`) |

Junto:
- **Health Connect**: atualizar a declaração no Play Console. Passos, calorias e distância vão aos amigos quando "Mostrar meu movimento aos amigos" está ligado. A política do Health Connect exige consentimento explícito para isso.
- **Link web de exclusão de conta**: o Google pede um link na web para pedir a exclusão da conta e dos dados, informado no Data safety. Hoje não existe. Criar uma página (ex.: `delete.html` com o e-mail e os passos) e pôr o link também na política.
- Questionário de conteúdo: conteúdo gerado pelo usuário (nome do Mochi), com denunciar e bloquear no app.

## 4. No app (antes de enviar)

- O cartão "O que seus amigos veem" (iPhone, `PracaWhatFriendsSeeCard`) diz "em nível, nunca os passos", mas com o movimento ligado o app envia os passos e a medida. Corrigir o texto.
- Tela de consentimento antes de entrar na praça: não existe no código (iPhone e Android). Hoje a conta nasce ao confirmar o nome do Mochi. As lojas e o Health Connect pedem consentimento claro.
- Inglês: o app diz "Park", mas o botão diz "Delete my plaza data".

## 5. O que ainda está CONFERIR

1. Número da versão do Android que traz a praça.
2. Tela de consentimento (não existe no código).
3. Região do Firestore no console (os documentos dizem São Paulo, `southamerica-east1`).
4. Nada vence sozinho no servidor: pedido pendente, conta parada, denúncia. O plano falava em 30 dias, 24 meses e 6 meses, mas isso não está no código.
5. "Apagar meus dados da praça" não apaga `recusas/{eu}/lista` nem `avisos/` (registros das notificações, com os ids aleatórios dos dois). Apagar no app ou no servidor, ou dizer na política que ficam.
6. Não existe "Sair da praça" sem apagar. Só "Apagar meus dados da praça".
7. Link web de exclusão de conta (Google).
8. Idade: a praça não pede idade no código. O plano sugeria só para 13+.
9. Cartas: no iPhone, `lettersEnabled` (e a porta da praça na Início, `showsOnHome`) estão ligados só em teste/TestFlight; na loja, desligados. No Android, as cartas ligam com `PRACA_BETA`, que hoje é `true` em todos os builds. Confirmar o que vai na versão da loja. Se as cartas não forem, tirar da política.
10. Regras do Firestore: confirmar que as publicadas no console são as de `motiv-ios/docs/praca/firestore.rules`.
11. Página do link de convite (`motiv-6b253.web.app/c/...`, Firebase Hosting): conferir se ela guarda alguma coisa.
