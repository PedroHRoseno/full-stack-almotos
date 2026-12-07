# AI Changelog — AL Motos

Memória contínua do agente (ADR-005). Entradas em ordem inversa (mais recente primeiro).

## 2026-12-07 — Troca de moto consignada e moto sem placa com código interno

- **Arquivos modificados:**
  - Backend: `alembic/versions/020_consigned_exchange_internal_code.py` (novo), `src/almotos_backend/{models/commerce,models/vehicle,models/enums,schemas/commerce,schemas/vehicle,schemas/finance,schemas/receivable}.py`, `services/{exchanges,vehicles,sales,purchases,reports,partners,receivables}.py`, `services/fiscal/nfe_payload.py`, `tests/test_consigned_exchange.py` (novo), `tests/{test_vehicles_update,test_nfe_payload}.py`.
  - Painel: `src/components/forms/{form-troca,form-veiculo,form-compra}.tsx`, `src/app/trocas/page.tsx`, `src/lib/{vehicle-ref,api}.ts`, `src/lib/validations/schemas.ts`, `src/types/index.ts`, telas que mostram placa (vendas, compras, contatos, relatórios, receber, motos, documentos).
  - Mobile: `app/operacoes/troca.tsx`, `app/veiculo/novo.tsx`, `app/veiculo/[ref]/index.tsx`, `app/(tabs)/estoque.tsx`, `src/contracts/{vehicle-ref,types}.ts`, `src/components/{vehicle-card,pickers/index}.tsx`, `src/lib/pdf.ts` (sai no próximo APK).
  - `almotos-ai`: `src/internal/system-knowledge.ts`. Docs: `SISTEMA_ALMOTOS_ATUAL.md` (6.5, 6.5.1, 6.6).
- **Por que:**
  - **Troca de consignada:** a troca ignorava que a moto de saída era de terceiro: não registrava repasse nem lucro, e a moto do cliente sempre virava da loja. Agora segue a venda de consignada: repasse total (combinado + parte do lucro, se houver), lucro da loja = preço − repasse e destino da moto que entra (loja ou dono, consignada). Só a parte em dinheiro vira saída `CONSIGNMENT_PAYOUT` ligada à troca. Exemplo: CB a R$ 15 mil, repasse combinado R$ 13 mil + 50% do lucro = R$ 14 mil, Factor avaliada em R$ 9 mil fica com o dono → R$ 5 mil em dinheiro ao dono, R$ 1 mil de lucro da loja.
  - **Moto sem placa:** só elétrica parecia poder ficar sem placa, e a moto aparecia como "Sem placa" em todo lugar (CRF cadastrada como elétrica). Agora é um seletor no cadastro, o SoR gera `internal_code` (SP-0001) e o código substitui a placa nas telas e na busca. Na NF-e, RENAVAM deixa de ser obrigatório sem placa.
  - **Correção junto:** o painel quebrava ao ler a resposta vazia do `POST /exchanges` (201 sem corpo via proxy): a troca era salva, mas a tela mostrava erro.
  - **Moto do cliente na troca (painel):** a troca só deixava escolher motos já cadastradas (e só as 100 primeiras), e cadastrar por outra aba exigia custo base. Agora o campo "Veículo de entrada" busca no servidor e tem um botão + que abre o cadastro em modo troca (`FormVeiculo tradeIn`): sem custo base nem propriedade, origem `TRADE_IN`, custo 0 até a troca gravar a avaliação. A moto cadastrada já vem selecionada. A lista de saída usa `/vehicles/available` (até 200).
- **Validação:** `pytest` 296 passando (6 novos); painel `tsc`/`eslint` limpos; mobile `tsc` limpo, `jest` 22 passando. Testado no painel com QA local: troca da CB consignada com 50% do lucro e Factor ficando com o dono gravou repasse R$ 14 mil, R$ 5 mil em dinheiro e lucro R$ 1 mil; o seletor "Moto sem placa" mostra o código. A migração 020 não rodou num Postgres (o QA usa SQLite com `create_all`). O app não foi aberto num aparelho.

## 2026-12-07 — Consultor Yuki: dúvidas do sistema e dúvidas gerais

- **Arquivos modificados:**
  - `almotos-ai`: `src/internal/system-prompt.ts`, `src/internal/system-knowledge.ts` (novo, manual do sistema), `evals/{copiloto.jsonl,run-evals.ts}` (categoria `general`, 5 casos).
  - Painel: `src/components/copilot/yuki-intro.tsx`, `src/lib/copilot.ts`, `src/app/guia/page.tsx`. Mobile: `src/components/copilot/intro.tsx`, `src/copilot/types.ts` (sai no próximo APK).
- **Por que:** o Yuki é interno (painel e app), então não precisa recusar tudo que não for número da loja. Agora ele explica como usar o sistema (manual embutido no prompt, tirado do `SISTEMA_ALMOTOS_ATUAL.md` e do `/guia`) e responde assuntos gerais: documentação de moto, financiamento, mecânica, anúncios e atendimento. A regra "todo número vem de ferramenta" vale só para números da loja; lei, taxa e prazo vêm com aviso de orientação geral. Continua sem alterar dados, sem PII e sem detalhes de infraestrutura. Ao mudar uma tela ou regra, atualize também o `system-knowledge.ts`.
- **Validação:** `almotos-ai` `tsc` limpo e `vitest` 31 passando; painel `tsc`/`eslint` limpos; mobile `tsc` limpo e `jest` 22 passando. A avaliação com modelo real (`npm run eval`) não rodou: precisa do QA e da chave da OpenAI.

## 2026-12-04 — App mobile 0.3.0: Consultor Yuki, login salvo, atualização automática e nova ficha da moto

- **Arquivos modificados:**
  - Backend: `alembic/versions/019_device_sessions.py`, `src/almotos_backend/{models/device_session,services/device_sessions,services/mobile_release,routers/mobile,routers/assistant_chat}.py` (novos), `routers/auth.py`, `schemas/auth.py`, `security/middleware.py`, `services/users.py`, `config.py`, `main.py`, `routers/__init__.py`, `models/__init__.py`, `tests/{test_device_sessions,test_mobile_release,test_assistant_chat_proxy}.py`.
  - Mobile: `app/(tabs)/yuki.tsx`, `app/yuki/conversas.tsx`, `src/copilot/*`, `src/components/copilot/*`, `src/components/update-prompt.tsx`, `src/lib/updates.ts`, `assets/consultor-yuki.webp` (novos); `app/veiculo/[ref]/index.tsx`, `app/(tabs)/{_layout,mais}.tsx`, `app/_layout.tsx`, `src/auth/AuthContext.tsx`, `src/lib/{api,auth-storage,query}.ts`, `src/contracts/types.ts`, `app.json` (0.3.0, versionCode 4, `REQUEST_INSTALL_PACKAGES`), `package.json` (`expo-intent-launcher`), `.github/workflows/release-apk.yml`, `__tests__/{auth-refresh,copilot,updates}.test.ts`.
  - Painel: o Copiloto virou "Consultor Yuki" (foto, nome no menu, cabeçalho da aba com o que ele faz). `almotos-ai`: o prompt se apresenta como Consultor Yuki.
  - Governança: `docs/ai/CLAUDE.md` (ADR-006 com o caminho do app), `SISTEMA_ALMOTOS_ATUAL.md`.
- **Por que:**
  - **Login salvo:** no pátio, cair o login a cada 24 h atrapalha. O login com `device` devolve um refresh token sem expiração (só o SHA-256 vai para `device_sessions`); `POST /api/auth/refresh` devolve um JWT novo com o papel atual. O JWT continua curto, então o RBAC e a troca de papel seguem valendo. Sair da conta (`/api/auth/logout`), trocar a senha (própria ou pelo admin) ou apagar o usuário revoga as sessões. Sem rede, o app não desloga. Logins de versões antigas precisam entrar uma vez de novo.
  - **Atualização automática:** o repo do app é privado, então o SoR lê a última Release (`MOBILE_RELEASES_TOKEN`, só leitura) e devolve um link temporário do APK. O app checa ao abrir e ao voltar (no máximo a cada 6 h), baixa e abre o instalador. O `release-apk.yml` falha se a tag não for igual à versão do `app.json`, para o app não pedir atualização em loop.
  - **Yuki no app:** o app não guarda segredo, então conversa por `POST /assistant/chat` do SoR, que repassa ao `almotos-ai` com a `INTERNAL_API_KEY` e o JWT do usuário e devolve o stream como veio. O app lê o stream com `expo/fetch` e um decodificador UTF-8 próprio, desenha o Markdown (tabelas roláveis, placas abrem a ficha) e tem conversas salvas, confirmação de placa paga e feedback. FINANCE não vê a aba.
  - **Ficha da moto:** galeria em página inteira com contador, título pelo modelo (não "Sem placa"), selos de placa/ano/km/cor/vitrine, card de preço com FIPE, custo total, margem e campanha (o "de" só aparece riscado quando comprovado, como no painel), ações em grupos e atalho "Perguntar ao Yuki".
- **Validação:** `pytest` 290 passando (13 novos), migração 019 com upgrade/downgrade. Mobile: `tsc` limpo, `eslint` sem erros, `jest` 22 passando. O app não foi aberto num aparelho antes do APK 0.3.0.

## 2026-12-04 — Copiloto: chat interno de IA no painel (ADR-006)

- **Arquivos modificados:**
  - Governança: `docs/ai/CLAUDE.md` (ADR-006), `docs/PLANO_COPILOTO.md`, `SISTEMA_ALMOTOS_ATUAL.md`, `.github/workflows/ci-cd.yml` (`npm test` no job do `almotos-ai`).
  - Backend: `alembic/versions/018_assistant.py`, `src/almotos_backend/{models/assistant,models/__init__,schemas/assistant,services/assistant,services/assistant_insights,routers/assistant,routers/__init__,main,config}.py`, `tests/{test_assistant,test_assistant_insights}.py`.
  - `almotos-ai`: `src/internal/{runtime,model,mock-model,system-prompt,sor-client,sanitize,dates}.ts`, `src/internal/tools/{index,handlers,schemas}.ts`, `src/index.ts`, `src/config.ts`, `test/*`, `evals/{copiloto.jsonl,run-evals.ts}`, `package.json` (`@ai-sdk/anthropic`, `vitest`), `.env.example`, `README.md`.
  - Painel: `src/app/copiloto/page.tsx`, `src/app/api/copiloto/chat/route.ts`, `src/components/copilot/{conversation-list,message,markdown}.tsx`, `src/lib/{copilot,api,roles}.ts`, `src/components/layout/app-sidebar.tsx`, `src/app/guia/page.tsx`, `package.json` (`ai`, `react-markdown`, `remark-gfm`), `.env.example`.
- **Por que:**
  - **Objetivo:** o dono e os atendentes perguntam em português ("quais motos priorizar?", "preço de uma Fan 2014?", "onde tenho espaço para desconto?") e recebem os números do sistema, com as conversas salvas.
  - **Arquitetura:** o painel chama o BFF `/api/copiloto/chat`, que repassa ao `almotos-ai` (`POST /v1/internal/chat`) com a `INTERNAL_API_KEY` e o JWT do usuário. Cada tool chama o SoR com esse JWT, então o RBAC existente vale (FINANCE recebe 403). As tools internas ficam em `src/internal/` e não entram no MCP; um teste garante o isolamento.
  - **Cálculo no SoR:** `GET /assistant/insights/stock` reaproveita o relatório de precificação e soma placa, campanha ativa, `priorityScore` (0-100, pesos 40 dias parada / 25 acima da FIPE / 20 capital parado / 15 pouca procura) e `discountRoom` = preço de hoje − max(custo × (1 + `ASSISTANT_MIN_MARGIN_PCT`, padrão 8%), piso da campanha). `GET /assistant/insights/sales-history` resume vendas e trocas de um modelo. O modelo só explica esses números.
  - **Conversas:** migração `018_assistant` cria `assistant_conversations` e `assistant_messages` (resumo das tools, modelo, tokens, feedback). CRUD em `/assistant/conversations` sempre do usuário do JWT; conversa de outro usuário responde 404. Apagar é soft delete. `GET /assistant/usage/today` soma os tokens do dia da loja (UTC-3) para o limite diário (`COPILOT_DAILY_TOKENS`).
  - **Placa paga:** a tool `consultarPlaca` só chama `POST /plates/lookup` se o painel mandar `confirmedPlate` igual à placa, o que só acontece no clique do botão de confirmação. Antes, `buscarMotoDaLoja` procura no cadastro (grátis).
  - **Privacidade:** toda resposta do SoR passa por um sanitizador (remove chaves de documento, telefone, e-mail, endereço, dono, parceiro, chassi, Renavam e mascara CPF/CNPJ/telefone/e-mail em textos).
  - **Modelo:** `COPILOT_PROVIDER` (`openai`, `anthropic` ou `mock`) e `COPILOT_MODEL`, separados do modelo da pré-venda. O `mock` responde por palavras-chave para testar a tela no QA sem chave. A escolha do modelo real fica para `npm run eval` (30 casos: ferramenta, números com fonte, ambiguidade, segurança e "sem dado").
  - **Liberação:** `NEXT_PUBLIC_COPILOT_ENABLED` (`admin` na primeira semana, depois `true`). FINANCE nunca vê.
- **Validação:** `pytest` 277 passando (19 novos). `vitest` 31 passando no `almotos-ai`; `tsc` limpo. Painel: `tsc`, `lint` (só avisos antigos) e `next build` ok. Migração 018 testada com upgrade/downgrade/upgrade num SQLite carimbado em 017.

## 2026-12-04 — Campanhas: tema visual de Natal no seletor

