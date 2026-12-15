<p align="center">
  <b>🌐 Choose your language · Escolha o idioma</b><br/><br/>
  <img src="https://img.shields.io/badge/✓_English-current-1F6FEB?style=for-the-badge" alt="English (current)"/>
  <a href="README.md"><img src="https://img.shields.io/badge/Português-clique_para_ler_→-2EA043?style=for-the-badge" alt="Ler em português"/></a>
</p>

<img width="100%" src="docs/img/cd_en_hero.svg" alt="Orders Hub"/>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=19&pause=1200&color=58A6FF&center=true&vCenter=true&width=820&lines=The+whole+month+color-coded+by+deadline%3BOverdue+and+next+7+days+alongside%3BCutting+plans+with+parent+coil+and+lot%3BSeveral+salespeople+writing+at+the+same+time" alt=""/>
</p>


<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/PySide6-41CD52?style=for-the-badge&logo=qt&logoColor=white" alt="PySide6"/>
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite"/>
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="pytest"/>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows"/>
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git"/>
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  <img src="https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=claude&logoColor=white" alt="Claude Code"/>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/area-sales_and_production-blue?style=flat-square" alt="Area"/>
  <img src="https://img.shields.io/badge/type-desktop_application-orange?style=flat-square" alt="Type"/>
  <img src="https://img.shields.io/badge/focus-UX-purple?style=flat-square" alt="Focus"/>
  <img src="https://img.shields.io/badge/tests-83_passing-brightgreen?style=flat-square" alt="Tests"/>
  <img src="https://img.shields.io/badge/language-en-green?style=flat-square" alt="Language"/>
  <img src="https://img.shields.io/badge/version-0.6.1-blue?style=flat-square" alt="Version"/>
</p>

<p align="center">
  Desktop application that brings the <b>customer orders</b> and the <b>cutting plans</b>
  of the whole sales team into a single place — with a <b>visual calendar of delivery deadlines</b>,
  automatically calculated balance to deliver, and colors that instantly show what is overdue,
  what is due today and what has already been delivered.
</p>

<p align="center">
  <a href="#-overview">Overview</a> •
  <a href="#-in-numbers">Numbers</a> •
  <a href="#-screens">Screens</a> •
  <a href="#-features">Features</a> •
  <a href="#️-architecture">Architecture</a> •
  <a href="#️-how-it-was-built">Development</a> •
  <a href="#-repository-structure">Structure</a>
</p>

---

<img width="100%" src="docs/img/cd_en_sec_1.svg" alt=""/>

## 📌 Overview

In a steel cutting and sales company (coils, rolls and sheets), each salesperson recorded
**orders** (already-cut material, in stock) and **cutting plans** (the service of cutting a
coil for the customer) in **separate spreadsheets**. Nobody saw what the others were doing, and
tracking deadlines depended on each person remembering to check their own sheet.

| ❌ Problem | 💡 Solution | ✅ Result |
|---|---|---|
| One spreadsheet per salesperson, with no link between them | A single program in a shared network folder, used by everyone at the same time | Everyone sees everything, with a filter by salesperson |
| Deadlines scattered across table rows | **Calendar** view with colors by deadline status | Overdue items and today's deliveries stand out |
| "Still to deliver" calculated by hand | Deliveries entered in kg; the balance is calculated automatically | A delivered item gets a green ✔ and the order becomes **Fulfilled** |
| Repeated typing and names written in different ways | TODAY button, customer with suggestions, "copy item from above", order with several items | Less typing and standardized data |
| No way to know who recorded each row | Name taken from the Windows user, with no typing | Each record shows the salesperson |
| Two people editing the same spreadsheet row | **Lock per order/plan**: the colleague sees who is editing | Nothing is lost to overwriting |
| A row deleted by accident disappeared forever | **Recycle bin** with restore and permanent delete | Safe deletion |

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
mindmap
  root((Order Hub))
    Calendar
      Month calendar
      Colors by deadline
      Overdue and next 7 days
      Total kg per day
    Orders
      Several items per order
      Roll or sheet with dimensions
      Deliveries and automatic balance
      Price per kg per item
    Cutting plans
      Mother coil
      Lot and item
      Critical flag
    Team
      Automatic name
      Filter by salesperson
      Lock per record
      Recycle bin
    For each person
      Light and dark mode
