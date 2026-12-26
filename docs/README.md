# Documentação — `semprecuida360/entregaveis-publicos`

Repositório oficial de hospedagem pública via **GitHub Pages** (`https://semprecuida360.github.io/entregaveis-publicos/`) para o ecossistema **Sempre Cuida 360** (`@semprecuida360`).

## Estrutura de Pastas

| Caminho | Responsável / Origem | Finalidade |
| :--- | :--- | :--- |
| `/` (`index.html`, `.nojekyll`, `README.md`) | Equipe / GitHub Pages | Página institucional 60+ na raiz do domínio e desativação do processamento Jekyll (`raw` HTML/PDF/PNG). |
| `docs/` | Documentação pública | Índices, orientações de estrutura e referências técnicas para os agentes de conteúdo e entregáveis. |
| `meta-media/` | `@engenheiro_meta` (`meta_publicar`) | Mídias públicas HTTPS (`.png`, `.jpg`, `.mp4`) hospedadas automaticamente para Stories, Posts Estáticos, Carrosséis e Reels no Instagram. |
| `<slug>/` / `entregaveis/<slug>/` | `@diretor_entregaveis` (`publish_deliverable`) | Pastas públicas por entregável contendo PDF A4 compilado e página HTML de visualização/download para automações (Direct/WhatsApp). |
| `entregaveis/calendario-2026-12-29-a-2027-01-19/` | Estratégia + Operação | **Fonte de verdade do calendário** (`manifest.json`) + pastas `slots/slot-XX/` para hospedar as mídias finais (HTTPS) usadas no agendamento Metricool. O workflow `.github/workflows/agendar-metricool-sc360.yml` lê o manifest (dispatch manual, dry-run por padrão) e **nunca** agenda Instagram (Instagram = exclusivo Criativo/Meta). |

## Prontidão por Formato e Limites Técnicos

- **Stories (`STORIES`, `.png`), Feed (`IMAGE`, `.png`) e Carrossel (`CAROUSEL`, `.png`):** upload binário automático via `meta_publicar` para `meta-media/`.
- **Reels (`REELS`, `.mp4`):** suportado via `meta_publicar` respeitando o limite rígido do GitHub (`< 100 MB`; recomendado `< 50 MB`). Para arquivos maiores, usar storage dedicado (R2/Cloudinary/VPS).
- **Entregáveis (`PDF` A4 e `HTML`):** compilados via `generate_deliverable_pdf` e publicados via `publish_deliverable`.

## Sincronização de mídias → agendamento (caminho automático)

1. Copiar os binários finais para `entregaveis/calendario-2026-12-29-a-2027-01-19/slots/slot-XX/` com o **nome exato** do `manifest.json`.
2. Atualizar `manifest.json` marcando `exists_in_repo: true` e o status do slot como `approved_for_scheduling` (**somente após aprovação humana de João Costa**).
3. Rodar o workflow **Agendar Metricool (SC360) — sem Instagram** (Actions > workflow_dispatch). `dry_run=true` por padrão; `false` para agendar de verdade. O workflow recusa qualquer rede Instagram.
4. Instagram permanece fora deste fluxo (agente do Criativo / Meta direto).

## Diretriz de Marca e Estágio Atual

- `recursos/brand/brandbook.md` e `recursos/brand/design-system.md` (base `#F8FAF9`, texto `#1E293B`, destaque `#0F5E6D`, fontes Nunito/Nunito Sans, mínimo 16px, contraste AA/AAA).
- `conteudos/perfil-da-marca.md` (estágio: **pré-lançamento / pesquisa e lista de espera** em `https://semprecuida360.lovable.app/`; `https://semprecuida360.com.br/` reservado ao aplicativo).
