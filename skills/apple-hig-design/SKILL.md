---
name: apple-hig-design
description: Aplica os princípios das Apple Human Interface Guidelines (HIG), incluindo Liquid Glass, tipografia semântica, áreas de toque, hierarquia espacial e adaptação entre plataformas (SwiftUI, Web/React/Tailwind e React Native/Flutter). Use sempre que iniciar um projeto de UI, criar, refatorar ou estilizar interfaces de usuário, telas, componentes ou design systems.
---

# Apple Human Interface Guidelines (HIG) — Design & UI Skill

Ao projetar ou implementar qualquer interface de usuário, aplique rigorosamente os padrões de qualidade visual, ergonomia e hierarquia da Apple. O objetivo é criar interfaces limpas, intuitivas, com profundidade natural e zero ruído visual.

---

## 1. Configuração Inicial e Recursos da Skill

* **Projetos Web (React / Next.js / Tailwind CSS):**
  * Ao iniciar um novo projeto ou configurar o tema visual, **copie ou integre o template `assets/globals.css`** desta skill no arquivo CSS principal da aplicação (`app/globals.css` ou `src/index.css`).
  * Se o projeto já possuir um arquivo CSS global, adapte os tokens semânticos (`--bg-primary`, `--label-primary`, `--accent`) e as classes utilitárias (`.liquid-glass`, `.hig-touch-target`, `.hig-pressable`) definidos em `assets/globals.css`.

---

## 2. Princípios Fundamentais de Layout e Ergonomia

* **Alvos de Toque (Touch Targets):** Todo elemento interativo (botões, ícones clicáveis, toggles, links de navegação) DEVE ter uma área mínima de **44×44 pt/px**, mesmo que o ícone visual interno seja menor (ex.: ícone de 20px dentro de um container clicável de 44×44px).
* **Respiro Visual e Agrupamento:** Prefira espaçamento consistente (escala múltipla de `4pt/px`: `8`, `12`, `16`, `20`, `24`, `32`) e cartões agrupados (*Grouped Lists / Inset Cards*) em vez de linhas divisórias pesadas.
* **Margens e Safe Areas:** Mantenha margens laterais padrão de `16pt/px` ou `20pt/px` em telas compactas (mobile). Sempre respeite as *Safe Areas* do dispositivo (notch, Dynamic Island, barra de gestos inferior).
* **Alinhamento Óptico:** Alinhe textos, ícones e controles em eixos claros. Evite centralizar blocos longos de texto; use alinhamento à esquerda para leitura rápida.

---

## 3. Materiais, Profundidade e Liquid Glass

* **Camada de Controles vs. Camada de Conteúdo:**
  * Aplique efeitos translúcidos e **Liquid Glass** (desfoque de fundo, especularidade sutil, borda interna luminosa e sombra suave) **apenas na camada de navegação e controles flutuantes** (Tab Bars, Toolbars, cabeçalhos fixos, menus de ação e botões flutuantes).
  * **Nunca** aplique efeito de vidro sobre a camada principal de conteúdo (listas de dados, artigos, cards de leitura), pois isso prejudica o contraste e a legibilidade.
* **Cantos Arredondados Concêntricos:** O raio da borda interna deve acompanhar o raio da borda externa (`Raio Externo = Raio Interno + Padding`). Use curvas contínuas (*squircle* / `rounded-2xl` ou `rounded-3xl` na web).

---

## 4. Tipografia e Hierarquia de Informação

* **Hierarquia Clara:** Estabeleça contraste imediato entre títulos, subtítulos e corpo de texto usando peso e tamanho, não apenas cor:
  * **Large Title:** `34pt` Bold (títulos principais de tela que recolhem ao rolar).
  * **Title 2 / Title 3:** `20pt–22pt` Semibold (cabeçalhos de seção).
  * **Headline / Body:** `17pt` Semibold para destaques e `17pt` Regular para leitura principal.
  * **Subheadline / Footnote:** `13pt–15pt` Regular (metadados e descrições secundárias).
  * **Caption:** `11pt–12pt` Medium/Regular (rótulos de abas e legendas curtas).
* **Tipografia Adaptável:** Use fontes nativas do sistema (`SF Pro` no ecossistema Apple; `-apple-system, BlinkMacSystemFont, "Inter", sans-serif` na Web) e garanta suporte a redimensionamento dinâmico (*Dynamic Type*). Evite truncar títulos importantes.

---

## 5. Sistema de Cores Semântico