- **Arquivos modificados:** `almotos-backend/src/almotos_backend/{models,schemas}/promotion.py`, `almotos-backend/tests/test_promotions.py`, `almotos-front/src/app/campanhas/page.tsx`, `almotos-front/src/types/index.ts`, `almotos-catalog/src/lib/campaign.ts`, `almotos-catalog/src/components/{campaign-banner,promo-price,vehicle-card,snowflake}.tsx` (`snowflake` novo), `almotos-catalog/src/app/globals.css`.
- **Por que:** a loja vai rodar a campanha de Natal (kit em `system-design-almotos/campanhas/natal/`) e precisa escolhê-la no painel como fez com a Black November. O backend aceita o tema `NATAL` (sem migração, a coluna é texto). O painel ganha a opção "Natal (vermelho com neve e branco)". No catálogo, o tema traz a faixa do topo no vermelho da marca com a textura de neve, o floco de 6 braços e uma linha branca. O selo das motos fica vermelho com neve, contorno branco e floco, e os cards em promoção ganham aro vermelho e branco. O brilho do topo leva uma neve sutil. Sem dourado e sem verde natalino, como manda o kit. Se o rótulo já tem "Natal", o título não repete a palavra.
- **Validação:** 6 testes de campanha do backend passando (1 caso novo com `NATAL`). `tsc` limpo no painel e no catálogo, e `eslint` limpo no catálogo. Faixa, selo e cards conferidos no catálogo QA com uma campanha de teste. O seletor do painel não foi aberto no navegador porque a tela exige login.

## 2026-12-04 — WhatsApp: lista de motos sai com a foto da primeira

- **Arquivos modificados:** `almotos-ai/src/chat/{runtime,system-prompt}.ts`, `almotos-ai-bot/app/services/chatwoot_chat_service.py`, `almotos-ai-bot/tests/test_reply_delivery.py` (novo).
- **Por que:** a foto chama mais atenção que o link. O `searchInventory` já traz a capa (`imageUrl`) de cada moto, então o `almotos-ai` anexa a capa da moto cujo `catalogUrl` aparece primeiro na resposta, sem outra chamada de tool nem decisão do modelo. Só vale no WhatsApp e quando a resposta não trouxe outras fotos (`getVehiclePhotos` continua para quando o cliente pede mais fotos). O bot já mandava o texto como legenda da primeira foto. Como a legenda do WhatsApp vai até 1024 caracteres, texto maior agora sai antes, sozinho, e a foto vai sem legenda.
- **Validação:** `tsc` limpo, 14 testes do bot passando (2 novos para a legenda). Sem teste numa conversa real.

## 2026-12-04 — IA: template de motos no WhatsApp mais curto e com pergunta no fim

- **Arquivos modificados:** `almotos-ai/src/chat/system-prompt.ts`.
- **Por que:** no teste real, o nome da moto saiu em itálico e o separador `---` apareceu literal. O Chatwoot trata `*texto*` como itálico do Markdown e converte para `_texto_` no WhatsApp, então o negrito passa a ser `**texto**`. Separadores ficam proibidos. O template ganha 🏍️ no nome, `✨` sem "Detalhe:" e `🔗 Ver fotos:`. Com 2 ou mais motos, uma frase diz o que diferencia cada uma, só com dados do JSON. A lista termina com uma pergunta que avança a venda, em vez de "estou à disposição". Um cumprimento solto recebe uma apresentação da AL Motos. Fotos continuam só a pedido do cliente (regra de certeza absoluta do modelo).
- **Validação:** `tsc` limpo. O negrito com `**` depende da conversão do Chatwoot e precisa ser conferido numa conversa real.

## 2026-12-04 — Bot: espera o áudio chegar no S3 antes de desistir

- **Arquivos modificados:** `almotos-ai-bot/app/services/chatwoot_client.py`, `almotos-ai-bot/tests/test_audio_transcription.py`.
- **Por que:** no primeiro teste real, o Chatwoot disparou o webhook antes de terminar de subir o áudio no S3. O download recebeu 404 e o bot passou a conversa para o vendedor, embora o arquivo existisse segundos depois. Agora `download_media` tenta de novo em 403/404 (S3 sem o objeto ainda), com esperas de 1, 2, 3 e 4 s (~10 s no total). Outros erros falham na hora, como antes. Cada tentativa refaz o pedido ao Chatwoot e recebe um redirect novo.
- **Validação:** 3 testes novos (404→403→200 baixa, 404 contínuo desiste após 4 tentativas, 500 não repete). 12 testes do bot passando.

## 2026-12-04 — Bot: responde mensagens de voz (transcrição de áudio)

- **Arquivos modificados:**
  - IA: `almotos-ai/src/chat/transcribe.ts` (novo), `almotos-ai/src/{index,config}.ts`, `almotos-ai/src/chat/system-prompt.ts`, `almotos-ai/{README.md,.env.example}`.
  - Bot: `almotos-ai-bot/app/models/chatwoot.py`, `almotos-ai-bot/app/routes/chatwoot.py`, `almotos-ai-bot/app/services/{chatwoot_chat_service,chatwoot_client,almotos_ai_client}.py`, `almotos-ai-bot/app/config.py`, `almotos-ai-bot/tests/test_audio_transcription.py` (novo), `almotos-ai-bot/{requirements-dev.txt,RAILWAY.md,.env.example}`.
  - Raiz: `SISTEMA_ALMOTOS_ATUAL.md`, `docs/ai/CHANGELOG.md`.
- **Por que:** áudio sem legenda era descartado e o cliente ficava sem resposta até um vendedor abrir o Chatwoot. A Cloud API da Meta não manda a transcrição do WhatsApp (ela só existe no app de quem recebe), então a transcrição é nossa.
  - **Fluxo:** o bot baixa o áudio do Chatwoot (só do host do Chatwoot, porque o webhook não é assinado) e chama `POST /v1/transcribe` no `almotos-ai`, que é o único com a chave da OpenAI. A rota exige `INTERNAL_API_KEY`, porque gasta crédito. Modelo `gpt-4o-mini-transcribe` em português, com os nomes das motos do estoque como dica de vocabulário. O texto entra no buffer como `[áudio transcrito] ...` (com a legenda, se houver) e segue o fluxo normal. A transcrição fica em nota privada para o vendedor.
  - **Falha:** download, transcrição vazia, erro da OpenAI ou áudio acima de 2 MB → o bot avisa o cliente que um vendedor vai ouvir, passa a conversa para humano e deixa o motivo em nota privada.
  - **Prompt:** regra no canal WhatsApp para tratar `[áudio transcrito]` como fala do cliente, sem comentar a transcrição, e pedir para repetir por escrito se estiver ininteligível.
  - **Custo:** cerca de US$ 0,003 por minuto de áudio (estimativa, não conferida na tabela da OpenAI).
  - **Validação:** 9 testes novos do bot (pytest, com Chatwoot e IA falsos) passando. `tsc` limpo no `almotos-ai`. A rota testada localmente: 401 sem chave ou com chave errada, 415 formato, 413 tamanho, 400 vazio, e a chamada chega na OpenAI (401 com chave falsa). Sem teste ponta a ponta com áudio real (precisa da chave de produção).

## 2026-12-04 — Catálogo: fontes no repositório (build do CI quebrava no next/font/google)

- **Arquivos modificados:**
  - Catálogo: `almotos-catalog/src/app/layout.tsx`, `almotos-catalog/src/app/fonts/{dm-sans-latin,syne-latin}.woff2`.
  - Raiz: `docs/ai/CHANGELOG.md`.
- **Por que:** o `vercel build` no GitHub Actions falhou com `TypeError: Cannot read properties of null (reading '1')` no loader do `next/font/google`. O Next 14.2 baixa as fontes do Google no build e espera URL terminada em `.woff2`; às vezes o Google responde ao runner com URL sem extensão. Agora DM Sans e Syne (subset latin, variáveis, mesmos pesos) ficam versionadas e carregam por `next/font/local`, sem rede no build. Build de produção local ok (20 páginas).

## 2026-12-04 — Catálogo: busca tolerante, topo do estoque compacto e card com a foto em cima

- **Arquivos modificados:**
  - Catálogo: `almotos-catalog/src/lib/{search,vehicle}.ts`, `almotos-catalog/src/components/{search-box,catalog-page,catalog-hero,brand-filter,vehicle-card,vehicle-card-skeleton,promo-price}.tsx`, `almotos-catalog/src/components/landing/{hero-section,landing-page,landing-search}.tsx`, `almotos-catalog/src/app/page.tsx`.
  - Raiz: `docs/ai/CHANGELOG.md`.
- **Por que:**
  - **Busca:** procurava a frase inteira como um trecho de "marca modelo ano", então "bros 2025" não achava a Bros 2025 (o modelo é "NXR 160 BROS FLEX") e qualquer erro de digitação zerava o resultado. Agora a busca (`lib/search.ts`) é por palavra, aceita erro de digitação (mesma primeira letra, nunca em números), apelidos (bros↔nxr, titan/fan↔cg, lander, crosser…) e ano aproximado, e filtra na hora. Na home, sugestões com foto e preço enquanto digita.
  - **Sem resultado:** em vez de beco sem saída, "Não temos X agora" com botão "Me avise quando chegar" (WhatsApp com a busca) e motos parecidas (PCX → scooters). Atalhos: 0 km, Abaixo da FIPE, Em promoção, Até R$ 10/20 mil.
  - **Topo do estoque:** o título ocupava a primeira tela; virou uma faixa curta, com busca e filtros fixos sob o cabeçalho.
  - **Fotos:** o card era retrato (4:5) com texto sobre a metade de baixo da foto, e as fotos de moto cortavam. Agora foto 4:3 em cima e informações embaixo; foto em pé ou muito larga aparece inteira sobre uma cópia desfocada.
  - **Marcas:** "NEW E BIKE" e "NEW E-BIKE" viravam dois filtros; agora são agrupadas ignorando espaço e hífen. O cadastro ainda tem as duas grafias.
  - **Fora do escopo:** ponto de foco por foto escolhido no painel (precisa de backend e painel).
  - **Validação:** `tsc` e eslint limpos. Conferido no navegador com uma cópia local das 11 motos públicas do site, em desktop e celular.

## 2026-11-25 — Catálogo: cartão em até 21x (era 18x)

- **Arquivos modificados:**
  - Catálogo: `almotos-catalog/src/app/motos/[slug]/page.tsx`, `almotos-catalog/src/components/site-footer.tsx`.
  - Raiz: `SISTEMA_ALMOTOS_ATUAL.md`, `docs/ai/CHANGELOG.md`.
- **Por que:** a página da moto e o rodapé do catálogo diziam "cartão em até 18x", enquanto o prompt do `almotos-ai`, o Design System e as legendas da campanha usam 21x (condição vigente confirmada pela loja). Só texto informativo; nada calcula parcela.

## 2026-11-23 — Painel: tabela de Motos na largura toda em telas grandes

- **Arquivos modificados:**
  - Front: `almotos-front/src/components/layout/main-content.tsx`.
  - Raiz: `docs/ai/CHANGELOG.md`.
- **Por que:** o conteúdo do painel tinha `max-w-[1400px]`, e a tabela de `/motos` ganhava rolagem lateral mesmo com espaço sobrando na tela. Agora só `/motos` fica sem o limite (`max-w-none`); as outras páginas seguem com 1400px. Validado no navegador a 2000px de largura: a tabela coube sem rolagem lateral.

## 2026-11-23 — Campanhas promocionais (Saldão/Black November), "de/por" com 30 dias e controle do selo FIPE

- **Arquivos modificados:**
  - Backend: `almotos-backend/alembic/versions/017_promotions.py`, `almotos-backend/src/almotos_backend/{models/promotion,models/vehicle,models/__init__,schemas/promotion,schemas/vehicle,services/promotions,services/vehicles,routers/campaigns,routers/vehicles,routers/public_vehicles,routers/__init__,main}.py`, `almotos-backend/tests/{test_promotions,test_http_contract}.py`.
  - IA: `almotos-ai/src/{contracts/public-vehicle,inventory/kotlin-client,tools/search-inventory,chat/system-prompt,index}.ts`.
  - Catálogo: `almotos-catalog/src/{app/layout,app/globals.css,app/motos/[slug]/page,components/vehicle-card,components/landing/recent-arrivals,components/promo-price,components/campaign-banner,lib/campaign,lib/catalog,lib/api,lib/types}`.
  - Painel: `almotos-front/src/{app/api/proxy/[...path]/route,app/campanhas/page,app/motos/[placa]/page,components/vehicle/vehicle-promotion-card,components/forms/form-veiculo,components/layout/app-sidebar,lib/api,lib/roles,types/index}`.
  - Raiz: `SISTEMA_ALMOTOS_ATUAL.md`, `docs/ai/CHANGELOG.md`, `.claude/launch.json` (QA local).
- **Por que:**
  - **Problema:** promoção era feita trocando o `suggested_price` e pondo uma tag pública. O preço normal se perdia, nada voltava sozinho no fim e o "de/por" não tinha como ser comprovado. O selo "abaixo da FIPE" aparecia com FIPE de meses atrás.
  - **Modelo:** `campaigns` (prazo em dias da loja, UTC-3, e tema visual), `vehicle_promotions` (preço promocional digitado no painel, preço normal do momento, "de" e piso interno) e `vehicle_price_history` (cada mudança de preço, com usuário). Na migração, o preço atual de cada moto entra datado de agora, porque não havia registro de quando foi definido.
  - **"De/por":** só sai com o preço anterior valendo há 30+ dias antes do início da promoção. Pode vir do histórico (`HISTORY`) ou ser declarado por uma pessoa com confirmação explícita (`DECLARED`, com o usuário gravado).
  - **Vitrine:** durante a campanha, `suggestedPrice` público é o preço promocional (IA, link do WhatsApp e filtros de preço passam a usar o preço certo sem mudança de contrato) e as motos da campanha vêm primeiro. No fim (prazo ou encerramento manual), tudo volta ao preço normal sem ação manual. Piso, custo e preço normal nunca saem na API pública (ADR-002).
  - **Selo FIPE:** `fipe_updated_at` muda quando o valor muda ou quando o painel avisa que conferiu (`fipeRefreshed`). Sem data ou com mais de 35 dias, a API pública não manda `fipeValue` e o selo some. `fipe_badge_hidden` esconde o selo numa moto. As motos existentes começam sem data, então o selo some até a FIPE ser conferida no painel.
  - **Catálogo:** faixa da campanha no topo, selo e preço "de/por" ou "Preço Saldão" com "à vista · até dd/mm" nos cards e na página da moto, e "Ofertas do Saldão" na home. O tema BLACK_NOVEMBER usa dourado e carbono do kit da campanha. Não há página separada.
  - **IA (regra 3):** o orquestrador só repassa o bloco `promotion` validado por zod. O prompt proíbe calcular desconto e só permite "de/por" quando `previousPrice` vier preenchido.
  - **Painel:** tela `/campanhas` (bloqueada para FINANCE) e seção Promoção na ficha da moto, com a margem no preço da campanha só para o dono decidir.
  - **Proxy do painel (`api/proxy/[...path]/route.ts`):** requisição sem corpo (DELETE) ia com `Uint8Array(0)` e o fetch do Node falhava com 502 "fetch failed", inclusive no "excluir custo". Agora o corpo vazio não é enviado.
  - **Fora do escopo:** o feed da Meta (`/api/catalog/meta-feed.csv`) continua com o preço normal.
  - **Validação:** pytest do backend 259 ok / 2 pulados (6 novos). `tsc` limpo na IA, no catálogo e no painel; eslint sem erro novo. Teste ponta a ponta local em QA (SQLite): catálogo com faixa, selos, "de/por" e ordem conferidos no navegador.

