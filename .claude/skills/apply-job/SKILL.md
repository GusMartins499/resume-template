---
name: apply-job
description: Prepara e preenche uma candidatura a partir de um link ou descrição de vaga — currículo adaptado (.tex + PDF), análise de match, carta/mensagem ao recrutador, preenchimento do formulário no navegador e registro no kanban do homelab, além de follow-ups para respostas genéricas ou sem retorno. Use quando o usuário mandar uma vaga e pedir para se candidatar, aplicar, preparar candidatura ou "aplica nessa vaga", e quando pedir para fazer follow-ups ou ver o andamento das candidaturas.
---

# Apply Job

**Objetivo:** do link da vaga até o formulário preenchido, com o usuário revisando e clicando em enviar. Tudo que é gerado fica em `applications/` (ignorado pelo git — nunca commitar nem publicar).

## Fontes

- Currículos base: `resumes/pt-br/curriculo.tex` (vagas no Brasil / em português) e `resumes/en/resume.tex` (vagas internacionais / em inglês). Escolha pelo idioma da vaga.
- Regras de escrita e adaptação: `skills/create-resume/references/writing-guide.md` e `skills/tailor-resume/SKILL.md` — siga-as.
- Compilação: `skills/build-pdf/scripts/build.sh <arquivo.tex>` (precisa de `tectonic`, `latexmk` ou `pdflatex`; se não houver, avise e pergunte antes de instalar).

## Fluxo

1. **Ler a vaga.** Abra o link no navegador e extraia: empresa, cargo, local/modelo, idioma, requisitos obrigatórios e desejáveis, e como se candidatar (formulário próprio, Gupy, Greenhouse, Lever, LinkedIn etc.). Se o usuário colou só o texto, use o texto.
2. **Criar a pasta** `applications/<AAAA-MM-DD>-<empresa>-<cargo>/` (slug minúsculo, com hífens) e salvar `job.md` com a descrição da vaga e o link.
3. **Match.** Mostre a tabela do `tailor-resume` (Requisito | Evidência no currículo | Status). Para cada ❌ ou ⚠️, pergunte se há experiência real a acrescentar. **Nunca inventar** empresa, data, número ou skill.
4. **Currículo adaptado.** Copie o base para a pasta como `resume-<empresa>.tex` ou `curriculo-<empresa>.tex`, reordene e reescreva usando os termos da vaga onde forem verdadeiros, mantendo uma página. Compile com `build.sh` e confirme `Pages: 1`.
5. **Carta / mensagem.** Escreva `cover-letter.md` (3 parágrafos curtos, no idioma da vaga) e `recruiter-message.md` (até ~300 caracteres, para LinkedIn). Baseie-se só em fatos do currículo.
6. **Respostas do formulário.** Se o formulário tiver perguntas abertas, rascunhe as respostas em `answers.md` e mostre ao usuário antes de preencher. Pretensão salarial, disponibilidade, visto e dados que não estão no currículo: **pergunte**, nunca suponha.
7. **Preencher.** Com o OK do usuário, preencha o formulário no navegador com os dados do currículo e anexe o PDF gerado. Pare antes de clicar em enviar: mostre um resumo do que foi preenchido e peça para o usuário revisar e enviar ele mesmo (ou confirmar explicitamente o envio).
   - Não digitar senhas nem criar contas: se o site exigir login/cadastro, peça para o usuário fazer.
   - Não resolver CAPTCHA.
   - Não usar automação em massa (Easy Apply em lote, scripts contra a API do LinkedIn etc.) — uma vaga por vez, com revisão.
8. **Registrar no kanban** só depois que o usuário confirmar que enviou. O kanban roda no homelab (`https://home-lab.tailb8c929.ts.net:5443`, só tailnet) e o n8n acompanha o Gmail às 9h e às 16h a partir desses dados:

   ```bash
   curl -sS -X POST https://home-lab.tailb8c929.ts.net:5443/api/applications \
     -H 'Content-Type: application/json' \
     -d '{"company":"Acme","role":"Backend Engineer","url":"https://…","platform":"Greenhouse","language":"en","domains":["acme.com"],"match":"Node ✅ · Filas ✅ · AWS ❌","folder":"applications/2026-12-03-acme-backend-engineer"}'
   ```

   - `domains`: domínios de onde a empresa manda e-mail (site da empresa, domínio do recrutador). Sem isso, só e-mails das plataformas (Gupy, Greenhouse…) que citam a empresa, ou e-mails com o nome da empresa no assunto, são associados.
   - `company`: o nome como aparece nos e-mails (ex.: "Nubank", não "Nu Pagamentos S.A.").
   - Salve o `id` devolvido em `applications/<pasta>/kanban-id`.
   - Se a API não responder, avise o usuário (provável Tailscale desconectado) e não registre em outro lugar.

## Follow-ups

Quando o usuário pedir "faz os follow-ups" (ou similar):

1. `GET /api/applications` e filtre `needsFollowUp: true` sem `followUp` preenchido. Cards com `needsReview: true` também merecem um olhar: mostre o último e-mail e pergunte como classificar.
2. Para cada vaga, leia `applications/<pasta>/job.md` e o currículo adaptado. Escreva um follow-up curto e específico (no idioma da vaga): uma conquista concreta do currículo que responde a um requisito da vaga e uma pergunta objetiva sobre o processo. Nada de "gostaria de saber se há novidades" genérico; nada inventado.
3. Mostre os rascunhos ao usuário. Com o OK, grave cada um com `PATCH /api/applications/<id>` `{"followUp":"…"}` e, se houver e-mail de recrutador nos eventos, crie um **rascunho** no Gmail respondendo à thread. Nunca enviar.

Mudanças manuais de status: `PATCH /api/applications/<id>` com `{"status":"applied|generic|positive|negative"}`; `{"needsReview":false}` limpa o alerta.

## Ao final

Resuma: arquivos gerados, o que mudou no currículo, gaps que restaram e 2–3 pontos para o usuário preparar para a entrevista por causa desses gaps.
