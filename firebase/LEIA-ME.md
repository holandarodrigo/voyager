# Firebase: ativar o Storage e publicar as regras

Projeto: **gramado-2026** (plano Blaze). Leva uns 5 minutos, pelo computador ou pelo celular.

## 1. Ativar o Storage
1. Abra https://console.firebase.google.com/project/gramado-2026/storage
2. Toque em **Começar** (Get started).
3. Escolha **modo de produção** e a localização sugerida (de preferência `southamerica-east1`, São Paulo).
4. Confirme que o bucket se chama `gramado-2026.firebasestorage.app` (é o que está no app).

## 2. Regras do Storage
Na aba **Regras** do Storage, apague tudo, cole o conteúdo de `storage.rules` e toque em **Publicar**.

## 3. Regras do Firestore
Em **Firestore Database → Regras**, compare com `firestore.rules`.
Se as regras atuais já liberam só os dois e-mails, não precisa mexer.
Se estiverem abertas (`allow read, write: if true` ou com data de expiração), cole `firestore.rules` e publique.

## Como saber se deu certo
No app, abra um card → **📎 Arquivos → Enviar arquivo** e mande um PDF. Se aparecer "Arquivo enviado", está pronto.
- "Storage não ativado no Firebase" → falta o passo 1.
- "Sem permissão no Storage" → falta o passo 2.

## Sobre o link dos arquivos
Cada arquivo abre por um link com chave secreta, guardado no documento da viagem, que só os participantes leem.
Quem tiver esse link consegue abrir o arquivo, então não encaminhe o link para fora da família.

---

# IA (Gemini) para preencher os cards

O app usa o **Firebase AI Logic** com a **Gemini Developer API**. Não há chave secreta no HTML: a proteção é o **App Check** (obrigatório para o AI Logic).

## 1. Ativar o Firebase AI Logic
1. Console do Firebase → **AI Logic** (menu Criação/Build) → **Começar**.
2. Escolha **Gemini Developer API** e confirme.

## 2. Criar a chave do reCAPTCHA Enterprise
1. Abra https://console.cloud.google.com/security/recaptcha?project=gramado-2026
2. **Criar chave** → tipo **Site** (Website).
3. Domínios: `holandarodrigo.github.io` (e `localhost`, se quiser testar no computador).
4. Copie o **ID da chave** (site key). Ela é pública; pode ir no HTML.

## 3. Registrar o app no App Check
1. Console do Firebase → **App Check** → aba **Apps** → o app web do guia.
2. Provedor **reCAPTCHA Enterprise** → cole o ID da chave → **Salvar**.
3. Aba **APIs**: deixe **Firebase AI Logic** em "Aplicada" (enforced).

Desde a v38 o app inteiro (login, Firestore, Storage e IA) manda o token do App Check. Para exigir o token também no banco e nos arquivos, siga a seção 7.

## 4. Colocar a chave no app
No `index.html`, em `GUIA_CONFIG.ai`, preencha `recaptchaSiteKey: "ID-DA-CHAVE"` (ou mande o ID para o Claude fazer).

## Como funciona o critério de fontes
- **Nível 1, oficial:** site ou perfil do próprio lugar, órgão público, bilheteria oficial, companhia/locadora/hotel.
- **Nível 2, plataformas:** Google Maps/perfil da empresa, Tripadvisor, Booking, Airbnb, Expedia/Hoteis.com, Decolar, TheFork, Sympla, Ingresso.com, Eventim, GetYourGuide, Civitatis, Viator.
- **Nível 3, imprensa e guias:** GZH, G1, Folha, Estadão, CNN Brasil, Melhores Destinos, Viagem e Turismo, Quatro Rodas, Viaje na Viagem, Lonely Planet, Fodor's, Time Out.
- **Nível 4:** blogs, fóruns e fontes que a pesquisa do Google não confirmou. Vêm desmarcados.
- Dentro do mesmo nível, vence a informação **mais recente**. Informação com mais de 12 meses vem desmarcada.
- Horário e dias de funcionamento vindos do Tripadvisor caem um nível (costumam estar desatualizados).
- Fontes boas divergindo → o campo **não é preenchido**, ganha aviso ❓ no card e vira pendência (resolver ✔ ou ignorar ⊘).
- Voucher e passagem têm prioridade sobre a web para o que está no documento.