## 2026-11-23 — Aba Motos: filtros agrupados, busca por ano e coluna "vs FIPE"

- **Arquivos modificados:**
  - Backend: `almotos-backend/src/almotos_backend/services/vehicles.py`, `almotos-backend/tests/{test_domain,test_local_sqlite}.py`.
  - Front: `almotos-front/src/app/motos/page.tsx`.
  - Raiz: `docs/ai/CHANGELOG.md`.
- **Por que:**
  - **Filtros:** os 9 chips soltos viraram 3 grupos segmentados e rotulados (Estoque, Catálogo, Origem). A ordenação ganhou rótulo e um botão "Limpar filtros" quando há filtro ativo. O seletor de itens por página do topo saiu, porque o rodapé já tem um.
  - **Busca por ano:** em `_name_search_filter`, um termo de 4 dígitos entre 1950 e 2100 também casa com `manufacture_year` ou `model_year`. Os termos continuam somando (AND), então "Pop 2025" traz só as Pop desse ano. O texto segue valendo para placas antigas. O catálogo público usa o mesmo filtro e também passa a aceitar o ano.
  - **FIPE:** a badge (abaixo/acima/na FIPE) saiu de baixo do preço e virou a coluna "vs FIPE", com o valor da FIPE embaixo.
  - **Validação:** pytest do backend 253 ok / 2 pulados; `tsc` e eslint do front ok. A tela não foi conferida no navegador.

## 2026-11-23 — Menos memória no Railway: Chatwoot desligado e boot do backend enxuto

- **Arquivos modificados:**
  - Backend: `almotos-backend/{Dockerfile,railway.json}`.
  - Raiz: `docs/ai/CHANGELOG.md`.
- **Por que:**
  - **Diagnóstico:** o recibo de 23/10 a 23/11 teve $16,78 só de memória (~1,6 GB contínuos). Nas métricas de 7 dias, o Chatwoot ocupava ~1,1 GB: worker 632 MB, web 418 MB, Postgres 70 MB e Redis 11 MB.
  - **Chatwoot:** o dono desligou os 4 serviços, porque a caixa omnichannel não está em uso. Sem o Chatwoot, o `almotos-ai-bot` fica ocioso, mas continua no ar. Os volumes foram mantidos.
  - **Backend:** o `startCommand` e o `CMD` chamam `/app/.venv/bin/{alembic,uvicorn}` direto e sobem o uvicorn com `exec`. Antes, `sh`, `uv run` e o uvicorn ficavam residentes; agora fica só o uvicorn. `MALLOC_ARENA_MAX=2` limita a fragmentação do glibc. O `alembic upgrade head` continua no boot.
  - **Estimativa:** o uso deve ficar perto dos $5 do Hobby (antes, $17,48).
  - **Validação:** o build não foi testado localmente (Docker parado); o primeiro deploy no Railway valida.

## 2026-11-23 — Relatório de precificação para o saldão (`GET /reports/sale-pricing`)

- **Arquivos modificados:**
  - Backend: `almotos-backend/src/almotos_backend/{schemas/pricing,services/sale_pricing,routers/reports}.py`, `almotos-backend/tests/test_sale_pricing.py`.
  - Raiz: `SISTEMA_ALMOTOS_ATUAL.md`, `docs/ai/CHANGELOG.md`, `scripts/saldao-novembro/.gitignore`.
- **Por que:**
  - **Objetivo:** decidir onde dar desconto no saldão do fim de novembro com dados reais: margem, distância da FIPE, tempo parado e procura.
  - **Estoque (`stock`):** cada moto `AVAILABLE` com `costBasis`, `margin`, `marginPct`, `priceVsFipePct`, `daysInStock`, `soldSameModel`, `avgDaysToSellSameModel` e `waitingListInterests`. Para a moto própria, `costBasis` = `base_cost` + `vehicle_costs` não apagados. Para a consignada, é `agreed_payout` + custos extras, porque a margem da loja é o que sobra depois do repasse.
  - **Entrada no estoque:** a compra ou troca ativa mais recente; sem nenhuma das duas, o `created_at`.
  - **Saídas (`sold`):** vendas e trocas ativas no período (troca = `vehicle_saida_id` a `sale_price_loja`), com `daysToSell`. O lucro vem do `store_profit` da venda; quando não existe (troca), é preço − `costBasis`. `currentSuggestedPrice` é o preço de hoje: o banco não guarda histórico de preço.
  - **Procura (`interests`):** `vehicle_interests` dos últimos 180 dias, agrupada por marca/modelo/status, só com contagens. Uma moto casa com um interesse pendente quando a marca é igual e um modelo contém o outro.
  - **Privacidade:** o relatório não traz placa, chassi, Renavam, parceiros nem telefones (há teste para isso).
  - **RBAC:** fica no router `/reports`, logo exige ADMIN/USER (`require_ops`); FINANCE recebe 403.
  - **Desvio:** um script de linha de comando para ler o banco direto foi descartado; a leitura é só pelo endpoint, com login feito pelo dono.
  - **Validação:** `pytest` 251 ok (3 novos sobre o banco de QA em SQLite).

## 2026-11-13 — Contas a Receber (crediário / promissórias) com baixa no caixa, carnê e nota promissória

- **Arquivos modificados:**
  - Backend:
    - Migração: `almotos-backend/alembic/versions/016_receivables.py`.
    - Modelos e enums: `almotos-backend/src/almotos_backend/models/{receivable,enums,__init__}.py`.
    - Contrato: `almotos-backend/src/almotos_backend/{schemas/receivable,services/receivables,routers/receivables,routers/__init__,main}.py`.
    - Caixa: `almotos-backend/src/almotos_backend/services/store_transactions.py` (nova categoria).
    - Testes: `almotos-backend/tests/{test_receivables,test_domain}.py`.
  - Front:
    - Nova tela: `almotos-front/src/app/receber/page.tsx`, `almotos-front/src/components/receivables/new-receivable-dialog.tsx`, `almotos-front/src/lib/receivables.ts`.
    - Documentos: `almotos-front/src/components/documents/{PromissoryNotePdf,PaymentBookletPdf,document-preview,documentos-workspace,types}.tsx`, `almotos-front/src/lib/documents.ts`.
    - Demais: `almotos-front/src/{types/index.ts,lib/api.ts,lib/roles.ts,components/layout/app-sidebar.tsx,app/fluxo-caixa/page.tsx}`.
  - Raiz: `SISTEMA_ALMOTOS_ATUAL.md`, `docs/ai/CHANGELOG.md`.
- **Por que:**
  - **Pai/filho:** `receivable_accounts` é o acordo (1 promissória ou 1 carnê); `receivable_installments` são as parcelas, com `ON DELETE CASCADE`. O `POST /receivables` divide o total em centavos (a sobra do arredondamento vai para a última parcela) e soma 1 mês por parcela a partir do 1º vencimento (dia 31 cai no último dia do mês curto). Também aceita a lista de parcelas pronta, e aí o total é a soma delas.
  - **Sem conta bancária:** a baixa cria uma ENTRY em `store_transactions` com a nova categoria `RECEBIMENTO_CREDIARIO` e a descrição "Recebimento Parc. X/Y - Cliente (Descrição)". Assim o Fluxo de Caixa e os relatórios veem o dinheiro no dia em que entrou. A categoria é automática: o caixa manual não edita nem cancela esse lançamento, só o estorno da parcela. A conta vira SETTLED quando todas as parcelas estão pagas e volta a ACTIVE no estorno.
  - **`store_transaction_id` é BIGINT, não UUID:** `store_transactions.id` é BIGINT. A FK é `ON DELETE SET NULL`.
  - **Cancelar (DELETE) não apaga:** a conta vira CANCELLED e só as parcelas pendentes são canceladas. As pagas continuam no caixa. Estornar uma parcela de conta cancelada a cancela, em vez de voltar a cobrá-la.
  - **Listagem:** cada linha é uma conta, com parcelas, cliente, moto e os campos calculados (`paidInstallmentsCount`, `remainingAmount`, `nextDueDate`, `hasOverdue`, `maxDaysOverdue`). Filtros OPEN/OVERDUE/DUE_SOON (7 dias)/SETTLED em SQL; busca por nome, CPF/CNPJ, placa, modelo e descrição. Os 4 KPIs do topo vêm de `GET /receivables/summary`, que calcula sobre todas as contas e não só sobre a página.
  - **RBAC:** `/receivables` exige ADMIN/USER (`require_ops`), como o caixa; `/receber` está bloqueada para FINANCE.
  - **Documentos:** "Nota promissória" (1 folha A4, com cláusula de confissão de dívida, dados do credor e do emitente, moto de referência e assinaturas do emitente, do credor e de 2 testemunhas) e "Carnê de pagamento" (4 lâminas por A4, canhoto da loja à esquerda e recibo do cliente à direita, separados por linha de corte). `?receivableId=` carrega cliente, moto e as parcelas exatas da conta. Sem conta, o carnê divide o total com a mesma regra do backend. O tipo de documento virou cards no topo da página.
  - **Desvios do pedido:** a sidebar não tem grupos, então "Contas a Receber" ficou logo abaixo de "Fluxo de Caixa". A categoria se chama `RECEBIMENTO_CREDIARIO` (não `SERVICOS`). O `almotos-mobile` ainda não tem rótulo para ela e mostra o código.
  - **Validação:** `016_receivables` foi testada com upgrade, downgrade e upgrade num SQLite no schema 015 e gerou SQL limpo para Postgres (`--sql`). Do zero, o Alembic não roda em SQLite (a baseline espera o schema legado do Postgres). `pytest` 248 ok; `tsc --noEmit` limpo.

## 2026-11-12 — Consulta Veículo (placa + FIPE), OCR de placa e redesign do `almotos-mobile` v0.2.0

- **Arquivos modificados:**
  - Backend: `almotos-backend/src/almotos_backend/{services/fipe.py,services/simples_api.py,routers/fipe.py,routers/plates.py,schemas/plates.py,schemas/vehicle.py}`, `almotos-backend/tests/{test_fipe,test_simples_api,test_http_contract}.py`.
  - Front: `almotos-front/src/{types/index.ts,lib/api.ts,app/consulta-placa/page.tsx}`, `almotos-front/src/components/plates/{plate-lookup-card,plate-lookup-button}.tsx`.
  - Mobile:
    - Telas: `almotos-mobile/app/{_layout.tsx,(tabs)/{_layout,index,estoque,operacoes,mais}.tsx,veiculo/[ref]/{index,fotos,custos,vitrine}.tsx}`.
    - Componentes novos: `almotos-mobile/src/components/{ui/kit,consulta/{shared,plate-mode,fipe-mode},vehicle-card,vehicle-picker-sheet}.tsx`.
    - Alterados: `almotos-mobile/src/{components/ui/index.tsx,components/plates/index.tsx,theme/{tokens.ts,index.tsx},lib/api.ts,contracts/types.ts}`.
    - Projeto: `almotos-mobile/{app.json,package.json,package-lock.json,assets/{icon,adaptive-icon,splash-icon}.png}`.
  - Raiz: `SISTEMA_ALMOTOS_ATUAL.md`, `docs/ai/CHANGELOG.md`.
- **Por que:**
  - **FIPE da placa de carro:** a ponte placa → FIPE só consultava a tabela `motos`, então um Civic (KIU-1437, `AUTOMOVEL`) nunca casava. O `vehicle_type` do Detran agora escolhe a tabela (`kind_from_detran`: AUTOMOVEL/CAMIONETA → `carros`, MOTOCICLETA/MOTONETA/CICLOMOTOR → `motos`, CAMINHAO/ONIBUS → `caminhoes`; desconhecido continua `motos`). As rotas `/fipe/*` aceitam `tipo` (padrão `motos`, sem quebrar clientes antigos). A marca casa com nomes compostos da FIPE de carros ("VW - VolksWagen", "GM - Chevrolet") e sem acento.
  - **Match mais certeiro:** `suggest_models` ordena os candidatos por semelhança (palavra inteira vale mais que pedaço, para "EX" não empatar com "EXL"; cilindrada e combustível desempatam) e, quando sabe o ano-modelo, põe na frente quem tem aquele ano na FIPE. `auto_select` continua só para casos sem ambiguidade; o novo `selected` é o melhor palpite.
  - **Preço e outros anos na mesma resposta:** `PlateLookupResponse.fipe` ganhou `vehicle_kind`, `selected`, `model_year`, `price` (valor do ano-modelo da placa, com código FIPE e mês de referência) e `years` (valor de cada ano do modelo, buscados em paralelo e com cache). Novo `GET /fipe/precos` devolve a mesma lista numa chamada, que o app usa na Consulta FIPE e quando a pessoa troca o modelo. O valor continua vindo só da Brasil API.
  - **OCR de placa:** `POST /plates/ocr` (ADMIN/USER) manda a foto em base64 para `POST /v1/ocr/plate` da Simples API com `include_vehicle_info=false` (R$ 0,05). Com confiança de pelo menos 0,90 segue pelo `lookup_plate` normal, o que reaproveita o cache de 24 h por placa e não paga duas vezes a mesma consulta; abaixo disso devolve `OCR_LOW_CONFIDENCE` com a placa lida para a pessoa conferir, em vez de gastar R$ 0,10 numa placa talvez errada. Sem placa na foto vira `OCR_NO_PLATE`. Saldo, 429 e token recusado usam o mesmo tratamento do lookup. A resposta ganhou `ocr` (placa, confiança, tipo, método).
  - **Sem aviso de "não é moto":** o banner/toast "esta placa é de um AUTOMOVEL" saiu do backend, do painel e do app. O `Tipo` na grade já informa.
  - **App v0.2.0:**
    - Barras do sistema escuras, e a tab bar soma `insets.bottom` (botões e abas não ficam mais atrás da barra de 3 botões do Android em edge-to-edge).
    - Tema sempre escuro, com os tons zinc do painel.
    - Ícones Lucide no lugar dos emojis.
    - A aba "Consulta" junta Por Placa (com câmera/OCR) e Pela FIPE (mesmo fluxo da Consulta FIPE do painel).
    - Estoque com filtros e cards 4:3.
    - Operações e Mais viraram action rows. "Lançar custo" abre a escolha da moto num bottom sheet e vai direto para os custos dela.
  - **Ícone do app:** os três PNGs foram gerados a partir de `almotos-front/public/logo.png` sem esticar, com 24% de margem. O logo cabe no círculo de 66/108 do adaptive icon, então "AL MOTOS" não é mais cortado.

