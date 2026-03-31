## 📊 Resumo Técnico: Guild Tracker (v1.3) ⚔️

O **Guild Tracker** é uma Single Page Application (SPA) modular projetada para gerenciamento de RPG, focada em performance e persistência local.

### 🧩 Estrutura do Sistema

| Módulo | Responsabilidade | Elementos de Interface |

| :--- | :--- | :--- |

| **Tracker** | Entrada de Dados (CRUD) | Formulário Global: `Nome`, `Guilda`, `DIF`, `PV`, `Baús`. |

| **Membros** | Gestão de Expulsão | Lista de membros com `Action: Remove [X]` e Gráfico Comparativo. |

| **Alianças** | Identidade de Grupo | Cards por Guilda com `Lista Interna` e `Banner CRUD (URL)`. |

### 🛠️ Lógica de Dados (Core)

* **Persistência**: Utiliza `localStorage` com as chaves `rpg_v13_final` (jogadores) e `rpg_v13_guild_imgs` (estética das guildas).

* **Agrupamento**: Motor de renderização dinâmico que filtra jogadores por guilda e calcula `Total de Baús` em tempo real.

* **Gráficos**: Integração com `Chart.js` para visualização de barras reativa ao input do usuário.

### 🎨 Design & UX

* **Framework**: [Tailwind CSS](https://tailwindcss.com/) com tema *Dark Fantasy*.

* **Navegação**: Barra horizontal fixa (Sticky Nav) para alternância de contexto sem recarregamento de página.

* **Responsividade**: Grid adaptativo para visualização em desktops e dispositivos móveis.

---

*Desenvolvido para mestres que buscam agilidade no controle de saques e poder de facções.* 🐉
