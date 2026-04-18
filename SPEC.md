# SPEC.md - Sistema de Agenda e Captação de Imóveis

## 1. Project Overview
- **Project Name**: ImóvelControl - Sistema para Corretores
- **Type**: Single-page web application
- **Core Functions**: Agenda de compromissos e organizador de captação de imóveis para corretores
- **Target Users**: Corretores de imóveis independentes

## 2. UI/UX Specification

### Layout Structure
- **Sidebar**: Menu de navegação lateral (logo, menu, usuário)
- **Main Area**: Conteúdo principal dinâmico
- **Header**: Barra de busca e notificações
- **Pages**: Dashboard, Agenda, Imóveis, Clientes

### Visual Design

#### Color Palette
- **Primary**: #1A2B4C (Azul marinho)
- **Secondary**: #C9A962 (Dourado)
- **Accent**: #27AE60 (Verde - sucesso)
- **Danger**: #E74C3C (Vermelho)
- **Background**: #F5F7FA (Cinza claro)
- **Card BG**: #FFFFFF
- **Text Dark**: #2D3436
- **Text Light**: #636E72
- **Border**: #DFE6E9

#### Typography
- **Headings**: "Poppins", sans-serif
- **Body**: "Inter", sans-serif
- **Sizes**:
  - H1: 1.75rem
  - H2: 1.5rem
  - H3: 1.25rem
  - Body: 0.9rem

### Components

#### Sidebar
- Logo superior
- Menu: Dashboard, Agenda, Imóveis, Clientes
- User info rodapé

#### Dashboard Cards
- Total de imóveis captados
- Visitas agendadas hoje
- Clientes ativos
- Imóveis vendidos no mês

#### Agenda
- Calendário mensal
- Lista de compromissos do dia
- Formulário para adicionar compromisso
- Cores por tipo: visita (azul), reunião (roxo),follow-up (laranja)

#### Imóveis (Captação)
- Grid/List toggle
- Cards com: foto, endereço, tipo, valor, status
- Status: Em captação, Visitado, Negotiando, Captado, Vendido
- Filtros por status e tipo
- Botão para adicionar novo imóvel
- Modal com detalhes do imóvel

#### Clientes
- Lista de clientes
- Cards com: nome, telefone, email, imóveis de interesse
- Botão adicionar cliente

### Responsive Breakpoints
- Mobile: < 768px (sidebar colapsada)
- Tablet: 768px - 1024px
- Desktop: > 1024px

## 3. Functionality Specification

### Core Features
- Navegação entre páginas via JavaScript
- Adicionar imóvel com: endereço, tipo, valor, quartos, banheiros, área, descrição, fotos URL
- Adicionar compromisso na agenda
- Adicionar cliente
- Armazenamento local (localStorage)
- Filtrar imóveis por status
- Excluir itens
- Marcar imóvel como vendido

### Data Structure
```javascript
// Imóvel
{
  id: number,
  endereco: string,
  tipo: 'casa' | 'apartamento' | 'terreno' | 'comercial',
  valor: number,
  quartos: number,
  banheiros: number,
  area: number,
  descricao: string,
  foto: string,
  status: 'captacao' | 'visitado' | 'negociando' | 'captado' | 'vendido',
  dataCadastro: string
}

// Compromisso
{
  id: number,
  titulo: string,
  tipo: 'visita' | 'reuniao' | 'followup',
  data: string,
  hora: string,
  cliente: string,
  imovel: string,
  observacoes: string
}

// Cliente
{
  id: number,
  nome: string,
  telefone: string,
  email: string,
  interesse: string
}
```

## 4. Acceptance Criteria
- [ ] Navegação entre todas as páginas funciona
- [ ] Pode adicionar novo imóvel com todos os campos
- [ ] Pode adicionar compromisso na agenda
- [ ] Pode adicionar novo cliente
- [ ] Dados persistem no localStorage
- [ ] Filtro de imóveis por status funciona
- [ ] Design responsivo funciona em mobile
- [ ] Visual profissional elimpo