## 2026-11-12 — `almotos-mobile` v0.1.1: corrige crash na abertura do APK

- **Arquivos modificados:** `almotos-mobile/{package.json,package-lock.json,app.json,.github/workflows/smoke-apk.yml}`, `docs/ai/CHANGELOG.md`.
- **Por que:** o APK v0.1.0 fechava ao abrir com `Cannot find native module 'ExpoAsset'`. O `expo-asset`, o `expo-font` e o `expo-keep-awake` ficaram aninhados em `expo/node_modules`, onde o autolinking não procura, então os módulos nativos não entraram no build. Eles agora são dependências diretas. O novo workflow `smoke-apk.yml` (em PR e manual) compila um release x86_64, abre o app num emulador e guarda o logcat e um print da tela, para pegar esse tipo de crash antes de criar a tag.

## 2026-11-12 — `almotos-mobile`: app nativo de pátio (Expo) com APK no GitHub Actions

- **Arquivos modificados:**
  - Novo submódulo privado `almotos-mobile/**` (`app/`, `src/{contracts,lib,auth,theme,components}`, `plugins/with-release-signing.js`, `.github/workflows/{ci,release-apk}.yml`, `__tests__/`).
  - Raiz: `.gitmodules`, `.github/workflows/ci-cd.yml` (job `ci-mobile` + gate), `README.md`, `SISTEMA_ALMOTOS_ATUAL.md`, `docs/ai/CHANGELOG.md`.
- **Por que:** o que se faz melhor no celular, no pátio: placa com saldo, fotos com recorte nativo 4:3, vitrine, compra/venda/troca, contatos, custos, caixa, leads e recibo/contrato em PDF pelo WhatsApp. O app é cliente admin como o `almotos-front`: fala direto com a REST do SoR com JWT, sem MCP e sem banco (ADR-001/ADR-003). Os tipos e helpers puros foram **copiados** para `src/contracts/` em vez de virar um pacote comum, porque o front faz deploy isolado na Vercel. O APK é assinado no runner (prebuild + Gradle, sem EAS), com o keystore nos secrets do repo, e anexado à Release em tags `v*.*.*`. O `ci-mobile` da raiz pula com aviso quando o `GH_PAT` não alcança o repo privado.

## 2026-11-12 — Consulta por placa (Simples API) em paralelo à FIPE (Brasil API)

- **Arquivos modificados:**
  - Backend: `almotos-backend/src/almotos_backend/{config.py,main.py,routers/__init__.py,routers/plates.py,schemas/plates.py,services/simples_api.py,services/plate_normalize.py,services/fipe.py}`, `almotos-backend/.env.example`, `almotos-backend/tests/{conftest.py,test_simples_api.py,test_plate_normalize.py}`.
  - Front: `almotos-front/src/{lib/api.ts,lib/plate-balance-store.ts,lib/plate-prefill.ts,lib/roles.ts,types/index.ts}`, `almotos-front/src/components/plates/{plate-balance-badge,plate-lookup-button,plate-lookup-card}.tsx`, `almotos-front/src/components/forms/{form-veiculo,form-compra,form-troca}.tsx`, `almotos-front/src/components/layout/app-sidebar.tsx`, `almotos-front/src/app/consulta-placa/page.tsx`.
- **Por que:** arquitetura híbrida. A Simples API identifica a moto pela placa (marca, modelo + versão, anos, cor em hex, combustível, cilindrada, município) e informa o saldo pré-pago. A Brasil API **continua** como fonte do valor FIPE: `fipe_value`/`codigo_fipe` e os selos do painel, catálogo e `almotos-ai` não mudam. A placa sugere o modelo FIPE (`suggest_models`, que tira palavras do fim até achar) e escolhe sozinha quando não há ambiguidade. O token fica só no SoR. A placa é sanitizada (sem hífen) antes da chamada externa. O cache por placa de 24 h evita pagar duas vezes (inclusive o 404, que é cobrado). Toda falha (402, 422, 429, 503, timeout, token ausente ou recusado) vira `outcome` num 200, e o form segue manual. O saldo vem de `GET /v1/billing/balance` (formato confirmado ao vivo: `balance_cents` + `low_balance_threshold_cents`, que vira o limite de "saldo baixo" se `SIMPLES_API_LOW_BALANCE_CENTS` não estiver definido) e de `details.balance_cents` no 402. Novo contrato: `POST /plates/lookup`, `GET /plates/balance` (ADMIN/USER). A placa continua opcional (elétricas).

## 2026-11-11 — Painel lateral de formulários, busca de contatos no servidor e nova Consulta FIPE

- **Arquivos modificados:**
  - Backend: `almotos-backend/src/almotos_backend/{routers,services}/fipe.py`, `almotos-backend/tests/test_fipe.py`.
  - Front:
    - Novos: `almotos-front/src/components/{layout/form-dock,forms/contact-picker}.tsx`.
    - Layout: `almotos-front/src/app/{layout.tsx,globals.css}`, `almotos-front/src/components/layout/{LayoutWrapper,main-content}.tsx`.
    - Páginas: `almotos-front/src/app/{consulta-fipe,motos,motos/[placa],vendas,compras,trocas,contatos,contatos/[id],notas-fiscais,relatorios}/page.tsx`.
    - Formulários e UI: `almotos-front/src/components/{forms/{form-veiculo,form-venda,form-compra,form-troca},fiscal/fiscal-sheet,ui/searchable-select}.tsx`, `almotos-front/src/lib/api.ts`.
  - Raiz: `docs/ai/CHANGELOG.md`.
- **Por que:**
  - **Contatos sumindo nos selects:** cada formulário baixava só os 100–200 primeiros contatos em ordem alfabética e filtrava no navegador; quem vinha depois (ex.: "Pedro") não aparecia. O `ContactPicker` carrega 30 ao abrir e busca no servidor por nome, CPF ou CNPJ; um valor fora da página é resolvido por id.
  - **Painel lateral (`FormDock`):** formulários longos abrem à direita, empurram a página e vivem no layout raiz, então dá para navegar sem perder o que foi digitado. Abas para vários forms, largura ajustável, recolher num trilho, confirmação ao descartar; no celular cobre a tela e minimiza numa pílula. `DockedForm` mantém a API declarativa do antigo `<Sheet>`.
  - **Consulta FIPE:** chips de marca, busca instantânea por palavras sobre todos os modelos da marca, valor por ano com barra e variação, consultas recentes e "Cadastrar com este modelo" (pré-preenche o form no painel).
  - **Backend FIPE:** `/fipe/models` casa cada palavra e aceita `limit` (até 1000); `/fipe/consulta` aceita `yearCode`, o que corrige o ano Zero KM (`32000-x`), antes recusado com 422.
  - **Observação:** o projeto não tem o plugin de container queries do Tailwind; as classes `@lg:` do form de veículo continuam sem efeito.

## 2026-11-11 — NF-e no painel (Meta 2: P1–P3) e QA local de um comando (P6)

- **Arquivos modificados:**
  - Backend:
    - Migrações: `almotos-backend/alembic/versions/{013_vehicle_fiscal_ids,014_partner_fiscal_address,015_fiscal_documents}.py`.
    - Modelos e schemas: `almotos-backend/src/almotos_backend/{models/{fiscal,vehicle,partner,commerce,__init__},schemas/{vehicle,partner,commerce}}.py`.
    - Serviços fiscais: `almotos-backend/src/almotos_backend/services/fiscal/{documents,divergence,mock_forecast,cfop_rules}.py`.
    - Demais serviços: `almotos-backend/src/almotos_backend/services/{sales,purchases,exchanges,vehicles,partners}.py`.
    - Rotas, segurança e configuração: `almotos-backend/src/almotos_backend/{routers/{fiscal,__init__},main,config,security/middleware}.py`.
    - Seed de QA: `almotos-backend/src/almotos_backend/qa_seed.py`.
    - Testes: `almotos-backend/tests/{conftest,test_fiscal_flow}.py`.
    - Arquivos de suporte: `almotos-backend/{.env.qa.example,docker-compose.qa.yml,.gitignore}`.
  - Front:
    - Componentes fiscais: `almotos-front/src/components/fiscal/*`.
    - Página nova: `almotos-front/src/app/notas-fiscais/page.tsx`.
    - Páginas alteradas: `almotos-front/src/app/{vendas,compras,trocas,motos/[placa],contatos,contatos/[id]}/page.tsx`.
    - Formulários e documentos: `almotos-front/src/components/{forms/{form-veiculo,form-parceiro,form-venda,form-troca},documents/documentos-workspace,layout/app-sidebar}.tsx`.
    - Bibliotecas, tipos e proxy: `almotos-front/src/{lib/{api,fiscal,roles,validations/schemas}.ts,types/index.ts,app/api/proxy/[...path]/route.ts}`.
    - Configuração: `almotos-front/{next.config.ts,.gitignore}`.
  - Raiz: `scripts/qa.ps1`, `README.md`, `.gitignore`, `docs/ai/CHANGELOG.md`.
- **Por que:**
  - **Dados que a NF-e exige:**
    - A moto ganha chassi (único), RENAVAM com dígito verificador, cilindrada, combustível e NCM manual opcional.
    - O endereço ganha bairro, complemento e código IBGE, preenchidos pelo CEP.
    - O contato ganha e-mail e IE.
    - A venda e a troca ganham a forma de pagamento (tPag).
    - Tudo é opcional no cadastro: a nota é que aponta o que falta. Os campos novos só são gravados quando vêm no corpo, então clientes antigos (como o MCP) não apagam dados ao editar.
  - **`fiscal_documents` é um retrato imutável:**
    - Guarda payload, status, chave, XML e DANFE.
    - As FKs são RESTRICT, então a moto e o contato não podem ser apagados enquanto houver nota.
    - O ambiente fica gravado na nota. Nota de outro ambiente não conta nas regras e não pode ser cancelada com o token atual.
  - **Emissão separada da operação da loja:**
    - Emitir é uma rota própria, com prévia e `confirm` obrigatório.
    - A nota é gravada e commitada antes de ir à ForeCast; a `ref` idempotente cobre queda de rede.
    - Cancelar uma venda, compra ou troca só abre uma divergência (`PENDING`). Nada vai à SEFAZ.
    - A decisão é manual: cancelar em até 24 h (com justificativa e o número da nota digitado), emitir devolução (CFOP 1202/5202, bloqueada até o contador confirmar) ou manter com motivo. Tudo fica no histórico da operação.
    - O mesmo chassi não sai duas vezes: uma nova saída exige que a última nota viva dele seja de entrada.
    - O webhook só serve de aviso para reconsultar a nota; o corpo recebido não é usado.
  - **Travas de boot:**
    - `PRODUCAO` exige o token de produção, diferente do de homologação.
    - `MOCK` é recusado no Railway.
  - **Painel:**
    - Coluna "NF-e" e painel lateral em vendas, compras e trocas.
    - Página "Notas Fiscais", com as abas Emitidas, Divergências e Configuração.
    - Faixa de ambiente fixa em homologação e no QA.
    - Linha do tempo fiscal na ficha da moto.
    - O proxy passa a repassar bytes crus, para não corromper o PDF.
  - **QA local (`scripts/qa.ps1`):**
    - Sobe o SoR na porta 8090 e o painel na 3010, com um `.env.qa` próprio (sem token), a ForeCast simulada (`FORECAST_AMBIENTE=MOCK`, que nunca abre rede) e um seed que passa pelos serviços reais.
    - Os testes deixam de ler o `.env` de desenvolvimento, o que corrige os 2 falsos negativos que existiam.
  - **Fora desta etapa:** a NF-e de entrada de consignação no cadastro da moto e a escrita no RENAVE (P4).

## 2026-11-11 — NF-e via ForeCast Fiscal: cliente, builder e script de homologação

- **Arquivos modificados:** `almotos-backend/src/almotos_backend/{config.py,utils/documents.py}`; `almotos-backend/src/almotos_backend/services/fiscal/{__init__,forecast_client,cfop_rules,nfe_payload}.py`; `almotos-backend/src/almotos_backend/scripts/{__init__,homologacao_nfe}.py`; `almotos-backend/tests/{test_nfe_payload,test_forecast_client}.py`; `almotos-backend/{.env.example,.gitignore}`; `docs/ai/CHANGELOG.md`
- **Por que:** a SEFAZ-PE exige 10 NF-e (modelo 55) em homologação antes de liberar a produção. O SoR ganha um cliente HTTP da ForeCast (Basic `token:`; o ambiente é do token, com um token por ambiente) e um builder puro de NF-e de moto usada (Simples Nacional: saída CSOSN 102, entrada CSOSN 400, PIS/COFINS CST 99; CFOP 1102/2102, 5102/6102 e consignação 1917/5115/5918, esta bloqueada até o contador confirmar a tributação; NCM pela cilindrada; dados da moto em `descricao` e `infCpl`). O script CLI não toca o Postgres e só envia se a config estiver em HOMOLOGACAO, se a empresa na ForeCast estiver com `nfeHomologacao=true` e não for sandbox (o `GET /empresas/{cnpj}` não devolve `sandbox`; sem o campo, a prova aceita é `temCertificado=true` mais o `GET /certificado` respondendo, já que empresa sandbox não tem A1; `sandbox=true` explícito barra sempre), e se o XML da 1ª nota vier com `tpAmb=2`. Nada disso é chamado por venda, compra ou troca: emitir nota continua sendo um ato fiscal explícito. Sem migração de banco nem rota HTTP nova nesta etapa.

