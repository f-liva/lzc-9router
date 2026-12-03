# syntax=docker/dockerfile:1.7
# 9router costruito dal NOSTRO fork, non dall'immagine upstream: il branch `lzc`
# di f-liva/9router e' la release upstream v0.5.123 piu' i cinque fix che upstream
# non ha (ancora) assorbito:
#   #3683  il path Claude su forced-SSE->JSON
#   #3693  l'echo del modello richiesto invece di quello del provider
#   #4078  la strategia cache-affinity che pinna una conversazione su un account
#   (no PR) shouldTreatAsNonStreaming(), vedi sotto
#   #4695  parseClaudeSSEToMessage(), vedi sotto
#
# AGGIORNATO IL 03/12/2026 a v0.5.123 (commit 5ae63d22) con un merge della
# release dentro il vecchio lzc invece di rifare i merge dei singoli branch:
# zero conflitti, perche' quelli risolti per la .119 restano risolti. Si puo'
# fare cosi' finche' upstream non tocca i file dei nostri fix; se il merge
# confligge, tornare alla procedura della skill (un merge per branch).
# VERIFICATO IL 19/11/2026 su v0.5.119 (commit 1855aa44, package.json ancora a
# 0.5.116: fa fede il subject del commit di release `# v0.X.YY (data)`, i tag
# spesso mancano). Nessuna delle nostre PR e' stata mergiata, ma la #3683 e'
# assorbita a META': upstream ha spostato openAICompletionToClaudeMessage in
# open-sse/translator/concerns/claudeMessage.js e converte a Claude anche il path
# codex/Responses di handleForcedSSEToJson. Risoluzione adottata: il nostro
# modulo completionToClaude.js e responsesToClaudeMessage() sono ELIMINATI; nel
# modulo upstream restano solo i nostri due pezzi, il parametro `requestModel`
# (echo del modello richiesto) e `content: []` sulle completion vuote. Upstream
# (#4789) ha scelto il blocco `{type:"text",text:""}`: lo rifiutiamo perche'
# il client lo rimanda indietro e Anthropic risponde 400 "text content blocks
# must be non-empty", e il loro test in claude-forced-sse-json.test.js e'
# adeguato di conseguenza. Controllo dopo ogni merge:
# `git grep -c 'function openAICompletionToClaudeMessage'` = 1 sola definizione.
#
# Gli altri cinque fix nostri sono stati ASSORBITI da upstream entro v0.5.75
# e non vanno piu' riapplicati: server_tool_use con id estraneo,
# cache_control su tool defer_loading, marker [1m] del contesto 1M, systemPrompt
# top-level che kiro.dev rifiuta, beta flag Anthropic sui provider-node
# anthropic-compatible. Prima di ogni upgrade si ricontrolla quali PR risultano
# ancora aperte: quelle chiuse sono gia' dentro la tag.
#
# Quinto fix nostro (09/10/2026, PR #4695 aperta il 09/10/2026), scoperto verificando
# il quarto: shouldTreatAsNonStreaming instradava correttamente al path
# non-streaming, ma quel path parsava il body con parseSSEToOpenAIResponse, che
# legge `choices[].delta` — forma che l'SSE Anthropic non ha mai. Un upstream
# Claude restituiva quindi 200 con `content: ""` e `usage: {}` ai client OpenAI
# che omettono `stream` (Nextcloud integration_openai). parseClaudeSSEToMessage()
# in open-sse/handlers/chatCore/claudeSSEToMessage.js ricostruisce l'Anthropic
# Message dagli eventi, cosi' la traduzione targetFormat->sourceFormat a valle
# resta quella normale. Controprova: /v1/chat/completions senza `stream` deve
# rispondere con contenuto non vuoto, non solo /v1/messages.
#
# Quarto fix nostro (08/10/2026, non ancora in PR upstream): chatCore
# default-streaming guess (stream non impostato dal client -> stream=true)
# combinato con un provider che risponde comunque in application/json rompeva
# i client OpenAI "piatti" (es. Nextcloud integration_openai) che non
# decodificano mai SSE. shouldTreatAsNonStreaming() in nonStreamingHandler.js
# reindirizza quel caso specifico al path non-streaming gia' corretto.
#
# Regola: niente patch a valle sul bundle compilato — il fix sta nel sorgente.
ARG NODE_IMAGE=node:22-alpine
ARG NINEROUTER_REPO=https://github.com/f-liva/9router.git
# Pin sul commit, non sul branch: build riproducibile.
ARG NINEROUTER_REF=58a4c3fd0b3b407190af02ecfd6a826c597e0e4d

FROM ${NODE_IMAGE} AS builder
ARG NINEROUTER_REPO
ARG NINEROUTER_REF
WORKDIR /app
RUN apk --no-cache upgrade && apk --no-cache add git python3 make g++ linux-headers
RUN git init -q . && git remote add origin "${NINEROUTER_REPO}" && \
    git fetch -q --depth 1 origin "${NINEROUTER_REF}" && git checkout -q FETCH_HEAD
RUN --mount=type=cache,target=/root/.npm npm install
ENV NEXT_TELEMETRY_DISABLED=1
RUN npm run build

FROM ${NODE_IMAGE} AS runner
WORKDIR /app

LABEL org.opencontainers.image.title="9router"

ENV NODE_ENV=production
ENV PORT=20128
ENV HOSTNAME=0.0.0.0
ENV NEXT_TELEMETRY_DISABLED=1
ENV DATA_DIR=/app/data

# Stesso set di COPY dell'upstream: il tracing di Next omette file fratelli.
COPY --from=builder /app/public ./public
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/custom-server.js ./custom-server.js
COPY --from=builder /app/open-sse ./open-sse
COPY --from=builder /app/src/mitm ./src/mitm
COPY --from=builder /app/node_modules/node-forge ./node_modules/node-forge
COPY --from=builder /app/node_modules/next ./node_modules/next
COPY --from=builder /app/node_modules/sql.js ./node_modules/sql.js

RUN mkdir -p /app/data && chown -R node:node /app && \
    mkdir -p /app/data-home && chown node:node /app/data-home && \
    ln -sf /app/data-home /root/.9router 2>/dev/null || true

RUN apk --no-cache upgrade && apk --no-cache add su-exec wget

COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh

EXPOSE 20128

HEALTHCHECK --interval=60s --timeout=10s --start-period=60s --retries=3 \
  CMD wget -q -O /dev/null http://127.0.0.1:20128/api/health || exit 1

ENTRYPOINT ["/entrypoint.sh"]
CMD ["node", "custom-server.js"]