## 5. Trocar o provedor da IA para o Agent Platform (antigo Vertex AI)
Use quando o Gemini Developer API acusar "prepayment credits are depleted" (créditos pré-pagos do AI Studio). O Agent Platform é cobrado na conta Blaze do Firebase, sem saldo pré-pago.
1. Console do Firebase (https://console.firebase.google.com/project/_/ailogic) → **AI Services > AI Logic** → aba **Settings** → provedor **Agent Platform Gemini API** (antigo Vertex AI) → ativar. Exige o plano Blaze (já ativo). Os dois provedores podem ficar ativos ao mesmo tempo.
   - Se o botão não aparecer, ative direto no Google Cloud (projeto `gramado-2026`, APIs e serviços → Biblioteca): **Agent Platform API** (`aiplatform.googleapis.com`) e **Firebase AI Logic API** (`firebasevertexai.googleapis.com`, que já está ativa).
2. Confira se o App Check continua aplicado só no AI Logic (seção 3).
3. No HTML, `GUIA_CONFIG.ai.provider` = `"agent"` (Agent Platform) ou `"developer"` (Gemini Developer API); `location` = `"global"`.
4. Se o modelo não existir na localização, a mensagem de erro traz o detalhe técnico; ajuste `model` ou `location`.
5. A pesquisa na web (Google Search) segue valendo; cumpra as regras de exibição das sugestões de pesquisa.

## 6. Arquivos sem internet e IA lendo arquivos guardados (CORS do Storage)

Para o app baixar os PDFs e as fotos do Storage (cópia sem internet e leitura pela IA), o bucket precisa aceitar pedidos do site do app.

1. Abra o Cloud Shell em https://console.cloud.google.com/?cloudshell=true com a conta dona do projeto `gramado-2026`.
2. Crie o arquivo com o conteúdo de `firebase/cors.json` deste repositório (ex.: `nano cors.json`, colar, salvar).
3. Rode: `gcloud storage buckets update gs://gramado-2026.firebasestorage.app --cors-file=cors.json`
4. Confira: `gcloud storage buckets describe gs://gramado-2026.firebasestorage.app --format="default(cors_config)"`

Sem isso, o botão "Guardar arquivos da viagem" avisa que falhou, e a IA tenta ler o arquivo pelo endereço `gs://` (funciona com o provedor Agent Platform).

## 7. Exigir o App Check no Firestore e no Storage (a partir da v38)

Faça **só depois** que os dois celulares (Rodrigo e Cynthia) estiverem na v38 ou mais nova (Mais › rodapé mostra a versão; feche e abra o app duas vezes).

1. Use o app normalmente por 1 ou 2 dias (abrir, editar um card, abrir um arquivo).
2. Console do Firebase → **App Check** → aba **APIs**.
3. Clique em **Cloud Firestore** e veja o gráfico: as solicitações devem estar quase 100% em **Verificadas**. Se houver muitas "Não verificadas" vindas de vocês, pare e avise o Claude.
4. Estando ok: **Aplicar** (Enforce) → confirmar. Repita para **Cloud Storage**.
5. Abra o app nos dois celulares e confira: roteiro carrega, edição salva, arquivo abre.
6. Se algo travar: na mesma tela, **Desaplicar** (Unenforce) volta ao normal em poucos minutos.

O que isso protege: alguém com a configuração pública do Firebase (que fica no HTML) não consegue ler nem gravar fora do app, mesmo tentando.

## 8. Acessos por viagem (a partir da v39): publicar as regras novas

Sem este passo os convidados não conseguem entrar (para vocês dois nada muda).

1. Console do Firebase → **Firestore Database** → aba **Regras** → apague tudo e cole o conteúdo de `firebase/firestore.rules` deste repositório → **Publicar**.
2. Console → **Storage** → aba **Regras** → cole `firebase/storage.rules` → **Publicar**.
   - Se aparecer um aviso pedindo permissão para o Storage consultar o Firestore, aceite (é o que deixa o convidado abrir os vouchers da viagem dele).
3. No app: Info › Viajantes › ✏️ na pessoa → e-mail da conta Google + Roteiro / Gastos / Editar → Salvar.
4. A pessoa abre https://holandarodrigo.github.io/voyager/ e entra com aquele e-mail. Ela só vê as viagens em que foi incluída.

O que é bloqueado de verdade pelo Firebase: quem entra, quais viagens vê, quem grava. O que é escondido só na tela: gastos (Não / Restrito / Total) e as despesas marcadas como restritas.