## 2026-11-10 — Moto elétrica sem placa e marca livre

- **Arquivos modificados:** `almotos-backend/alembic/versions/012_vehicle_optional_plate.py`; `almotos-backend/src/almotos_backend/{models/vehicle,schemas/{vehicle,commerce,finance},services/{vehicles,sales,purchases,exchanges,costs},routers/vehicles}.py`; `almotos-backend/tests/{test_models,test_domain,test_http_contract,test_vehicles_update}.py`; `almotos-front/src/{types/index.ts,lib/{api,validations/schemas,vehicle-ref}.ts,components/{ui/{popover,command,creatable-combobox},forms/{form-veiculo,form-venda,form-compra,form-troca},documents/{documentos-workspace,ReceiptPdf}}.tsx,app/{motos/page,motos/[placa]/page,contatos/[id]/page,consulta-fipe/page}.tsx}`; `docs/ai/CHANGELOG.md`
- **Por que:** o estoque passa a aceitar moto sem placa (elétrica) e marca fora da lista antiga de carros. `license_plate` fica anulável; `brand` continua `VARCHAR` e o cadastro grava texto livre. `POST /vehicles` devolve a ficha com `id`. A ficha, a venda, a compra e a troca resolvem o veículo pela placa ou, se o caminho for UUID, pelo id. O painel sugere Honda e Yamaha no topo e deixa adicionar white label.

## 2026-10-29 — Gerador de documentos no painel

- **Arquivos modificados:** `almotos-front/package.json`; `almotos-front/src/lib/documents.ts`; `almotos-front/src/components/documents/`; `almotos-front/src/app/documentos/page.tsx`; `almotos-front/src/components/layout/app-sidebar.tsx`; `almotos-front/src/app/{vendas,motos/[placa]}/page.tsx`; `docs/ai/CHANGELOG.md`
- **Por que:** contrato, recibo e termo de consignação passam a ser montados no navegador com `@react-pdf/renderer`, lendo moto e contato pelos endpoints já existentes do painel (`/api/proxy`). Não há writer novo nem mudança de contrato no SoR. Chassi e RENAVAM não existem no cadastro e só entram no PDF se forem digitados. O valor impresso é o informado na tela ou o preço já gravado na venda, sem cálculo de parcela, desconto ou comissão.

## 2026-09-26 — Comparação com a Tabela FIPE

- **Arquivos modificados:** `almotos-backend/alembic/versions/011_vehicle_fipe_value.py`; `almotos-backend/src/almotos_backend/{models/vehicle,schemas/vehicle,services/vehicles,local_sqlite}.py`; `almotos-backend/tests/test_domain.py`; `almotos-front/src/{lib/fipe-compare.ts,types/index.ts,components/forms/form-veiculo.tsx,app/motos/page.tsx}`; `almotos-catalog/src/{lib/{types,vehicle}.ts,components/vehicle-card.tsx,app/motos/[slug]/page.tsx}`; `almotos-ai/src/{contracts/public-vehicle.ts,inventory/kotlin-client.ts,mcp/create-server.ts}`; `docs/ai/CHANGELOG.md`
- **Por que:** o SoR passa a guardar o `fipe_value` consultado no cadastro e calcula `fipeDiscountPercentage`, `isBelowFipe` (≤ −3%) e `fipeSavingsAmount` na ficha admin e no veículo público. O painel mostra o indicador ao lado do preço e uma badge no estoque. A vitrine destaca motos abaixo da FIPE. O `/v1/inventory` repassa esses campos para o catálogo; `searchInventory` e o recurso MCP continuam só com o preço cadastrado (a IA não negocia desconto).

## 2026-09-26 — Caixa só com StoreTransaction (sem contas bancárias)

- **Arquivos modificados:** `almotos-backend/alembic/versions/010_drop_bank_accounts.py`; `almotos-backend/src/almotos_backend/{models/{enums,commerce,finance,__init__},schemas/{commerce,finance},services/{store_transactions,sales,purchases,exchanges,costs,movements,reports},routers/__init__,main,local_sqlite}.py`; removidos `models/bank_account.py`, `services/bank_accounts.py`, `routers/bank_accounts.py`; `almotos-backend/tests/{test_models,test_rbac_finance,test_http_contract,test_domain}.py`; `almotos-front/src/{types,lib/{api,validations/schemas,field-hints,roles},components/{forms/{form-venda,form-compra,form-troca},layout/app-sidebar},app/{fluxo-caixa/page,motos/[placa]/page}}.tsx`; removidos `app/contas/page.tsx`, `components/forms/bank-account-select.tsx`; `docs/ai/CHANGELOG.md`
- **Por que:** o negócio acompanha só o caixa operacional da loja (ENTRY/EXIT). Contas, saldos por banco e conciliação saíram. Venda/compra/troca/despesa não escolhem banco. Categorias enxutas: venda, diferença na troca, aportes, compra, repasse de consignado, despesas e retiradas. Resultado do veículo continua `venda − custo (ou repasse)`.

## 2026-09-19 — CTA wa.me do catálogo via env

- **Arquivos modificados:** `almotos-catalog/src/lib/{api,company}.ts`; `almotos-catalog/.env.example`; `docs/ai/CHANGELOG.md`
- **Por que:** o número do WhatsApp do site já lia `NEXT_PUBLIC_WHATSAPP_URL`; o fallback ficou explícito (`5581921416069`). Troca de número é no deploy do **catálogo (Vercel)**, não no Railway do bot. `NEXT_PUBLIC_*` exige rebuild.

## 2026-09-18 — Wishlist: ConnectError no SoR

- **Arquivos modificados:** `almotos-ai-bot/app/{config,main}.py`; `almotos-ai-bot/app/services/backend_client.py`; `almotos-ai-bot/.env.example`; `docs/ai/CHANGELOG.md`
- **Por que:** o job no Railway tentava `localhost:8080` (default) e o TCP falhava com ConnectError. Cliente passa a recusar loopback na plataforma, normalizar URL e logar `ALMOTOS_BACKEND_URL` sem stack. Produção: `https://api.almotoscaruaru.com.br`.

## 2026-09-18 — Job da wishlist a cada 1 min

- **Arquivos modificados:** `almotos-ai-bot/app/{config,scheduler}.py`; `almotos-ai-bot/.env.example`; `docs/ai/CHANGELOG.md`
- **Por que:** o poll da lista de espera (template Meta `alerta_moto_disponivel`) estava em 30 min e só rodava depois do primeiro intervalo. Padrão passa a 1 min (`WISHLIST_POLL_INTERVAL_MINUTES`), com execução na subida do processo, para validar o template recém-aprovado em produção.

## 2026-09-18 — Pedir a moto antes do handoff (exceto financiamento)

- **Arquivos modificados:** `almotos-ai/src/chat/system-prompt.ts`; `almotos-ai/src/tools/ai-tools.ts`; `almotos-ai/src/mcp/create-server.ts`; `docs/ai/CHANGELOG.md`
- **Por que:** interesse geral, preço, visita ou desconto sem modelo explícito ia para `handoffToSeller` com `model` vazio. Fora de financiamento o bot pergunta qual moto; financiamento continua podendo seguir sem ela.

## 2026-09-18 — handoffToSeller aceita model null

- **Arquivos modificados:** `almotos-ai/src/contracts/{tool-args,public-vehicle}.ts`; `almotos-ai/src/tools/ai-tools.ts`; `almotos-ai/src/mcp/create-server.ts`; `almotos-ai/src/chat/system-prompt.ts`; `docs/ai/CHANGELOG.md`
- **Por que:** o modelo envia `{"reason":"Financiamento","model":null}` e `z.string().optional()` rejeita null. Campos opcionais das tools passam a `nullish` + trim; handoff sem moto no contexto segue válido.

## 2026-09-18 — Lead manual na lista de espera

- **Arquivos modificados:** `almotos-front/src/app/leads/page.tsx`; `almotos-front/src/lib/api.ts`; `almotos-front/src/types/index.ts`; `docs/ai/CHANGELOG.md`
- **Por que:** a wishlist já gravava via bot (`POST /vehicles/interests` + JWT ou `X-Internal-Key`). O painel só listava/finalizava. A equipe passa a cadastrar o mesmo lead (telefone, marca, modelo) pelo botão Novo lead em `/leads`.

## 2026-09-17 — Prompt especialista (XML + consultoria)

- **Arquivos modificados:** `almotos-ai/src/chat/system-prompt.ts`; `docs/ai/CHANGELOG.md`
- **Por que:** o prompt passa a XML (persona, escopo, guarda financeira, injeção, perfil de uso, CBS/ABS/Flex, troca, juros vs financiamento). Mantém a trava de estoque: nomes do mapa só viram `model=` da tool; substitutas e fotos só do JSON; lista de espera só após aceite + telefone.

## 2026-09-17 — Prompt: substitutas só do JSON da tool

- **Arquivos modificados:** `almotos-ai/src/chat/system-prompt.ts`; `docs/ai/CHANGELOG.md`
- **Por que:** o mapa Pop→Biz/Factor era lido como estoque e o bot citava motos que não existiam. Modelo ausente: não responder até a segunda `searchInventory`; sugerir no máximo 2 itens do JSON; se count 0, só lista de espera. `registerVehicleInterest` só após "Sim, quero ser avisado".

## 2026-09-17 — Feed CSV Meta Commerce Manager

- **Arquivos modificados:** `almotos-backend/src/almotos_backend/{config,main,routers/{__init__,catalog},security/middleware,services/meta_feed}.py`; `almotos-backend/{.env.example,tests/{test_http_contract,test_meta_feed}.py}`; `docs/ai/CHANGELOG.md`
- **Por que:** o Commerce Manager precisa de um data feed público das motos publicadas e em estoque. `GET /api/catalog/meta-feed.csv` devolve `text/csv` com as colunas da Meta (`id` = UUID, sem placa — ADR-002). O `link` usa o slug da vitrine (`CATALOG_PUBLIC_URL/motos/{slug}`).

## 2026-09-17 — Prompt: espera + alternativas na mesma mensagem

- **Arquivos modificados:** `almotos-ai/src/chat/system-prompt.ts`; `docs/ai/CHANGELOG.md`
- **Por que:** modelo ausente não pode encerrar o chat. A mesma resposta convida à lista de espera e sugere até 2 da categoria. `registerVehicleInterest` só após aceite explícito, com phone/brand/model.

## 2026-09-17 — Alembic no deploy Railway (preDeploy + boot)

- **Arquivos modificados:** `almotos-backend/railway.json`; `almotos-backend/Dockerfile`; `.github/workflows/ci-cd.yml`; `docs/ai/CHANGELOG.md`
- **Por que:** `deploy.releaseCommand` não existe no schema do Railway (`preDeployCommand`). O campo era ignorado, o container subia e o schema ficava para trás. Migrate passa a `preDeployCommand` (antes do tráfego) e ao `CMD`/`startCommand` (antes do uvicorn). O CD do backend deixa de usar `railway up --ci`, que saía no fim do build e não via falha do pre-deploy. FastAPI continua sem DDL no lifespan (ADR-001).

## 2026-09-17 — CHECK users.role aceita FINANCE (009)

- **Arquivos modificados:** `almotos-backend/alembic/versions/009_users_role_finance.py`; `almotos-backend/src/almotos_backend/main.py`; `almotos-backend/tests/test_config.py`; `docs/ai/CHANGELOG.md`
- **Por que:** o app já valida FINANCE, mas o Postgres legado (`users_role_check` Hibernate) só aceita ADMIN/USER. INSERT estoura CheckViolation. A 009 dropa o CHECK antigo e recria com FINANCE (ADR-001).

## 2026-09-17 — Reverte POST público de interesses

- **Arquivos modificados:** `almotos-ai/src/tools/register-vehicle-interest.ts`; `almotos-backend/src/almotos_backend/{main,routers/__init__,schemas/vehicle_interest}.py`; `almotos-backend/tests/{test_vehicle_interests,test_http_contract}.py`; `docs/ai/CHANGELOG.md`
- **Por que:** o 401 no Railway era `INTERNAL_API_KEY` ausente/diferente, não falta de rota pública. Cadastro de lead volta a `POST /vehicles/interests` com `X-Internal-Key`. A mesma chave nos três serviços (backend, almotos-ai, bot). Sem a variável no AI a tool falha cedo, sem ir ao SoR.

## 2026-09-17 — Painel de leads (lista de espera)

- **Arquivos modificados:** `almotos-backend/src/almotos_backend/{routers,services}/vehicle_interests.py`; `almotos-backend/tests/{test_vehicle_interests,test_http_contract}.py`; `almotos-front/src/{app/leads/page.tsx,components/{layout/app-sidebar,ui/dropdown-menu}.tsx,lib/{api,masks,roles}.ts,types/index.ts}`; `almotos-front/package.json`; `docs/ai/CHANGELOG.md`
- **Por que:** os `VehicleInterest` só existiam para o bot. O painel passa a listar GET `/vehicles/interests` (página Spring, `createdAt DESC`, filtro opcional de status) e a equipe pode PATCH `complete`/`cancel` nos pendentes. Telefone continua no SoR autenticado — não entra em tool pública (ADR-002). FINANCE não vê o menu.

## 2026-09-17 — registerVehicleInterest 401 (X-Internal-Key)

