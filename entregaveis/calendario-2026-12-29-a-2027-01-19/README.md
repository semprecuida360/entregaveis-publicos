# Calendário Editorial — Sempre Cuida 360 (ciclo 29/12/2026 a 19/01/2027)

**Fonte única de verdade (máquina):** [`manifest.json`](./manifest.json)  
**Marca:** Sempre Cuida 360 (`@semprecuida360`) · **Metricool brandId:** 9015873 · **Fuso:** America/Sao_Paulo (BRT)  
**Estágio:** Pré-lançamento / Pesquisa (< 3 min) e Lista de Espera  
**Link oficial:** https://semprecuida360.lovable.app/  
**Grupo WhatsApp oficial:** https://chat.whatsapp.com/BiQFeKV1kWnJEL3dp82QON

## Governança (regras obrigatórias)

- **Instagram (@semprecuida360) = EXCLUSIVO do agente do Criativo / Meta direto.** Nunca agendar/publicar Instagram no Metricool.
- **Metricool = demais redes** (Facebook, Pinterest, TikTok, YouTube, Google Business Profile), respeitando o limite do plano Free.
- **Aprovação humana explícita de João Costa** antes de qualquer agendamento/publicação.
- **Anti-duplicação 30 dias por canal.** Cross-post entre canais distintos é permitido (ver bloqueios por slot no manifest).
- **Sem placeholders.** Slot 20 só entra após dados reais da pesquisa.

## Como este repositório vira o "caminho automático"

1. **Mídias (fonte → HTTPS pública):** copie os arquivos finais de cada slot para a pasta `slots/slot-XX/` (nomes exatos do `manifest.json`). Ao dar push na `main`, o GitHub Pages publica automaticamente em:
   - `https://semprecuida360.github.io/entregaveis-publicos/entregaveis/calendario-2026-12-29-a-2027-01-19/slots/<slot>/<arquivo>`
2. **Manifesto = fonte de verdade:** o `manifest.json` contém, por slot, canais (Metricool vs. Criativo/IG), horário BRT, status, flags de IA, bloqueios de duplicação e a `public_url` esperada de cada mídia.
3. **Agendamento Metricool (semi-automático, seguro):** o workflow `.github/workflows/agendar-metricool-sc360.yml` (dispatch manual) lê o manifesto e agenda no Metricool **somente** os slots aprovados que tenham mídia/URL pública disponível e que **não** sejam Instagram. Requer secrets `METRICOOL_TOKEN` e `METRICOOL_USER_ID`.
4. **Instagram:** nunca entra nesse fluxo automático. Continua pelo agente do Criativo (Meta Graph API / Cofre).

## Estrutura de pastas (slots)

- `slot-06` POST-03 .png | `slot-07` video-03 v4 .mp4 | `slot-08` GBP foto limpa .png
- `slot-09` post-3.2 .png | `slot-10` slide-1..6 + slide-7-v2-lovable.png
- `slot-H1` historia-01 .mp4 (**IG-only/Criativo**) | `slot-11` historia-02 .png
- `slot-12` video-04 v2 .mp4 | `slot-13` (sem mídia, texto GBP) | `slot-14` slide-1..6.png
- `slot-15` POST-08 .png | `slot-16` slide-01..06.png | `slot-17` video-01 v2 .mp4
- `slot-18` (sem mídia, texto GBP; QA privacidade) | `slot-19` final-com-locucao-v2.mp4 (+ alt mudo)
- `slot-20` **PENDENTE** (dados reais da pesquisa)

## Checklist antes de agendar (por slot)
- [ ] Aprovação humana explícita (João Costa).
- [ ] Anti-duplicação 30d confirmada por canal.
- [ ] Mídia publicada nesta pasta com URL HTTPS válida (Pages).
- [ ] Instagram NÃO incluído em nenhum payload do Metricool.
- [ ] Declaração de IA conferida (`ia` no manifest). YouTube: `madeForKids=false` + título. Pinterest: boardId + pinLink. GBP: foto sem texto/CTA/logo.
- [ ] Slot 18: fluxo real de consentimento revogável confirmado. Slot 20: dados reais (sem placeholders).

## Status atual (26/12/2026)
- Pré-ciclo preservado no Metricool: #482216040 (24/12 GBP), #482304951 (26/12 FB+PIN), #482304986 (27/12 FB). Nenhum com Instagram.
- Slots 6–19: ativos prontos no estúdio/local Windows, **ainda não sincronizados neste repo** (pastas aguardam upload dos binários). Textos GBP 13/18 pendentes.
- Slot 20: produção pendente (dados reais). Nenhum agendamento novo executado sem aprovação humana explícita.

> Gerado pelo agente do Criativo (estrategista/editorial) em 26/12/2026. Atualize o `manifest.json` a cada mudança de status.