* **Nunca use cores fixas isoladas:** Estruture todas as cores por função semântica para suportar **Modo Claro**, **Modo Escuro** e **Alto Contraste** nativamente:
  * `Background Primary` & `Background Secondary` (para elevar cards sobre o fundo).
  * `Label Primary` (texto principal), `Label Secondary` (subtítulos) e `Label Tertiary` (placeholders).
  * `Tint / Accent Color`: Use **uma única cor de destaque principal** para ações primárias e estados ativos, evitando poluição cromática.
* **Contraste:** Garanta contraste mínimo de **4.5:1** para textos normais e **3:1** para textos grandes e ícones essenciais.

---

## 6. Navegação, Componentes e Feedback

* **Tab Bars (Barras de Abas):** Limite a **3 a 5 destinos principais**. Cada aba deve ter ícone + rótulo curto de uma palavra. Nunca oculte a Tab Bar em telas de nível superior.
* **Modais e Sheets:** Use *Sheets* (gavetas inferiores arrastáveis com indicador visual de arraste no topo) para fluxos secundários, filtros ou criação rápida, preservando o contexto da tela anterior.
* **Botões e Ações:**
  * Apenas **1 botão primário** (preenchido com a cor de destaque) por área de foco.
  * Ações destrutivas (ex.: excluir) devem usar a cor vermelha semântica (`System Red`) e exigir confirmação clara quando irreversíveis.
* **Microinterações e Movimento:** Toda interação deve responder imediatamente ao toque/clique (mudança de opacidade/escala sutil `scale(0.97)`). Prefira animações com física de mola (*spring animations*) suaves e rápidas (`250ms–350ms`) em vez de transições lineares rígidas.

---

## 7. Guia de Implementação por Stack

### Web (React / Next.js / Tailwind CSS)
* **Tokens do Projeto (`assets/globals.css`):** Utilize sempre as classes semânticas configuradas:
  * **Fundos:** `bg-bg-primary`, `bg-bg-secondary` (fundo de página agrupada) e `bg-bg-tertiary` (cards elevados).
  * **Textos:** `text-label-primary`, `text-label-secondary` e `text-label-tertiary`.
  * **Destaque:** `bg-accent`, `text-accent` (e cores de sistema como `text-system-red`, `text-system-green`).
  * **Liquid Glass:** Aplique a classe `.liquid-glass` em barras de navegação, Tab Bars e controles flutuantes.
  * **Ergonomia e Toque:** Adicione `.hig-touch-target` e `.hig-pressable` em botões e controles clicáveis.
* **Ícones:** Use `lucide-react` ou `sf-symbols` com `strokeWidth={1.75}` para manter a leveza visual dos SF Symbols.

### iOS / macOS (SwiftUI)
* Priorize componentes e modificadores nativos: `.navigationTitle()`, `TabView`, `.sheet()`, `.presentationDetents([.medium, .large])`.
* Use materiais nativos do sistema (`.ultraThinMaterial`, `.regularMaterial` e APIs nativas de Liquid Glass do SDK atual) em barras e controles flutuantes.
* Utilize `SF Symbols` com `.symbolRenderingMode(.hierarchical)` ou `.palette` e fontes semânticas (`.font(.headline)`, `.font(.body)`).
* Use cores do sistema (`Color.primary`, `Color.secondary`, `Color(.systemGroupedBackground)`).

### Mobile Multiplataforma (React Native / Flutter)
* **React Native:** Use `SafeAreaView`, `expo-blur` (`BlurView` com `tint="systemMaterial"`) para barras flutuantes, `hitSlop={{ top: 10, bottom: 10, left: 10, right: 10 }}` para garantir áreas de toque de 44pt e `react-native-reanimated` com `withSpring` para interações.
* **Flutter:** Use `SafeArea`, `BackdropFilter` com `ImageFilter.blur(sigmaX: 20, sigmaY: 20)` apenas em barras de navegação/sheets, `CupertinoIcons` e `CupertinoThemeData` quando buscar estética nativa Apple, garantindo `SizedBox(width: 44, height: 44)` nos botões.

---

## Checklist de Revisão Antes de Entregar Código de UI

1. Todos os botões e ícones interativos têm pelo menos `44×44` de área clicável?
2. O efeito translúcido / Liquid Glass está restrito apenas a barras de navegação, toolbars e controles flutuantes?
3. A tela funciona perfeitamente tanto no **Modo Claro** quanto no **Modo Escuro** usando cores semânticas?
4. Existe uma hierarquia clara de tamanhos de fonte e apenas uma cor de destaque principal (`Accent Color`)?
5. O espaçamento segue uma grade consistente sem excesso de bordas ou linhas divisórias?
