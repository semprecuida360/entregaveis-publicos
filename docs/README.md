# Documentação — `semprecuida360/entregaveis-publicos`

Repositório oficial de hospedagem pública via **GitHub Pages** (`https://semprecuida360.github.io/entregaveis-publicos/`) para o ecossistema **Sempre Cuida 360** (`@semprecuida360`).

## Estrutura de Pastas

| Caminho | Responsável / Origem | Finalidade |
| :--- | :--- | :--- |
| `/` (`index.html`, `.nojekyll`, `README.md`) | Equipe / GitHub Pages | Página institucional 60+ na raiz do domínio e desativação do processamento Jekyll (`raw` HTML/PDF/PNG). |
| `docs/` | Documentação pública | Índices, orientações de estrutura e referências técnicas para os agentes de conteúdo e entregáveis. |
| `meta-media/` | `@engenheiro_meta` (`meta_publicar`) | Mídias públicas HTTPS (`.png`, `.jpg`, `.mp4`) hospedadas automaticamente para Stories, Posts Estáticos, Carrosséis e Reels no Instagram. |
| `<slug>/` | `@diretor_entregaveis` (`publish_deliverable`) | Pastas públicas por entregável contendo PDF A4 compilado e página HTML de visualização/download para automações (Direct/WhatsApp). |

## Prontidão por Formato e Limites Técnicos

- **Stories (`STORIES`, `.png`), Feed (`IMAGE`, `.png`) e Carrossel (`CAROUSEL`, `.png`):** upload binário automático via `meta_publicar` para `meta-media/`.
- **Reels (`REELS`, `.mp4`):** suportado via `meta_publicar` respeitando o limite rígido de arquivo do GitHub (`< 100 MB`; recomendado `< 50 MB`). Para grande volume de vídeos ou arquivos maiores, utilizar storage dedicado (ex.: R2/Cloudinary/VPS) para preservar o limite suave do repositório (`~1 GB`).
- **Entregáveis de Fidelidade & Crescimento (`PDF` A4 e `HTML`):** compilados via `generate_deliverable_pdf` e publicados via `publish_deliverable` com registro automático no Catálogo de Entregáveis do CriativoOS.

## Diretriz de Marca e Estágio Atual

Todo material publicado neste repositório segue:
- `recursos/brand/brandbook.md` e `recursos/brand/design-system.md` (base `#F8FAF9`, texto `#1E293B`, destaque `#0F5E6D`, fontes `Nunito` e `Nunito Sans`, mínimo `16px`, contraste AA/AAA).
- `conteudos/perfil-da-marca.md` (estágio atual de **pré-lançamento / pesquisa e lista de espera** em `https://semprecuida360.lovable.app/`; o endereço `https://semprecuida360.com.br/` é reservado ao aplicativo).