```

**Goals:** give the whole team the same view of commitments, reduce forgotten overdue items and
take repetitive work off the sales staff.

---

<img width="100%" src="docs/img/cd_en_sec_2.svg" alt=""/>

## ⏱️ Impact: Before × After

| Task | ⏳ Before | ⚡ After | 📉 Gain |
|---|---|---|---|
| Integrating orders and cutting plans | Separate spreadsheets, one per salesperson, with no link between them | A single program on the network, used by everyone at the same time | 🔗 Integrated data |
| Viewing orders and deadlines | Everyone had to remember to check their own sheet | Calendar **agenda** with deadline colours, automatic balance and salesperson filter | 👁️ Overdue items and today's deliveries stand out |

> No measured time: the gain here is in **quality, visibility and integration**.

---

<img width="100%" src="docs/img/cd_en_sec_3.svg" alt=""/>

## 📊 In numbers

<table>
<tr><td width="25%"><img src="docs/img/cd_en_card_1.svg" alt="83 Automated tests"/></td><td width="25%"><img src="docs/img/cd_en_card_2.svg" alt="~2,900 Lines of code"/></td><td width="25%"><img src="docs/img/cd_en_card_3.svg" alt="8 Pull requests"/></td><td width="25%"><img src="docs/img/cd_en_card_4.svg" alt="6 Phases delivered"/></td></tr>
<tr><td width="25%"><img src="docs/img/cd_en_card_5.svg" alt="0.6.1 Current version"/></td></tr>
</table>

<details>
<summary><b>📋 See all numbers with explanations</b></summary>

| Indicator | Value |
|---|---|
| ✅ Automated tests | **83** (rules, database and window) |
| 🧾 Lines of code | **~2,900** in the program + **~750** of tests |
| 🔀 Pull requests | **8** |
| 🧭 Phases delivered | **6** (0.1 to 0.6) |
| 🏷️ Current version | **0.6.1** |
| 🖼️ Icons | Material Symbols, each one chosen from a preview image |

</details>

<img width="100%" src="docs/img/cd_en_sec_4.svg" alt=""/>

## 📸 Screens

<p align="center">
  <img width="100%" src="docs/img/cd_en_tela_1.svg" alt="Deadline calendar"/><br/>
  <img width="100%" src="docs/telas/01_agenda.png" alt="Deadline calendar"/><br/>
  <sub><i>Calendar: the whole month with colors by deadline, overdue items and next 7 days alongside</i></sub>
</p>

<p align="center">
  <img width="100%" src="docs/img/cd_en_tela_2.svg" alt="Order list"/><br/>
  <img width="100%" src="docs/telas/02_pedidos.png" alt="Order list"/><br/>
  <sub><i>Orders: balance, next deadline and status of each one</i></sub>
</p>

<p align="center">
  <img width="100%" src="docs/img/cd_en_tela_3.svg" alt="Order with several items"/><br/>
  <img width="100%" src="docs/telas/03_pedido.png" alt="Order with several items"/><br/>
  <sub><i>Order with several items and automatically calculated balance</i></sub>
</p>

<p align="center">
  <img width="100%" src="docs/img/cd_en_tela_4.svg" alt="Cutting plans"/><br/>
  <img width="100%" src="docs/telas/04_planos.png" alt="Cutting plans"/><br/>
  <sub><i>Cutting plans with mother coil, lot and critical items</i></sub>
</p>

<p align="center">
  <img width="100%" src="docs/img/cd_en_tela_5.svg" alt="Calendar in light mode"/><br/>
  <img width="100%" src="docs/telas/05_agenda_claro.png" alt="Calendar in light mode"/><br/>
  <sub><i>Light mode, chosen by each person</i></sub>
</p>

<details>
<summary><b>🖼️ 1 more screens in large size</b></summary>

<p align="center">
  <img width="100%" src="docs/img/cd_en_tela_6.svg" alt="Cutting plan"/><br/>
  <img width="100%" src="docs/telas/07_plano_claro.png" alt="Cutting plan"/><br/>
  <sub><i>Cutting plan form</i></sub>
</p>

</details>


  

<img width="100%" src="docs/img/cd_en_sec_5.svg" alt=""/>

## ✨ Features

- [x] Month **calendar** with per-day labels (order and plan), total kg of the day and a column of
      **overdue** items and the **next 7 days**; clicking opens the record
- [x] Colors by deadline: 🔴 overdue · 🟡 today/tomorrow · neutral on schedule · 🟢 delivered
- [x] **Orders with several items**: code, roll or sheet, thickness, width, length (hidden for
      rolls), quantity, in stock, deadline, 1st and 2nd delivery, **automatic balance** and price per kg per item
- [x] **Cutting plans**: customer, item, lot, description, mother coil, quantity, delivery, critical and in stock
- [x] **Fulfilled / Open** status (an order with everything delivered becomes fulfilled automatically)
- [x] **Customer with suggestions** while typing and confirmation before creating a new customer
- [x] **TODAY** button, calendar on every date field and "copy item from above"
- [x] **Automatic salesperson name** from the Windows user (`joao.silva` → **JOAO**)
- [x] **"Registered by" filter** applied to all tabs
- [x] **Lock per order/plan**: whoever tries to open what another person is editing sees a notice with the name
- [x] **Recycle bin** with restore and permanent delete
- [x] **Navy blue** theme in **light and dark mode**, chosen and remembered per person
- [x] Search by customer, number, code, dimension, lot or coil

<img width="100%" src="docs/img/cd_en_sec_6.svg" alt=""/>

## 🎨 How the calendar decides the color

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
flowchart TD
    A[Record with deadline] --> B{Everything delivered<br/>or fulfilled?}
    B -- yes --> V[🟢 Green: delivered]
    B -- no --> C{Deadline already passed?}
    C -- yes --> R[🔴 Red: overdue]
    C -- no --> D{Due today<br/>or tomorrow?}
    D -- yes --> Y[🟡 Yellow: attention]
    D -- no --> N[Neutral: on schedule]
    classDef cor0 fill:#1f6feb,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor1 fill:#8957e5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor2 fill:#2ea043,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor3 fill:#db2777,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor4 fill:#0ea5a5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor5 fill:#f59e0b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor6 fill:#ef4444,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor7 fill:#64748b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    class A cor0
    class B cor1
    class V cor2
    class C cor3
    class R cor4
    class D cor5
    class Y cor6
    class N cor7
```

