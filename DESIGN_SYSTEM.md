# Design System - Collectibles Store

## 📋 Visão Geral

Este documento define o sistema de design base para os projetos Store (e-commerce) e Admin. Todos os componentes, estilos e padrões devem seguir estas diretrizes para garantir consistência visual e funcional.

---

## 🎨 Paleta de Cores

### Cores Principais

#### Primary (Azul)
- Uso: CTAs principais, links, elementos interativos primários
- Escala: 50 a 950
- Principal: `primary-600` (#0284c7)

#### Secondary (Roxo)
- Uso: CTAs secundários, badges, elementos de destaque
- Escala: 50 a 950
- Principal: `secondary-600` (#9333ea)

#### Accent (Laranja)
- Uso: Promoções, descontos, alertas de atenção
- Escala: 50 a 950
- Principal: `accent-600` (#ea580c)

### Cores Neutras

#### Neutral (Cinza)
- Uso: Textos, bordas, fundos
- Escala: 50 a 950
- Texto principal: `neutral-900`
- Texto secundário: `neutral-600`
- Bordas: `neutral-300`
- Fundos: `neutral-50`, `neutral-100`

### Cores de Feedback

#### Success (Verde)
- Mensagens de sucesso, confirmações
- Principal: `success-600` (#16a34a)

#### Warning (Amarelo)
- Avisos, alertas não críticos
- Principal: `warning-600` (#d97706)

#### Error (Vermelho)
- Erros, validações falhas, alertas críticos
- Principal: `error-600` (#dc2626)

#### Info (Azul claro)
- Informações, dicas, tooltips
- Principal: `info-600` (#2563eb)

---

## 🔤 Tipografia

### Famílias de Fonte

#### Sans (Inter)
- Uso: Corpo de texto, parágrafos, UI em geral
- Pesos: 300, 400, 500, 600, 700

#### Display (Poppins)
- Uso: Títulos, headings, elementos de destaque
- Pesos: 400, 500, 600, 700, 800

#### Mono (Fira Code)
- Uso: Código, dados técnicos
- Peso: 400

### Escala de Tamanhos

```
xs:   0.75rem (12px) - line-height: 1rem
sm:   0.875rem (14px) - line-height: 1.25rem
base: 1rem (16px) - line-height: 1.5rem
lg:   1.125rem (18px) - line-height: 1.75rem
xl:   1.25rem (20px) - line-height: 1.75rem
2xl:  1.5rem (24px) - line-height: 2rem
3xl:  1.875rem (30px) - line-height: 2.25rem
4xl:  2.25rem (36px) - line-height: 2.5rem
5xl:  3rem (48px) - line-height: 1
6xl:  3.75rem (60px) - line-height: 1
```

### Hierarquia de Títulos

- **H1**: `text-5xl` ou `text-6xl` - `font-display font-bold`
- **H2**: `text-4xl` - `font-display font-bold`
- **H3**: `text-3xl` - `font-display font-semibold`
- **H4**: `text-2xl` - `font-display font-semibold`
- **H5**: `text-xl` - `font-display font-medium`
- **H6**: `text-lg` - `font-display font-medium`

---

## 📏 Espaçamento

Sistema baseado em múltiplos de 4px (0.25rem):

```
0:    0
1:    0.25rem (4px)
2:    0.5rem (8px)
3:    0.75rem (12px)
4:    1rem (16px)
5:    1.25rem (20px)
6:    1.5rem (24px)
8:    2rem (32px)
10:   2.5rem (40px)
12:   3rem (48px)
16:   4rem (64px)
20:   5rem (80px)
24:   6rem (96px)
32:   8rem (128px)
128:  32rem (512px)
144:  36rem (576px)
```

### Padrões de Uso

- **Margens entre seções**: `mb-12` ou `mb-16`
- **Padding de containers**: `px-4 py-8` (mobile) / `px-6 py-12` (desktop)
- **Gaps em grids**: `gap-4` ou `gap-6`
- **Espaçamento de cards**: `p-6`

---

## 🎯 Componentes Base

### Botões

#### Variantes
```html
<!-- Primary -->
<button class="btn-primary">Adicionar ao Carrinho</button>

<!-- Secondary -->
<button class="btn-secondary">Ver Detalhes</button>

<!-- Outline -->
<button class="btn-outline">Cancelar</button>

<!-- Ghost -->
<button class="btn-ghost">Voltar</button>
```

#### Tamanhos
```html
<button class="btn-primary btn-sm">Pequeno</button>
<button class="btn-primary">Normal</button>
<button class="btn-primary btn-lg">Grande</button>
```

### Cards

```html
<!-- Card simples -->
<div class="card p-6">
  <h3 class="text-xl font-semibold mb-2">Título</h3>
  <p class="text-neutral-600">Conteúdo</p>
</div>

<!-- Card com hover -->
<div class="card card-hover p-6">
  <h3 class="text-xl font-semibold mb-2">Produto</h3>
  <p class="text-neutral-600">Descrição</p>
</div>
```

### Inputs

```html
<!-- Input normal -->
<input type="text" class="input" placeholder="Digite aqui...">

<!-- Input com erro -->
<input type="email" class="input input-error" placeholder="email@exemplo.com">
```

### Badges

```html
<span class="badge-primary">Novo</span>
<span class="badge-success">Em estoque</span>
<span class="badge-warning">Últimas unidades</span>
<span class="badge-error">Esgotado</span>
```

---

## 🎭 Ícones

### Biblioteca: PrimeIcons

Uso padrão:
```html
<i class="pi pi-shopping-cart text-xl"></i>
<i class="pi pi-user text-lg text-primary-600"></i>
<i class="pi pi-heart text-error-500"></i>
```

### Ícones Principais

- **Carrinho**: `pi-shopping-cart`
- **Usuário**: `pi-user`
- **Busca**: `pi-search`
- **Favorito**: `pi-heart`
- **Menu**: `pi-bars`
- **Fechar**: `pi-times`
- **Seta**: `pi-chevron-right`, `pi-chevron-left`
- **Check**: `pi-check`
- **Info**: `pi-info-circle`
- **Alerta**: `pi-exclamation-triangle`

---

## 🌐 Responsividade

### Breakpoints

```
sm:  640px   - Mobile landscape
md:  768px   - Tablet
lg:  1024px  - Desktop small
xl:  1280px  - Desktop
2xl: 1536px  - Desktop large
```

### Padrões de Uso

```html
<!-- Grid responsivo -->
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6">
  <!-- Items -->
</div>

<!-- Container responsivo -->
<div class="container mx-auto px-4 sm:px-6 lg:px-8">
  <!-- Conteúdo -->
</div>

<!-- Texto responsivo -->
<h1 class="text-3xl md:text-4xl lg:text-5xl font-display font-bold">
  Título Responsivo
</h1>
```

---

## ♿ Acessibilidade

### Princípios WCAG 2.1

#### Contraste
- Texto normal: Mínimo 4.5:1
- Texto grande (18pt+): Mínimo 3:1
- Elementos de UI: Mínimo 3:1

#### Navegação por Teclado
- Todos os elementos interativos devem ser acessíveis via Tab
- Usar classes `focus-visible` para estados de foco
- Ordem lógica de tabulação

#### ARIA Labels
```html
<button aria-label="Adicionar ao carrinho">
  <i class="pi pi-shopping-cart"></i>
</button>

<nav aria-label="Navegação principal">
  <!-- Links -->
</nav>
```

#### Semântica HTML
- Usar tags semânticas: `<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, `<footer>`
- Hierarquia de títulos (H1 → H6)
- Usar `<button>` para ações, `<a>` para navegação

#### Textos Alternativos
```html
<img src="produto.jpg" alt="Colecionável Star Wars - Yoda 10cm">
```

#### Estados de Loading
```html
<div role="status" aria-live="polite">
  <span class="sr-only">Carregando...</span>
  <!-- Spinner visual -->
</div>
```

---

## 🎬 Animações

### Classes de Animação

```html
<!-- Fade in -->
<div class="animate-fade-in">Conteúdo</div>

<!-- Slide up -->
<div class="animate-slide-up">Conteúdo</div>

<!-- Slide down -->
<div class="animate-slide-down">Conteúdo</div>
```

### Transições
- Duração padrão: `duration-200` ou `duration-300`
- Timing: `ease-in`, `ease-out`, `ease-in-out`

```html
<button class="transition-all duration-200 hover:scale-105">
  Hover me
</button>
```

---

## 📦 Sombras

```
shadow-soft:   Sombra suave para cards normais
shadow-medium: Sombra média para hover states
shadow-hard:   Sombra forte para modals/dropdowns
```

---

## 🔄 Bordas

### Border Radius

```
rounded:     0.25rem (4px)
rounded-md:  0.375rem (6px)
rounded-lg:  0.5rem (8px)
rounded-xl:  0.75rem (12px)
rounded-2xl: 1rem (16px)
rounded-3xl: 1.5rem (24px)
rounded-4xl: 2rem (32px)
rounded-full: 9999px (círculo)
```

### Border Width

```
border:   1px
border-2: 2px
border-4: 4px
```

---

## 📱 Mobile First

Sempre desenvolver pensando primeiro em mobile, depois adicionar adaptações para desktop:

```css
/* Mobile first */
.elemento {
  @apply text-sm p-4;
}

/* Desktop */
@screen md {
  .elemento {
    @apply text-base p-6;
  }
}
```

---

## ✅ Checklist de Implementação

### Todo Componente Deve:
- [ ] Seguir a paleta de cores definida
- [ ] Usar as classes de tipografia corretas
- [ ] Ser responsivo (mobile first)
- [ ] Ter estados de hover/focus/active
- [ ] Ser acessível (ARIA, keyboard navigation)
- [ ] Ter animações suaves e performáticas
- [ ] Usar espaçamento consistente
- [ ] Ter documentação de uso

---

## 🔧 Tecnologias

- **Vue 3**: Framework JavaScript
- **Vite**: Build tool
- **Tailwind CSS**: Framework CSS utility-first
- **PrimeVue**: Biblioteca de componentes UI
- **Pinia**: State management
- **Vue Router**: Roteamento

---

## 📝 Notas

- Este design system é vivo e deve evoluir com o projeto
- Sugestões de melhorias são bem-vindas
- Manter consistência é mais importante que perfeição
- Documentar exceções quando necessário