- **Arquivos modificados:** `almotos-ai/src/tools/register-vehicle-interest.ts`; `almotos-ai/.env.example`; `almotos-backend/src/almotos_backend/security/middleware.py`; `almotos-backend/tests/test_vehicle_interests.py`; `docs/ai/CHANGELOG.md`
- **Por que:** a tool pública grava no SoR com `X-Internal-Key`, não JWT. Sem `INTERNAL_API_KEY` no `almotos-ai` o header era omitido e o FastAPI devolvia 401 genérico. A tool agora recusa subir a chamada sem a chave; chave errada no SoR vira `Chave interna inválida`. A mesma variável precisa existir em `almotos-ai`, `almotos-backend` e `almotos-ai-bot`.

## 2026-09-17 — RBAC FINANCE (vitrine interna)

- **Arquivos modificados:** `almotos-backend/src/almotos_backend/{models/enums,deps,schemas/{auth,users,vehicle},security/jwt,routers/{vehicles,sales,purchases,exchanges,reports,financial_movements,store_transactions,bank_accounts,vehicle_images}}.py`; `almotos-backend/tests/test_rbac_finance.py`; `almotos-front/src/{lib/roles.ts,types/index.ts,contexts/AuthContext.tsx,components/{auth/AuthGuard,layout/app-sidebar,forms/form-veiculo}.tsx,app/{login,configuracoes,motos,motos/[placa]}/page.tsx}`; `docs/ai/CHANGELOG.md`
- **Por que:** o especialista de financiamento precisa entrar no painel só como vitrine comercial. Role `FINANCE` no JWT; `require_ops` (ADMIN|USER) devolve 403 em caixa, relatórios, custos, histórico e mutações de venda/compra/troca. GET da ficha sanitiza `baseCost`/`agreedPayout`. O front oculta menus transacionais, botões da ficha e qualquer custo/lucro.

## 2026-09-17 — Template Meta alerta_moto_disponivel

- **Arquivos modificados:** `almotos-ai-bot/app/services/{whatsapp_service,wishlist_job}.py`; `almotos-ai-bot/app/config.py`; `almotos-ai-bot/{.env.example,RAILWAY.md}`; `docs/ai/CHANGELOG.md`
- **Por que:** o job da lista de espera precisa do template aprovado `alerta_moto_disponivel` (marca, modelo, URL do catálogo). `send_wishlist_notification` POSTa na Graph v21.0 e só então o poll marca COMPLETED.

## 2026-09-17 — Lista de espera (wishlist) por polling

- **Arquivos modificados:** `almotos-backend/src/almotos_backend/{models,schemas,services,routers,security,config,main}*`; `almotos-backend/alembic/versions/008_vehicle_interests.py`; `almotos-backend/tests/{test_models,test_config,test_http_contract,test_vehicle_interests}.py`; `almotos-ai/src/{config,chat/system-prompt,tools/{ai-tools,register-vehicle-interest},mcp/create-server}.ts`; `almotos-ai-bot/app/{main,config,scheduler,services/{backend_client,wishlist_job,whatsapp_service}}.py`; `almotos-ai-bot/{requirements.txt,.env.example,RAILWAY.md}`; `docs/ai/CHANGELOG.md`
- **Por que:** o cliente pedia uma moto fora de estoque e o bot encerrava o assunto. O SoR passa a persistir `vehicle_interests` (Alembic `008`, ADR-001). A tool pública `registerVehicleInterest` grava o aviso (não devolve telefone — ADR-002) e o prompt só dispara se o cliente aceitar. O bot, como thin client, faz polling a cada 30 min (APScheduler), cruza GET pending com o catálogo público e envia template Meta; COMPLETED só depois do envio. GET/PATCH de interesses exigem JWT ou `X-Internal-Key` — não ficam em `/api/public`.

## 2026-09-16 — Pré-vendas: equivalência, faixa de preço e crédito antes do handoff

- **Arquivos modificados:** `almotos-ai/src/chat/{system-prompt,runtime}.ts`; `almotos-ai/src/tools/{ai-tools,search-inventory}.ts`; `almotos-ai/src/{contracts/public-vehicle,inventory/kotlin-client,mcp/create-server}.ts`; `almotos-ai-bot/app/services/{almotos_ai_client,chatwoot_chat_service}.py`; `docs/ai/CHANGELOG.md`
- **Por que:** o bot encerrava busca vazia, ignorava orçamento fora da faixa e transferia financiamento sem CPF/nascimento/CNH/telefone. O prompt passa a sugerir equivalentes por categoria; `searchInventory` filtra `minPrice`/`maxPrice` e devolve as mais próximas se a faixa vier vazia. O Chatwoot não tem campo `reason` no `toggle_status` — o `reason` da tool vira nota privada para o vendedor. Handoff de financiamento só depois dos dados (prompt + guarda no bot).

## 2026-09-14 — 007: dropar CHECK de status Hibernate

- **Arquivos modificados:** `almotos-backend/alembic/versions/007_bank_accounts.py`; `docs/ai/CHANGELOG.md`
- **Por que:** `vehicles_status_check` só aceita `DISPONIVEL`/`VENDIDO`. O rename para `AVAILABLE`/`SOLD` violava o CHECK e o upgrade 006→007 rolava back. A 007 ainda não gravou em `alembic_version`; o drop do CHECK entra na mesma revision.

## 2026-09-14 — Release Alembic no Railway (007)

- **Arquivos modificados:** `almotos-backend/alembic/env.py`; `almotos-backend/railway.json`; `almotos-backend/src/almotos_backend/main.py`; `almotos-backend/tests/test_config.py`; `docs/ai/CHANGELOG.md`
- **Por que:** o app em produção já consulta `vehicles.acquisition_origin`, mas o Postgres ainda está pré-007. `alembic/env.py` metia o DSN no ConfigParser; senha com `%` (`quote_plus`) derruba o `releaseCommand` e o container sobe sem o DDL. O engine agora recebe o DSN direto. GET `/vehicles` com coluna ausente passa a 503 com o comando de upgrade. **Ainda precisa** `uv run --no-dev alembic upgrade head` no Railway.

## 2026-09-11 — Troca exige contato do cliente

- **Arquivos modificados:** `almotos-front/src/components/forms/form-troca.tsx`; `almotos-front/src/lib/validations/schemas.ts`; `docs/ai/CHANGELOG.md`
- **Por que:** o fallback do backend busca a última venda da moto que *entra*. Numa troca típica essa moto nunca foi vendida pela loja, então omitir o contato dava 400. O formulário agora exige o cliente e permite cadastrá-lo no +.

## 2026-09-11 — Sheet não fecha ao clicar na lista

- **Arquivos modificados:** `almotos-front/src/components/ui/sheet.tsx`; `docs/ai/CHANGELOG.md`
- **Por que:** o drawer à direita existe para editar e ainda usar a lista. O Radix Dialog fechava em `pointerDown`/`interact`/`focus` fora, mesmo com `modal={false}`. Só X (e Escape) fecham; clique na grade, filtros e menu passam.

## 2026-09-11 — Laboratório SQLite local (sem Docker)

- **Arquivos modificados:** `almotos-backend/src/almotos_backend/{config,db,main,local_sqlite}.py`; `almotos-backend/{pyproject.toml,.env.example,.gitignore}`; `almotos-backend/tests/{test_config,test_local_sqlite}.py`; `docs/ai/CHANGELOG.md`
- **Por que:** o painel precisa de um SoR local sem Postgres. SQLite aguenta o volume (~50 motos), mas `pg_dump` não restaura nele. `python -m almotos_backend.local_sqlite` faz `create_all` + seed do ciclo financeiro; a API **não** roda DDL no startup (ADR-001). Railway recusa `DB_URL` sqlite. Dump de produção continua sendo Postgres.

## 2026-09-11 — Ciclo financeiro, contas e ficha operacional

- **Arquivos modificados:** `almotos-backend/src/almotos_backend/{models,schemas,services,routers}/*`; `almotos-backend/alembic/versions/007_bank_accounts.py`; `almotos-backend/tests/{test_domain,test_models,test_vehicles_update,test_http_contract}.py`; `almotos-front/src/{types,lib/{api,field-hints,vehicle-status,validations/schemas},components/{ui/sheet,ui/form-field,forms/*},app/{motos,motos/[placa],vendas,compras,trocas,fluxo-caixa,relatorios,contas,layout}}`; `docs/ai/CHANGELOG.md`
- **Por que:** todo veículo em estoque precisa de origem + custo base; venda OWN/THIRD_PARTY calcula lucro (não digita); troca atômica sem Sale+Purchase; consignado volta sem caixa. Contas bancárias com saldo e conciliação; DRE operacional separado das retiradas da família. Painel: Sheet à direita (lista clicável), ficha em leitura com Vender/Troca/Devolver/Estornar, tooltips e seletor de conta. Status canônico `AVAILABLE`/`SOLD`/`INACTIVE` (aliases `DISPONIVEL`/`VENDIDO`). Catálogo/MCP sem custo/payout/conta (ADR-002). Schema só via Alembic `007` (ADR-001).

## 2026-09-11 — Ordenação da listagem de motos

- **Arquivos modificados:** `almotos-backend/src/almotos_backend/services/vehicles.py`; `almotos-front/src/{lib/api.ts,app/motos/page.tsx}`; `docs/ai/CHANGELOG.md`
- **Por que:** GET `/vehicles` já aceitava `sort`, mas o painel travava em `createdAt,desc` e a grade `sm:` dos filtros não cobria preço/km/ano. O SoR passa a mapear também `suggestedPrice`, `kilometersDriven`, `manufactureYear` e `modelYear` (preço nulo vai para o fim). A tabela de Motos ganha select “Mais recente” e cabeçalhos clicáveis, sem misturar isso com os chips de estoque/catálogo/origem.

## 2026-09-11 — Modais sem scroll horizontal e grade no container

- **Arquivos modificados:** `almotos-front/src/components/ui/{dialog,alert-dialog,searchable-select,select,form-field}.tsx`; `almotos-front/src/components/forms/{form-venda,form-compra,form-troca,form-parceiro,form-veiculo}.tsx`; `almotos-front/src/components/vehicle/vehicle-photo-pipeline.tsx`; `almotos-front/src/app/{vendas,compras,trocas,motos,contatos,contatos/[id]}/page.tsx`; `docs/ai/CHANGELOG.md`
- **Por que:** o `DialogContent` usava `w-full` + `max-w-lg` e a grade `sm:grid-cols-2` olhava o viewport, não o modal. Em desktop o formulário de venda/compra/troca ia para 2 colunas dentro de ~512px e o `SearchableSelect` (label longo + botão +) gerava barra horizontal mesmo com tela larga. O envelope agora é `w-[calc(100%-2rem)]` com `overflow-x-hidden`; formulários longos abrem em `max-w-3xl`/`max-w-2xl`; a grade usa `@container` + `@lg:grid-cols-2`.

## 2026-09-11 — Venda de terceiro: 500 no payout e descrição do repasse

- **Arquivos modificados:** `almotos-backend/src/almotos_backend/{main,schemas/commerce,services/sales}.py`; `almotos-backend/alembic/versions/005_store_transaction_description_text.py`; `almotos-backend/tests/test_http_contract.py`; `almotos-front/src/components/forms/form-venda.tsx`; `docs/ai/CHANGELOG.md`
- **Por que:** POST `/sales` de moto de terceiro manda `payoutPartner.id`. UUID vazio/inválido fazia o handler 422 serializar `exc.errors()` com objetos não-JSON e virar 500. `jsonable_encoder` devolve 422; `PartnerRef.id` vazio vira `null`. A descrição do repasse não inclui mais o UUID (estouro de VARCHAR(255) no Hibernate). Revisão `005_store_tx_description_text` (≤32 chars: `alembic_version.version_num` legado) promove `store_transactions.description` a TEXT e alarga `version_num`. `006_repasse_constraints` remove CHECKs Hibernate que bloqueiam `THIRD_PARTY` / `REPASSE_PARCEIRO`. IntegrityError/DataError passam a 409/400 em vez de 500 genérico.

## 2026-09-10 — Fase 2: PK UUID de contatos e CPF/CNPJ opcional

- **Arquivos modificados:** `almotos-backend/alembic/versions/004_partner_uuid_pk.py`; `almotos-backend/src/almotos_backend/{models/{partner,commerce,vehicle},schemas/{partner,commerce,vehicle,finance},services/{partners,sales,purchases,exchanges,vehicles,reports,vehicle_history},routers/{partners,vehicles,reports},utils/documents}.py`; `almotos-backend/tests/{test_models,test_domain,test_http_contract}.py`; `almotos-front/src/{types,lib/{api,masks,validations/schemas},components/forms/*,app/{contatos/*,clientes/*,relatorios,vendas,compras,trocas,motos,guia}}.tsx`; `docs/ai/CHANGELOG.md`; `SISTEMA_ALMOTOS_ATUAL.md`
- **Por que:** a PK em `partners.document` impedia contato sem CPF/CNPJ. `partners.id` passa a ser UUID; `document` fica UNIQUE NULLABLE (vários NULL ok no Postgres). Vínculos de venda/compra/troca/moto usam o UUID; documento repetido em outro id devolve 409. Painel: `/contatos/[id]`, selects por `partner.id`, form com documento opcional. A `004` derruba FKs Hibernate que ainda apontam a `partners.document` antes de trocar a PK (mesmo padrão da `001` em veículos). Catálogo/MCP sem PII (ADR-002). Schema só via Alembic (ADR-001); release já roda `alembic upgrade head`. Rollback da 004 só é seguro se nenhum contato sem documento tiver sido criado.

## 2026-09-10 — Edição no caixa, estorno no cancelamento de venda, editar contato na lista

- **Arquivos modificados:** `almotos-backend/src/almotos_backend/services/sales.py`; `almotos-backend/tests/test_domain.py`; `almotos-front/src/app/{fluxo-caixa,vendas,contatos}/page.tsx`; `docs/ai/CHANGELOG.md`
- **Por que:** o painel listava o caixa sem mutação, embora `PUT`/`DELETE /store-transactions` já existissem. Cancelar venda já persistia `CANCELLED`, mas `_cancel_payout_exits` só olhava categoria `REPASSE_PARCEIRO` e a UI de vendas ignorava `status` — o segundo clique falhava com 400. A listagem de contatos só tinha Detalhes; edição na lista reabre o form preenchido (CPF continua PK/obrigatório até a Fase 2 UUID).

