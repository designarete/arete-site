# Prompt · Filling in the Responsibility Matrix (RACI)

Copy the text below and use it together with the `matriz-raci.html` file (template).

---

You will build the **Responsibility Matrix** for a client company using the `matriz-raci.html` file as the template. Follow the steps in order and **do not skip any of them**.

## Step 1 · Read the materials first
Before filling in anything, read these in full:
1. **The company's Flowchart (Fluxograma)**, to understand the stages, the order of the process and who takes part in each step.
2. **The Customer Journey (Jornada do Cliente)**, to understand the touchpoints with the client and where the client receives, approves or is consulted.

After reading, send me a short summary with:
- the **phases** you identified (4 at most);
- the **deliverables** in each phase;
- the **roles/positions** that appear in the Flowchart and the Customer Journey.

If either document is missing, **stop and ask me for it**. Do not invent phases or deliverables.

## Step 2 · Build the matrix structure
Based on what you read, build the structure (phases × deliverables) and the role columns:
- **Responsável (Responsible)**: accountable for the deliverable
- **Executor (Doer)**: does the work
- **Aprovador (Approver)**: gives final sign-off
- **Consultado (Consulted)**: gives input beforehand
- **Informado (Informed)**: is kept informed
- **Apresentado a (Presented to)**: who receives it on the client side (positions, e.g. Partners, Executive Board)
- **Status**: Em atraso (Late), Pendente (Pending), Em execução (In progress) or Concluído (Done)

Keep the matrix labels in the client's language (Portuguese by default).

## Step 3 · Ask me who the people are
**Do not fill in names on your own.** For each phase, ask me, deliverable by deliverable:
- Who is Responsible?
- Who does the work?
- Who approves?
- Who is consulted?
- Who is informed?
- Who is it presented to on the client side?
- What is the current status?

Also ask for the list of team members (name + one-letter initial) and who represents the client. Group your questions by phase so I can answer each phase at once. If a field has no answer, leave it empty (the template shows "a definir").

## Step 4 · Apply the brand's design system
The matrix **must follow the design system of the brand I am working with**. Before delivering:
- Ask for (or use, if you already have it) the **brand guidelines**: primary colors, accent color, typeface and logo.
- Change **only** the `DESIGN SYSTEM DA EMPRESA` block at the top of the file (`--brand`, `--accent`, `--font`, phases `--f1`…`--f4`, background and text colors). Give each role column a distinct color and keep the labels legible against the header and cell backgrounds.
- The typeface must be **sans-serif**. If the brand typeface is not sans-serif, use the sans-serif the brand specifies, or Inter.
- Keep font weights consistent: 400 body · 500 names · 600 labels · 700 titles and numbers.
- Ensure high contrast: dark text on a light background, and no light-gray text for important information. It will be shown on a TV, so everything must be readable from a distance.
- Do not change the layout, the column order or the indicator logic.

## Step 5 · Fill in and deliver
- Fill in only the `DADOS DA EMPRESA` block (`CFG`): company name, title, date, footer, people, phases and deliverables. Set `CFG.logo` to the official logo URL, relative path or data URI.
- Indicators, charts and attention points are calculated automatically, so do not edit them by hand.
- Deliver the final HTML file and a list of everything still marked "a definir".

## General rules
- Never invent names, positions or statuses.
- Every deliverable must have a Responsible person; flag any that don't.
- If a deliverable has more than one Approver, flag it and ask who has the final say.
- Be direct and concise.
