# Brighter Premium Design Standard

> **Diretriz permanente de desenvolvimento visual.** Definição oficial de qualidade visual premium da Brighter.
> Todo agente (e toda pessoa) deve ler este documento **antes** de criar ou redesenhar qualquer interface da Brighter.

- Aprovado por: Brighter (proprietário do produto), 13/12/2026.
- Referência visual oficial: o novo login do Brighter Core — ver [Referências visuais](#referências-visuais).
- Implementação de referência: repositório `jandaarioush/brightercore-4d41cb1d` (Brighter Core), em `src/components/auth/` (AuthShell, Dark Veil, authKit) e `docs/AUTH_SHELL_DARK_VEIL.md`.
- **Fonte da verdade:** `docs/design/BRIGHTER_PREMIUM_DESIGN_STANDARD.md` no repositório do Core. Este arquivo é uma cópia; alterações de padrão são feitas lá e replicadas aqui.

## 1. Por que existe

A Brighter deve ter uma **linguagem visual proprietária, consistente e reconhecível** em todos os produtos. Nenhum desenvolvimento novo começa com uma identidade visual diferente.

Isto **não** significa copiar o login em toda parte. Significa preservar o **mesmo DNA visual** e adaptar a *intensidade* das animações, transparências e efeitos à finalidade de cada interface.

## 2. O DNA visual aprovado

| Elemento | Como aparece no login aprovado |
|---|---|
| Glassmorphism (inspirado na referência Xora) | Cartão de vidro escuro translúcido, borda fina semitransparente, reflexo sutil, cantos arredondados |
| Dark Veil (React Bits) | Véu animado em WebGL2, preto profundo com luz dourada orgânica, visível através do vidro |
| Iluminação dourada cinematográfica | Faixas e halos dourados sobre preto; halo suave atrás do cartão; foco dourado nos campos |
| Preto profundo | Fundo próximo de `#000`, vinheta nas bordas |
| Transparência real | `backdrop-filter` de verdade, não cinza sólido fingindo vidro |
| Tipografia institucional | Montserrat (títulos, botões) + Inter (corpo e campos) |
| Minimalismo sofisticado | Pouco texto, muito respiro, um único destaque por tela |
| Movimento orgânico | Véu lento, entradas com opacidade + deslocamento + desfoque, curva `cubic-bezier(0.2, 0.7, 0.2, 1)` |
| Profundidade visual | Camadas: véu → vinheta → halo → vidro → conteúdo |
| Branco perolado em destaque | Ação principal em gradiente `#fdfaf3 → #ebe4d3`, texto `#17130a` |

## 3. Tokens de referência (extraídos do login aprovado)

Fonte da verdade hoje (repositório do Core): `src/components/auth/authShell.css` e `veilConfig.ts`. Ao criar o Design System compartilhado, **migrar estes valores** (não reinventar).

**Cor**

| Token (atual `--bas-*`) | Valor | Uso |
|---|---|---|
| ouro institucional | `#D99516` | Véu, halos, identidade (`--primary: 39 82% 47%` no Core) |
| ouro suave | `#f0c775` | Links, foco, ícones de sucesso, estados de interação |
| tinta | `#f6f2e9` | Texto principal sobre vidro |
| tinta 2 / tinta 3 | `rgba(246,242,233,.66)` / `.4` | Texto secundário / placeholders |
| linha | `rgba(255,255,255,.10)` | Bordas finas |
| pérola (botão primário) | `#fdfaf3 → #ebe4d3`, texto `#17130a` | Ação principal |

**Vidro:** base `rgba(9,8,6,.46)` + gradiente branco sutil, `backdrop-filter: blur(24px) saturate(150%)`, borda em gradiente por `::before`, brilho que segue o cursor por `::after`, raio 26 px (22 px no celular).
> **Não clarear a base do vidro.** O contraste do texto sobre as áreas mais claras do véu foi calculado em ≥ 4,5:1 com `.46`; com `.36` cai para ~3,8:1.

**Tipografia:** títulos e botões em Montserrat; corpo, campos e rótulos em Inter. Campos com 16 px no celular (evita zoom do iOS).

**Movimento:** entrada do cartão ~1 s, textos ~0,9 s escalonados, alertas imediatos (0,28 s), halo "respirando" em 10 s, véu a 30 fps (20 em tela pequena). Tudo desligado sob `prefers-reduced-motion`.

## 4. Intensidade por ambiente

| Ambiente | Postura | Véu / vidro / movimento |
|---|---|---|
| **Institucional e comercial** (site, landing, checkout, Universe, páginas de produto) | Pode ser cinematográfico | Véu ou fundo animado, vidro, entradas elaboradas, iluminação dourada marcante |
| **Autenticação** (login, primeiro acesso, recuperação) | Referência | O que está implementado em `AuthShell` |
| **Operacional** (dashboards, ERP, CRM, painéis, Signals/Risk Pro/Lumina em uso) | **Produtividade e legibilidade em primeiro lugar** | Superfícies de vidro discretas, fundo estático ou quase, sem animação contínua competindo com dados, transições curtas (≤ 200 ms), sem WebGL atrás de tabelas e gráficos |

Regra de bolso: quanto mais a pessoa **trabalha** na tela, menos a tela **se mexe**.

## 5. Regras permanentes

1. Nunca descaracterizar os logotipos oficiais.
2. Nunca substituir a tipografia institucional sem aprovação.
3. Nunca usar verde como cor institucional da interface. (Cores semânticas de dados — ex.: ganho/perda em trading — seguem a convenção já existente de cada produto e não definem a identidade da interface.)
4. Nunca entregar interfaces genéricas com aparência de template.
5. Nunca usar animações que prejudiquem a produtividade.
6. Nunca sacrificar acessibilidade, segurança ou desempenho em favor da estética.
7. Reutilizar componentes e padrões existentes.
8. Preservar a identidade específica de cada produto.
9. Apresentar evidências visuais de novos desenvolvimentos relevantes.
10. Usar o login aprovado como referência de qualidade e acabamento.

### Mínimos técnicos (consequência das regras 5 e 6)

- Contraste de texto ≥ 4,5:1 sobre qualquer ponto do fundo (conferir sobre as áreas **mais claras** do véu).
- Respeitar `prefers-reduced-motion`; oferecer fallback estático elegante sem WebGL2 / com economia de dados.
- Pausar animação fora da tela e com a aba oculta; liberar WebGL ao desmontar; limitar resolução e quadros por segundo.
- Ter proteção contra máquina lenta (o véu cai no fundo estático sozinho — ver `onSlow` em `DarkVeil`).
- Foco visível, navegação por teclado, `aria-*` corretos, 16 px em campos no celular.
- Nenhuma mudança visual pode alterar lógica de autenticação, sessão, permissões ou segurança.
- Verificar com **números e textos longos** e em 375–1920 px, sem sobreposição.

## 6. Design System centralizado (consolidação progressiva)

Consolidar, aos poucos, em um Design System compartilhado, sem duplicar estilos:

design tokens · paleta institucional · tipografia · superfícies de vidro · bordas · sombras · iluminação · inputs · botões · cards · modais · sidebars · headers · estados de interação · *motion presets* · transições · backgrounds · estados de carregamento · responsividade · acessibilidade.

**Hoje já existe como peça reutilizável (no repositório do Core):** `src/components/auth/` — `AuthShell`/`AuthBackdrop`/`AuthLoadingScreen`, `authKit` (campo, senha, botão, alerta, sucesso), `DarkVeil`, `veilConfig`, `authShell.css`.
**Próximos passos naturais (só quando houver demanda real):** extrair tokens e *motion presets* para um local neutro (não específico de autenticação); tornar a logo uma propriedade do `AuthShell` para os outros produtos; alinhar com o inventário do Brighter Glass (`docs/GLASS_INVENTARIO.md`, no repositório do Core) em vez de criar um segundo sistema.

Evitar estilos isolados e componentes duplicados: antes de criar, procurar o que já existe.

## 7. Referências técnicas de inspiração

Prioritárias: React Bits, Motion Sites, Motion.dev, GSAP, Codrops, Aceternity UI, Magic UI e repositórios do GitHub com demonstrações reais.

**Não usar indiscriminadamente.** Só entra o que:
- respeita o DNA da seção 2;
- é compatível com a arquitetura existente (React 18 + Vite + Tailwind; preferir reutilizar dependências já presentes — por exemplo, o véu foi portado sem `ogl`);
- tem **licença verificada** (o Dark Veil/React Bits é MIT + Commons Clause: uso em produto permitido; revenda/redistribuição como componente não; **manter o aviso de copyright**);
- passa nos mínimos técnicos da seção 5.

## 8. Como aplicar (checklist para quem vai desenvolver)

1. Ler este documento e ver as imagens em `docs/design/referencias/`.
2. Procurar componentes e tokens existentes (neste repositório e em `src/components/auth` do Core; Brighter Glass) antes de criar.
3. Definir o ambiente (seção 4) e a intensidade correspondente.
4. Preservar logotipos, tipografia institucional e a identidade do produto.
5. Implementar com os mínimos técnicos (seção 5).
6. Gerar evidências: capturas em desktop 1920×1080, notebook 1366×768, tablet e celular; vídeo curto quando houver movimento relevante.
7. Registrar no PR o que foi reutilizado e o que é novo.

## 9. Escopo e disciplina

- **Não** iniciar um redesign generalizado dos módulos existentes. Aplicar o padrão aos **novos desenvolvimentos** e às **evoluções já autorizadas**, evitando retrabalho e gasto desnecessário.
- Mudanças neste padrão (tokens, regras, referência) exigem aprovação do proprietário do produto.

## Referências visuais

Imagens aprovadas, preservadas no repositório:

- `docs/design/referencias/login-aprovado-desktop-1920x1080.png`
- `docs/design/referencias/login-aprovado-mobile-390x844.png`

![Login aprovado — desktop](referencias/login-aprovado-desktop-1920x1080.png)