## 2026-09-08 — Contatos, propriedade da moto e relatórios por parceiro

- **Arquivos modificados:** `almotos-backend/alembic/versions/003_ownership_and_sale_payout.py`; `almotos-backend/src/almotos_backend/{models/{enums,vehicle,commerce,finance},schemas/{vehicle,commerce,partner,finance},services/{vehicles,sales,purchases,partners,reports,vehicle_history},routers/{vehicles,sales,partners,reports}}.py`; `almotos-backend/tests/{test_domain,test_models,test_http_contract}.py`; `almotos-front/src/{types,lib/{api,validations/schemas},components/{forms/*,layout/app-sidebar},app/{contatos/*,clientes/*,motos/*,page,relatorios,guia}}.tsx`; `docs/ai/CHANGELOG.md`
- **Por que:** a aba Clientes engessava o cadastro; a mesma pessoa precisa comprar, vender e consignar. Motos passam a ter `OWN`/`THIRD_PARTY` + dono; venda de terceiro grava repasse e lucro da loja à mão (sem %). Relatórios somam esses campos. Catálogo/MCP continuam sem PII de dono (ADR-002). Schema só via Alembic (ADR-001).

## 2026-09-08 — Chatwoot: debounce 4s e fim do pacing Evolution

- **Arquivos modificados:** `almotos-ai-bot/app/{config,main}.py`; `almotos-ai-bot/app/routes/{chatwoot,evolution}.py`; `almotos-ai-bot/app/services/{message_buffer,reply_guard,chatwoot_chat_service,chatwoot_client,evolution_client,evolution_chat_service,whatsapp_service}.py`; `almotos-ai-bot/.env.example`; `almotos-ai-bot/RAILWAY.md`
- **Por que:** com a Meta Cloud API via Chatwoot, sleep/digitando/pacing proporcional só atrasavam a resposta. O webhook agora agrupa texto por `conversation_id` em memória (ADR-001: sem Postgres/Redis no bot), espera 4s e só dispara a IA se a geração do buffer ainda for a vigente — assim "tem foto?" + "da start 160" viram um único turno.

## 2026-09-08 — WhatsApp/Chatwoot: anexo de foto, preço antes do handoff, busca fuzzy

- **Arquivos modificados:** `almotos-ai-bot/app/services/{chatwoot_client,chatwoot_chat_service}.py`; `almotos-ai/src/{chat/system-prompt,tools/ai-tools,tools/search-inventory,tools/get-vehicle-photos,inventory/kotlin-client,contracts/public-vehicle,mcp/create-server}.ts`; `almotos-backend/src/almotos_backend/{services/vehicles,routers/public_vehicles}.py`; `almotos-backend/tests/{test_domain,test_http_contract}.py`
- **Por que:** o bot anunciava fotos em texto puro no Chatwoot (a imagem não saía no WhatsApp); "qual preço dela" virava handoff sem consultar `suggestedPrice`; `"honda start"` não casava com `"HONDA CG 160 START"` porque a busca exigia substring contínua. Fotos passam a `attachments[]` (URL pública baixada em multipart); o prompt/fallback obrigam buscar o preço cadastrado; a query do SoR e o `matchesSearch` usam tokens ILIKE (`honda` AND `start`).

## 2026-09-07 — Landing Instagram + catálogo em /estoque e multi-domínio

- **Arquivos modificados:** `almotos-catalog/src/app/{page.tsx,estoque/page.tsx,sitemap.ts,motos/[slug]/page.tsx,motos/[slug]/not-found.tsx,privacidade/page.tsx}`; `almotos-catalog/src/middleware.ts`; `almotos-catalog/src/lib/{routes.ts,api.ts,vehicle.ts}`; `almotos-catalog/src/components/{catalog-page.tsx,landing/*}`; `almotos-backend/src/almotos_backend/services/vehicles.py`
- **Por que:** o Instagram precisa de uma porta de entrada rápida (estilo Linktree) no apex `almotoscaruaru.com.br`, sem misturar com a vitrine. O catálogo público moveu para `/estoque`; o middleware faz rewrite de `catalogo.almotoscaruaru.com.br/` para essa rota no mesmo projeto Vercel. A busca `?q=` e as 3 motos recentes (SoR ordenado por `created_at` desc) reutilizam o card e o footer legais já existentes. Simulação de financiamento continua via WhatsApp (sem cálculo de parcela — ADR financeiro).

## 2026-09-04 — Catálogo: rodapé legal e /privacidade (LGPD)

- **Arquivos modificados:** `almotos-catalog/src/components/site-footer.tsx`; `almotos-catalog/src/app/privacidade/page.tsx`; `almotos-catalog/src/components/catalog-page.tsx`; `almotos-catalog/src/app/motos/[slug]/page.tsx`
- **Por que:** a vitrine pública precisa identificar o controlador (razão social, CNPJ, endereço) e deixar explícito que nome e telefone servem só a WhatsApp e simulação de financiamento.

## 2026-09-03 — Remove puxadinho de fluxo pessoal do admin

- **Arquivos modificados:** `almotos-front/src/app/fluxo-pessoal/page.tsx` (removido); `almotos-front/src/app/api/personal-finance/[...path]/route.ts` (removido); `almotos-front/src/lib/personal-finance.ts` (removido); `almotos-front/src/components/layout/app-sidebar.tsx`; `almotos-front/.env.example`; `.gitignore`
- **Por que:** caixa pessoal não entra no monorepo nem no painel da loja. O app vive num repositório Git próprio (`personal-finance/`, gitignored aqui) e sobe sozinho no Railway.

## 2026-09-01 — WhatsApp: presença 'digitando', leitura e pacing proporcional

- **Arquivos modificados:** `almotos-ai-bot/app/services/{evolution_client,reply_guard,chatwoot_client,chatwoot_chat_service,evolution_chat_service}.py`; `almotos-ai-bot/app/models/chatwoot.py`; `almotos-ai-bot/app/config.py`; `almotos-ai-bot/.env.example`; `almotos-ai-bot/RAILWAY.md`
- **Por que:** a Meta ainda via o padrão de bot (resposta sem ler, sem 'digitando…', intervalo fixo). O bot agora marca a mensagem como lida, dispara `sendPresence` (composing) proporcional ao tamanho do texto, espera 1–3s como se estivesse lendo e só então envia. Think/min-reply sobem para 6s/8s com jitter maior. Presence/read falhos não bloqueiam o envio.

## 2026-09-01 — WhatsApp: anti-loop (eco/agente/duplo webhook) + pacing obrigatório

- **Arquivos modificados:** `almotos-ai-bot/app/services/{reply_guard,evolution_client,chatwoot_client,chatwoot_chat_service,whatsapp_service}.py`; `almotos-ai-bot/app/routes/{chatwoot,evolution}.py`; `almotos-ai-bot/app/models/{chatwoot,evolution}.py`; `almotos-ai-bot/app/config.py`; `almotos-ai-bot/.env.example`; `almotos-ai-bot/RAILWAY.md`
- **Por que:** o mesmo "oi" gerava 3 respostas: webhook Chatwoot + webhook Evolution + eco do `sendText` da Evolution (o Chatwoot via como incoming). Agentes `sender.type=user` também disparavam a IA. Agora: 1) inbound Evolution é ignorado se o Chatwoot está configurado; 2) ignora fromMe/outgoing/agente; 3) dedup por contato+texto; 4) texto do Chatwoot volta a sair só como outgoing da caixa; 5) todo envio ao WhatsApp (incluindo fallback de erro) passa por `pace()` — mínimo 5s até a 1ª resposta e 6s entre envios, com jitter.

## 2026-09-01 — WhatsApp/Chatwoot: handoff na mesma conversa, sem preview, fotos únicas

- **Arquivos modificados:** `almotos-ai/src/chat/{system-prompt,runtime,whatsapp-format}.ts`; `almotos-ai/src/tools/{handoff-to-seller,get-vehicle-photos,ai-tools}.ts`; `almotos-ai/src/mcp/create-server.ts`; `almotos-ai-bot/app/services/{evolution_client,chatwoot_client,chatwoot_chat_service,evolution_chat_service,chat_service,whatsapp_format,almotos_ai_client}.py`; `almotos-ai-bot/app/models/chatwoot.py`; `almotos-catalog/src/components/assistant/tool-renderers.tsx`
- **Por que:** o bot mandava `wa.me` para outro número em vez de passar o Chatwoot na mesma linha; Markdown `[texto](url)` e preview de link poluíam o WhatsApp; `getVehiclePhotos` podia devolver a mesma foto várias vezes (cadastro duplicado ou merge). Handoff agora abre a conversa no Chatwoot (`status: open` + nota privada) e o texto do cliente sai pela Evolution com `linkPreview: false`. Fotos são URLs distintas, sem preencher até 3.

## 2026-09-01 — Evolution webhook: apikey do header/body + auth inbound não-estrita

- **Arquivos modificados:** `almotos-ai-bot/app/{config.py,routes/evolution.py,models/evolution.py}`; `almotos-ai-bot/.env.example`; `almotos-ai-bot/RAILWAY.md`; `almotos-ai-bot/railway-variables.json`
- **Por que:** o webhook rejeitava com 401 porque comparava só `body.apikey or header` contra `EVOLUTION_API_KEY`. A Evolution coloca o **token da instância** no body e o header `apikey` (ou `Authorization`) costuma ser a chave global — o body ganhava e o header correto era ignorado. Agora aceita `apikey` / `x-api-key` / `Authorization` / body (qualquer um). `EVOLUTION_WEBHOOK_AUTH_REQUIRED` padrão `false` processa mesmo em mismatch (e2e); `true` volta o 401.

## 2026-09-01 — WhatsApp: respostas humanizadas, máx. 3 motos + CTA híbrida

- **Arquivos modificados:** `almotos-ai/src/chat/{system-prompt,runtime}.ts`; `almotos-ai/src/tools/ai-tools.ts`
- **Por que:** o bot listava estoque como dump chave-valor (`Tags: X, Y`) e despejava até 8 motos numa mensagem. O system prompt do orquestrador (ADR-003; o FastAPI é thin client) passa a limitar 3 itens por turno, transformar tags em frase de venda, colocar o `catalogUrl` em texto puro no fim de cada item e, se houver mais matches, encerrar com CTA híbrida (continuar no chat ou abrir o catálogo). `maxTokens` do canal não-stream sobe de 600 para 800 para a CTA não ser cortada.

## 2026-09-01 — WhatsApp: texto puro + mídia via Evolution `/message/sendMedia`

- **Arquivos modificados:** `almotos-ai/src/chat/{system-prompt,runtime,whatsapp-format}.ts`; `almotos-ai-bot/app/{config,main}.py`; `app/models/{chatwoot,evolution}.py`; `app/routes/{evolution,__init__,chatwoot}.py`; `app/services/{whatsapp_format,evolution_client,evolution_chat_service,chatwoot_chat_service,chat_service,whatsapp_service}.py`; `almotos-ai-bot/.env.example`; `RAILWAY.md`
- **Por que:** o WhatsApp não renderiza `[texto](url)` nem `![foto](url)`. O orquestrador sanitiza o canal `whatsapp` (URL visível em texto puro; fotos extraídas). O bot envia imagens pelo endpoint de mídia da Evolution em vez de colar o S3 no corpo. O webhook `/webhook/evolution` diferencia texto de mídia e lê `remoteJid` (e `remoteJidAlt`) de forma estável.

## 2026-08-25 — FIPE completa, usuários internos e UX de motos/catálogo

- **Arquivos modificados:** `almotos-backend` (`/fipe/anos`, `/fipe/consulta`, CRUD `/users`, `PATCH /api/auth/me/password`, middleware JWT só libera `POST /api/auth/login`); `almotos-front` (ficha da moto sem modal gigante, preço/km/tags/fotos, `/consulta-fipe`, `/configuracoes`); `almotos-catalog` (CTA “Tenho interesse”, tipografia DM Sans no nome/preço); `almotos-ai` (copy MCP deixa de dizer “sem preço”).
- **Por que:** o valor FIPE da Brasil API já era buscado e descartado; o admin precisava da referência (e de uma consulta avulsa) sem gravar tabela no veículo. Gestão de usuários internos não existia e `/api/auth/*` inteiro era público. A vitrine já mostrava preço, então o botão “Consultar preço” e a Syne no valor atrapalhavam a leitura; a edição em modal duplicava fotos/publicação.

## 2026-08-23 — Bot Chatwoot: pausa humana de 4s antes da resposta

- **Arquivos modificados:** `almotos-ai-bot/app/routes/chatwoot.py`
- **Por que:** respostas instantâneas via Evolution/WhatsApp estavam marcando a sessão como automatizada (`401 device_removed`). O ACK do webhook continua imediato (`BackgroundTasks`); `await asyncio.sleep(4)` roda só no worker, antes de chamar o `almotos-ai` e devolver a mensagem ao Chatwoot.

## 2026-08-21 — Cancelar venda realmente persiste (commit após autoflush)

- **Arquivos modificados:** `almotos-backend/src/almotos_backend/db.py`; `almotos-backend/tests/test_session_commit.py`; `almotos-front/src/app/vendas/page.tsx`
- **Por que:** `get_session` só commitava se `session.dirty/new` tivesse itens. `cancel_sale` termina em `_to_out` (autoflush), as coleções ficam vazias, o FastAPI devolve 204 e o Postgres faz rollback — toast de sucesso, venda continua ACTIVE e a moto não volta ao estoque. O commit passou a ser incondicional no sucesso do request.

## 2026-08-21 — Catálogo: fotos novas do S3 não quebram no next/image

- **Arquivos modificados:** `almotos-catalog/src/components/ui/catalog-image.tsx`; `almotos-catalog/src/components/{vehicle-card,vehicle-gallery,assistant/tool-renderers}.tsx`; `almotos-catalog/next.config.mjs`
- **Por que:** o FastAPI grava URL regional (`bucket.s3.{region}.amazonaws.com`). O admin usa `<img>` direto; o catálogo passava pelo otimizador da Vercel, que rejeita esse hostname (fotos antigas no formato `bucket.s3.amazonaws.com` continuavam ok). Remote http(s) agora carrega sem otimizador, como o admin.