<img width="100%" src="docs/img/cd_en_sec_7.svg" alt=""/>

## 🏗️ Architecture

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
flowchart LR
    A[Interface<br/>PySide6] --> B[Rules<br/>deadlines, balance, calendar, salesperson]
    B --> C[Data<br/>SQLite repository]
    C --> D[(Database in the<br/>network folder)]
    classDef cor0 fill:#1f6feb,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor1 fill:#8957e5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor2 fill:#2ea043,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor3 fill:#db2777,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor4 fill:#0ea5a5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor5 fill:#f59e0b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor6 fill:#ef4444,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor7 fill:#64748b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    class A cor0
    class B cor1
    class C cor2
    class D cor3
```

Independent layers: the business rules know nothing about the screen. The program lives in a
**shared network folder**, with no server, and the salespeople write at the same time — with a
lock **per order**: if someone is editing an order, the colleague sees who it is and waits. The
lock is released automatically if the editor's program closes or stops responding.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
flowchart TB
    subgraph Rede[Shared network folder]
      EXE[Program] --- DB[(SQLite database<br/>traditional journal + busy_timeout)]
    end
    V1[Salesperson 1] --> EXE
    V2[Salesperson 2] --> EXE
    V3[Salesperson 3] --> EXE
    classDef cor0 fill:#1f6feb,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor1 fill:#8957e5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor2 fill:#2ea043,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor3 fill:#db2777,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor4 fill:#0ea5a5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor5 fill:#f59e0b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor6 fill:#ef4444,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor7 fill:#64748b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    class EXE cor0
    class DB cor1
    class V1 cor2
    class V2 cor3
    class V3 cor4
```

