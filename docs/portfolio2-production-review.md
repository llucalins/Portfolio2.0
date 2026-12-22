# Revisão Portfolio2.0 — 22/12/2026

## Resumo e escopo

Candidata local de produção para a branch `feat/monte-sinai-portfolio`. A descrição do Memorial Monte Sinai agora registra a entrega comercial em produção, sem projeto duplicado nem alteração de URL. O currículo PT/EN registra a contribuição técnica e a entrega em 2026. As dependências com avisos conhecidos foram atualizadas de forma direcionada. Nenhum push, merge, deploy ou ajuste de domínio/infraestrutura foi executado.

## Fases e critérios

1. **Posicionamento:** título Full Stack/TypeScript/IA, resumo, competências e vínculos PT/EN conferidos; sem mudança necessária.
2. **Projetos:** Memorial preservado no grupo freelancer, texto oficial PT e tradução EN atualizados, stack e URL preservados. Outros projetos revisados sem novos fatos ou reclassificações.
3. **Currículos:** contribuição PT/EN atualizada; PDFs gerados pelo mecanismo existente. Duas páginas A4 por idioma; texto integral e links confirmados por PyMuPDF, pdfminer.six e pdftotext.
4. **UI:** screenshots do card em 1440 e 390 px inspecionados; layout e hierarquia estáveis. Sem correção CSS justificada.
5. **Revisão técnica:** diff, dados compartilhados, URLs e verificadores revisados; expectativa antiga de três responsabilidades do vínculo de instrutor corrigida no teste.
6. **Simplificação:** nenhuma abstração ou duplicação nova identificada; nenhuma refatoração aplicada.
7. **Acessibilidade:** axe-core 4.13.0 em Chromium/Playwright nas rotas principais PT/EN sem violações; menu mobile com foco, isolamento do fundo e Escape verificados. O contraste do ícone decorativo do botão “voltar ao topo” ficou inconclusivo pelo axe. Leitor de tela dedicado, cores forçadas e auditoria WCAG completa não foram executados.
8. **Performance:** build inicial JS 307,52 kB / 96,81 kB gzip; final 323,42 kB / 102,57 kB gzip. CSS estável em 27,13 kB / 5,62 kB gzip. A diferença de 5,76 kB gzip decorre da atualização de segurança do roteador. Sem otimização especulativa; Core Web Vitals de campo não disponíveis nesta revisão.
9. **Segurança:** `npm audit` inicial: avisos em Vite e React Router; após atualização direcionada para Vite 8.3.7 e React Router 7.18.8: zero vulnerabilidades reportadas. `npm ci --ignore-scripts --offline` passou. Links externos usam `noopener noreferrer`; API GitHub pública tem timeout e fallback local. A resposta HTTP da hospedagem atual exibiu HSTS, mas não exibiu CSP, `X-Content-Type-Options`, `X-Frame-Options` ou `Referrer-Policy` na consulta realizada. Configuração de publicação ficou intocada conforme restrição.
10. **Navegador:** Playwright verificou home, experiência, currículo, contato, rota inexistente, PT/EN, desktop/mobile, GitHub normal/falha, downloads e links dos PDFs, sem erros de página ou falhas de rede locais. Verificações adicionais nas larguras 320, 390, 768, 1024 e 1440 px passaram.
11. **Lançamento:** build, verificadores, PDFs, audit e `git diff --check` passaram. Revisão local pronta para homologação; publicação não autorizada nesta tarefa.

## Comandos e limitações

`npm run build`; `npm run resume:pdf`; `/tmp/portfolio2-ats-venv/bin/python scripts/validate-resume-ats.py`; `node scripts/verify-experience.mjs`; `node scripts/verify-resumes.mjs`; `npm ci --ignore-scripts --offline`; `npm audit --audit-level=moderate`; `git diff --check`. Os testes de navegador foram executados em Chromium via Playwright. O CLI do axe não iniciou o Chrome no ambiente; o motor axe-core foi injetado no Chromium do Playwright e executado nas rotas. `npm run resume:check` exige instalar previamente os requisitos Python de `scripts/resume-ats-requirements.txt`; isso foi feito em ambiente virtual temporário. Não há scripts de lint, typecheck ou teste unitário no projeto.

## Pendências para implantação

- Revisar os cabeçalhos de segurança na plataforma de hospedagem, sem alterar infraestrutura nesta tarefa.
- Validar com leitor de tela e medir Core Web Vitals de campo quando houver ambiente e dados adequados.
- Homologação do proprietário e autorização explícita para publicação.

Arquivos preexistentes não rastreados em `docs/`, `references/` e `tasks/` foram preservados. Este relatório não afirma que o build local já está publicado.