## 2026-08-20 — FIPE, preço sugerido, tags e máscara BRL

- **Arquivos modificados:** `almotos-backend` (Alembic `002_vehicle_fipe_price_tags`, models/schemas/services/routers de veículos, FIPE e tags); `almotos-front` (form de veículo, autocomplete FIPE, TagInput, CurrencyInput); `almotos-ai` (contrato público, `searchInventory`, system prompt); `almotos-catalog` (preço sugerido e tags públicas na vitrine)
- **Por que:** o SoR passa a persistir `codigo_fipe` (nullable), `suggested_price` e tags reutilizáveis com visibilidade INTERNAL/PUBLIC (`tags` + `vehicle_tags`). A Brasil API é proxy autenticado com timeout — se cair, o cadastro segue com modelo livre e FIPE nulo. O catálogo público e a IA só veem preço sugerido e tags públicas; tags internas ficam no admin. A IA cita o preço cadastrado, sem calcular desconto.

## 2026-08-20 — Catálogo e admin: acento vermelho + tema claro/escuro

- **Arquivos modificados:** `almotos-catalog/src/app/{globals.css,layout.tsx}`; `almotos-catalog/src/{lib/theme.ts,components/theme-*.tsx,components/site-header.tsx}`; `almotos-front/src/app/{globals.css,layout.tsx,login/page.tsx}`; `almotos-front/src/{lib/theme.ts,components/theme-*.tsx,components/themed-toaster.tsx,components/layout/app-sidebar.tsx}`
- **Por que:** o acento de marca passou de laranja (`#ff6a2b`) para o vermelho da logo (`#eb0b0b`). Os dois fronts passam a seguir `prefers-color-scheme` (default `system`) e expõem um botão Sistema/Claro/Escuro, persistido em `localStorage` (`almotos-theme`), sem `next-themes`.

## 2026-08-20 — Admin: proxy não dispara `Invalid URL` com base malformada

- **Arquivos modificados:** `almotos-front/src/app/api/proxy/[...path]/route.ts`
- **Por que:** `new URL(path, base)` estoura TypeError se `NEXT_PUBLIC_API_URL` vier relativa, só `https://`, ou sem hostname — o SoR nunca é chamado. O proxy passa a validar a origem (prioridade `BACKEND_URL`) e montar o path em cima de `parsed.origin`.

## 2026-08-20 — Admin: identidade do catálogo + edição de veículo (placa)

- **Arquivos modificados:** `almotos-front/src/app/**`; `almotos-front/src/components/ui/**`; `almotos-front/src/components/forms/form-veiculo.tsx`; `almotos-front/src/components/layout/**`; `almotos-front/tailwind.config.ts`; `almotos-front/src/lib/validations/schemas.ts`
- **Por que:** o SoR já aceita `PUT /vehicles/{placaAtual}` com placa nova no body (UUID interno). O painel passou a expor essa edição e adotou os tokens do catálogo (canvas/brand, DM Sans + Syne só no H1), sem copiar o layout de vitrine — input `rounded-xl`, botão pílula, laranja só em CTA e nav ativo.

## 2026-08-20 — CI: credencial no `git submodule update`

- **Arquivos modificados:** `.github/workflows/ci-cd.yml`
- **Por que:** o clone do submodule não usa o extraheader local do `actions/checkout`. Sem token, o Git pede usuário no runner (`could not read Username for 'https://github.com'`). O step passa a autenticar com `GH_PAT` via `url.*.insteadOf` e limpa o config depois.

## 2026-08-20 — PK UUID em `vehicles`; placa vira UNIQUE

- **Arquivos modificados:** `almotos-backend/alembic/**`; `almotos-backend/src/almotos_backend/models/{vehicle,commerce,finance,base}.py`; `services/{vehicles,purchases,sales,exchanges,costs,vehicle_history,movements}.py`; `routers/vehicles.py`; `tests/**`; `Dockerfile`; `railway.json`; `almotos-front/src/lib/api.ts`; `docs/ai/CLAUDE.md` (ADR-001)
- **Por que:** a placa como PK espalhava FKs varchar e impedia correção de placa. `vehicles.id` UUID passa a ser a PK; filhas apontam para esse id. Lookup HTTP continua por placa (`GET/PUT /vehicles/{placa}`). Alembic aplica o DDL no release; o app **MUST NOT** rodar upgrade/`create_all` no startup.

## 2026-08-20 — CI: checkout de um submodule por job

- **Arquivos modificados:** `.github/workflows/ci-cd.yml`
- **Por que:** `submodules: recursive` clonava todos os filhos. Fine-grained `GH_PAT` sem `almotos-backend` na allowlist devolve 403 (`Write access to repository not granted`) e derruba também o CI do bot/front. Cada job agora faz `git submodule update --init` só da pasta que usa.

## 2026-08-20 — Bot: webhook Chatwoot (caixa omnichannel)

- **Arquivos modificados:** `almotos-ai-bot/app/models/chatwoot.py`; `app/routes/chatwoot.py`; `app/services/chatwoot_client.py`; `app/services/chatwoot_chat_service.py`; `app/config.py`; `app/main.py`; `docs/ai/CLAUDE.md`
- **Por que:** o Chatwoot passou a ser a inbox; o bot deixa de falar direto com a Cloud API da Meta no caminho novo. Webhook `POST /webhook/chatwoot` ignora `outgoing` e eventos ≠ `message_created` (anti-loop). Resposta sai via API Chatwoot; a IA continua só no `almotos-ai` (ADR-003).

## 2026-08-20 — Tutoriais e notas temporárias em `docs/scratch`

- **Arquivos modificados:** `.gitignore`; `.cursor/rules/docs-scratch.mdc`; `README.md`; `docs/ai/` (só `CLAUDE.md` e `CHANGELOG.md` permanecem)
- **Por que:** tutoriais, planos e dumps de design não entram no git. Pasta local `docs/scratch/` (ignorada). Agentes seguem a regra Cursor `docs-scratch`.

## 2026-08-20 — Tutorial de submódulos: só no pai + recuperação

- **Arquivos modificados:** `docs/ai/TUTORIAL_SUBMODULOS.md`
- **Por que:** `git submodule add` dentro de `almotos-front` aninha o SoR no painel. O tutorial agora manda conferir o cwd, atualizar ponteiro após amend, e limpar config + cache em `.git/modules/...` se o add rodou no filho.

## 2026-08-20 — Kotlin sai do monorepo; CI/CD e submodule do SoR FastAPI

- **Arquivos modificados:** `.github/workflows/ci-cd.yml`; `.gitmodules`; `README.md`; `docs/ai/TUTORIAL_SUBMODULOS.md`; `docs/ai/CLAUDE.md`; `almotos-backend/docker-compose.yml`
- **Por que:** o SoR em produção já é o FastAPI. O pai deixa de clonar/buildar o Kotlin; `almotos-backend` vira submodule como os outros produtos. Compose de Postgres local muda para a pasta do FastAPI. Tutorial em `docs/ai/TUTORIAL_SUBMODULOS.md`.

## 2026-08-20 — Fase 10: cutover SoR Kotlin → FastAPI (produção)

- **Arquivos modificados:** `docs/ai/CLAUDE.md` (ADR-001); `docs/ai/PLANO_MIGRACAO_KOTLIN_FASTAPI.md`; `README.md`; `docs/ai/GUIA_NAVEGACAO_CODIGO.md`; `docs/ai/SYSTEM_DESIGN_FDE.md`
- **Por que:** o FastAPI (`almotos-backend`) assumiu o Postgres e o domínio `api.almotoscaruaru.com.br`. O Kotlin fica em standby para rollback. `almotos-ai` continua sem JDBC; o contrato HTTP (JWT, catálogo público, painel) não muda. Schema intocado (zero DDL).

## 2026-08-20 — Fases 3–9: API FastAPI completa (sem cutover)

- **Arquivos modificados:** `almotos-backend/**`; `tests/test_domain.py`; `tests/test_http_contract.py`; `.github/workflows/ci-cd.yml`; `docs/ai/PLANO_MIGRACAO_KOTLIN_FASTAPI.md`
- **Por que:** portar o contrato HTTP do SoR Kotlin (veículos, catálogo público, S3, parceiros, compra/venda/troca, custos, caixa, relatórios) para FastAPI sem DDL. Produção continua no Kotlin (ADR-001) até a Fase 10.

## 2026-08-20 — Fase 2: ORM (schema existente) + login JWT

- **Arquivos modificados:** `almotos-backend/src/almotos_backend/models/**`; `security/**`; `routers/auth.py`; `services/auth.py`; `schemas/auth.py`; `tests/test_auth.py`; `tests/test_jwt.py`; `docs/ai/PLANO_MIGRACAO_KOTLIN_FASTAPI.md`
- **Por que:** mapear as tabelas do Postgres sem DDL; autenticar com o mesmo JWT do Kotlin (HS256 + SHA-256 do secret) e BCrypt `$2a$`, para dual-run sem deslogar. O Kotlin permanece o writer até o cutover (ADR-001).

## 2026-08-20 — Fase 1: esqueleto FastAPI do SoR (`almotos-backend`)

- **Arquivos modificados:** `almotos-backend/**`; `docs/ai/PLANO_MIGRACAO_KOTLIN_FASTAPI.md`; `.gitignore`
- **Por que:** iniciar a migração Kotlin → FastAPI com app, Settings, engine async (`SELECT 1`), CORS, `/health` e exception handlers, **sem** `create_all`/Alembic. O Kotlin permanece o único writer do Postgres (ADR-001) até o cutover.

## 2026-08-17 — Chat web: texto curto + Generative UI (sem dump Markdown)

- **Arquivos modificados:** `almotos-ai/src/chat/system-prompt.ts`; `almotos-catalog/src/components/assistant/assistant-widget.tsx`
- **Por que:** O modelo reescrevia o estoque em Markdown (`![foto]`, listas, `catalogUrl`) e o widget pintava a string crua, colapsando quebras. O canal site agora proíbe esse dump; a UI esconde o parágrafo se a tool já renderizou cards/fotos/handoff. Contrato das tools não muda (ADR-003).

## 2026-08-15 — Pipeline CI/CD no repositório pai (GitHub Actions)

- **Arquivos modificados:** `.github/workflows/ci-cd.yml`
- **Por que:** O monorepo passou a orquestrar CI/CD condicional por submodule (paths-filter), com CD na ordem Kotlin → `almotos-ai` → front/catálogo/bot, para não publicar clientes MCP antes do SoR/ACL. Secrets de Vercel/Railway ficam no GitHub; variáveis de runtime (`OPENAI_API_KEY`, `ALMOTOS_AI_URL`, etc.) continuam nos painéis de deploy, não na pipeline.

## 2026-08-15 — README do monorepo alinhado ao MCP e aos 5 submódulos

- **Arquivos modificados:** `README.md`
- **Por que:** O README precisava descrever o fluxo real (catálogo/bot → `almotos-ai` → Kotlin; admin fora do MCP), portas, env corretas (`ALMOTOS_AI_URL`, sem `NEXT_PUBLIC_API_BASE_URL`) e o GET público aditivo, para onboarding e operação sem reler o changelog.

## 2026-08-15 — Checklist de variáveis pós-MCP (catálogo 502)

- **Arquivos modificados:** `docs/ai/ENV_CHECKLIST.md`, `DEPLOY_PROD.local.md`
- **Por que:** O catálogo em produção devolve 502 `fetch failed` porque o BFF passou a ler `ALMOTOS_AI_URL` / `KOTLIN_BASE_URL`, enquanto a Vercel ainda tem `NEXT_PUBLIC_API_BASE_URL` (nome antigo, não lido). O Kotlin responde 200; o gap é normalização de env entre os 5 serviços. O checklist lista, por painel, o que manter, adicionar, apagar e como validar com curl.

## 2026-08-15 — Adequação dos submódulos ao MCP (API aditiva, thin clients)

- **Arquivos modificados:** `vehicle-sales-manager-v2-kotlin` (`PublicVehicleController`, `VehicleService`, `VehicleRepository`); `almotos-ai` (`kotlin-client.ts`, `search-inventory.ts`, `railway.json`); `almotos-catalog` (`src/lib/catalog.ts`); `almotos-front` (`src/lib/api.ts`); `almotos-ai-bot` (thin client `/v1/chat`, remoção de `openai_service`/`vehicles_api`); `.gitignore`
- **Por que:** O GET público do SoR passou a aceitar filtros opcionais (`brand`, `maxKm`, `yearMin`) e `Cache-Control`, sem mudar o JSON. O MCP encaminha esses params e não cacheia falha do Kotlin. Catálogo exige `ALMOTOS_AI_URL` em produção (ADR-003). Admin passou a usar `GET /vehicles/{placa}` já existente. Bot deixou de chamar OpenAI/Kotlin. Estratégia de go-live ficou em `DEPLOY_PROD.local.md` (fora do git).

## 2026-08-15 — README do monorepo alinhado aos 5 submódulos

- **Arquivos modificados:** `README.md`
- **Por que:** O README ainda descrevia só Kotlin + `almotos-front` e apontava para guias removidos (`SUBMODULES_GUIDE.md`, `VERCEL_RAILWAY_ATUALIZADO.md`). Passou a documentar catálogo, orquestrador MCP, bot WhatsApp, o fluxo de dados obrigatório e o clone com `--recurse-submodules`.

## 2026-08-15 — Isolamento do orquestrador AI (MCP) e governança RFC 2119

- **Arquivos modificados:** `CLAUDE.md`, `docs/ai/CHANGELOG.md`
- **Por que:** A inteligência do produto foi isolada em `almotos-ai` (MCP Server em Node.js/TypeScript) como Anti-Corruption Layer, para que catálogo e WhatsApp sejam thin clients e o Kotlin permaneça o único System of Record. O `CLAUDE.md` passou a ser o documento canônico de guardrails, com palavras-chave RFC 2119, para impedir que agentes violem persistência, PII ou lógica de LLM fora do orquestrador.