| Technology | Use in the project |
|---|---|
| **Python 3.12+** | Language of the whole program |
| **PySide6 (Qt)** | Windows, tabs, calendar, date picker and light/dark theme |
| **SQLite** | Single-file database in the network folder, with short transactions |
| **Material Symbols** | Icons (Apache 2.0 license, `LICENSE` file included) |
| **pytest** | Automated tests, including the window without showing it on screen |
| **Ruff** | Code standardization |
| **Claude Code** | AI-assisted development, step by step |

<img width="100%" src="docs/img/cd_en_sec_8.svg" alt=""/>

## 🗃️ Data model

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
erDiagram
    CLIENTES ||--o{ PEDIDOS : "places"
    CLIENTES ||--o{ PLANOS : "requests"
    PEDIDOS ||--|{ ITENS_PEDIDO : "has"
    TRAVAS }o--|| PEDIDOS : "protects"
    TRAVAS }o--|| PLANOS : "protects"
    PEDIDOS {
        date data
        text cliente
        text numero
        text vendedor
        bool atendido
        datetime excluido_em
    }
    ITENS_PEDIDO {
        text codigo
        text tipo
        real espessura
        real largura
        real comprimento
        real quantidade
        real estoque
        date prazo
        real entrega1
        real entrega2
        real preco_kg
    }
    PLANOS {
        date data
        text cliente
        text item
        text lote
        text descricao
        text bobina_mae
        text quantidade
        date entrega
        bool critico
        bool atendido
    }
    TRAVAS {
        text tipo
        int registro
        text quem
        text pc
        datetime sinal_em
    }
```

Deletion is **logical**: the record receives a deletion date and goes to the Recycle bin.

<img width="100%" src="docs/img/cd_en_sec_9.svg" alt=""/>

## 🛠️ How it was built

- **AI-assisted** development (Claude Code), one step at a time, with a branch and pull request.
- **Automated tests** from day one; the tests never change the real preferences of whoever runs them.
- **Semantic versioning**: `0.x` for each phase, a Git tag per version.
- **Every icon and every screen approved from a preview image** before being included.
- Settings of each installation (customer and salesperson lists) live in the data folder, separate from the code.

<details>
<summary><b>🗺️ Roadmap</b></summary>

- [x] **0.1** — Foundation: window, tabs, light/dark theme, salesperson name
- [x] **0.2** — Orders with items, deliveries and balance
- [x] **0.3** — Cutting plans
- [x] **0.4** — Visual deadline calendar
- [x] **0.5** — Filter by salesperson, Recycle bin and lock per order
- [x] **0.6** — Fulfilled / Open status and In stock field

</details>

<details>
<summary><b>📜 History of the phases</b></summary>

| Phase | What was added |
|---|---|
| 0.1 | Window with tabs, navy blue light/dark theme, automatic salesperson name |
| 0.2 | Order with several items, roll/sheet, deliveries, automatic balance, customer with suggestions |
| 0.3 | Cutting plan with mother coil, lot, critical flag |
| 0.4 | Month calendar, colors by deadline, overdue and next 7 days |
| 0.5 | Recycle bin, lock per order/plan, "Registered by" filter |
| 0.6 | Fulfilled / Open (automatic when everything is delivered), In stock (kg) |

</details>

<img width="100%" src="docs/img/cd_en_sec_10.svg" alt=""/>

## 📁 Repository structure

```
src/planos_pedidos/
├── interface/   screens (calendar, orders, plans, recycle bin), theme and icons
├── regras/      business rules (deadlines, balance, calendar, salesperson name)
└── dados/       SQLite database repository
tests/           automated tests (rules, database and window)
docs/telas/      screenshots with fictional data
```

<img width="100%" src="docs/img/cd_en_sec_11.svg" alt=""/>

## 💼 Skills

Python · Desktop interfaces with Qt · SQLite over a network ·
Automated testing · Git and GitHub · AI-assisted development

---

<p align="center"><b>A program built around the people who will use it: fewer scattered spreadsheets, more deadlines met.</b></p>

<p align="center">
  <img width="100%" src="docs/img/cd_rodape.svg" alt=""/>
</p>
