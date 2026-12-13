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

## 9. Backup e recuperação do banco (a partir da v40)

Em 13/12/2026 o documento `trips/gramado-2026` foi apagado e o app recriou a viagem vazia por cima. Ela foi recuperada de um backup JSON de 11/12. Para não depender disso de novo:

### Ligar uma vez (Cloud Shell, projeto `gramado-2026`)
```bash
gcloud firestore databases update --database='(default)' --enable-pitr
gcloud firestore backups schedules create --database='(default)' --recurrence=daily --retention=8w
gcloud firestore backups schedules list --database='(default)'
```
- **PITR:** permite voltar a qualquer minuto dos últimos 7 dias.
- **Backup diário:** guardado por 8 semanas.

### No app (v40)
- **Cópia automática no aparelho:** a cada 10 minutos de uso, o app guarda a última versão boa da nuvem. Também guarda a do dia anterior. Nunca guarda uma versão vazia. Para restaurar, vá em **Mais › Conta e dados › Restaurar esta cópia**. Limpar os dados do site apaga essa cópia.
- **Viagem sumiu da nuvem:** o app não recria mais a viagem vazia. Ele mostra a tela **"Viagem não encontrada na nuvem"** com três opções: restaurar a cópia do aparelho, importar um backup JSON ou começar vazia, e começar vazia exige confirmação.
- **Nuvem chegou vazia** e o aparelho tem uma cópia com dados: aparece a mesma tela.
- **Importar backup:** o app mostra quantas atividades e itens vão entrar e pede confirmação. Arquivo vazio é recusado.
- **Atualização do app:** não apaga mais os arquivos guardados para usar sem internet.

### Recuperar pelo Google Cloud (se não houver cópia no aparelho nem JSON)
1. Clonar o banco num momento anterior ao problema. O horário vai em UTC, arredondado para o minuto:
   ```bash
   gcloud firestore databases clone --source-database='projects/gramado-2026/databases/(default)' --snapshot-time='2026-12-12T10:00:00Z' --destination-database='recupera'
   ```
   Para usar o backup diário em vez do PITR: `gcloud firestore backups list` e depois `gcloud firestore databases restore --source-backup=CAMINHO --destination-database='recupera'`.
2. Exportar a coleção `trips` do clone e importar de volta no banco principal. A importação sobrescreve os documentos com o mesmo nome:
   ```bash
   gcloud firestore export gs://gramado-2026.firebasestorage.app/_recupera --database='recupera' --collection-ids=trips
   gcloud firestore import gs://gramado-2026.firebasestorage.app/_recupera --database='(default)' --collection-ids=trips
   ```
3. Apagar o clone (`gcloud firestore databases delete --database='recupera'`) e a pasta `_recupera` do Storage.

⚠️ **Nunca apague documentos da coleção `trips` pelo Console.** Cada viagem é um documento inteiro, e `_index` é a lista de viagens. Se precisar remover uma viagem de teste, peça ao Claude ou confira duas vezes o nome do documento antes de apagar.

## 10. Leituras guardadas da IA (a partir da v49): publicar as regras de novo
O texto que a IA lê de cada arquivo fica em `trips/{viagem}/leituras/{arquivo}`. Sem a regra nova, o app não consegue guardar nem abrir as leituras: o botão "Texto" não aparece e o "Completar com IA" lê o arquivo de novo a cada uso.

1. Abra o console do Firebase, projeto `gramado-2026`, e vá em **Firestore Database > Regras**.
2. Apague o que está lá e cole todo o conteúdo de `firebase/firestore.rules` (versão v49).
3. Clique em **Publicar**.

Quem pode ler ou gravar uma leitura é o mesmo grupo que pode ler ou gravar a viagem. As leituras não entram no backup JSON da viagem, mas têm um botão próprio: **Mais > Exportar transcrições (JSON)**.
