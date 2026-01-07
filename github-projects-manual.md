# 📘 MANUAL OPERACIONAL  
## GitHub Projects – Speedpay

**Versão:** 1.0  
**Modelo:** Assíncrono, orientado a entregas  
**Responsável:** Direção Técnica / CEO  
**Ferramenta oficial:** GitHub Projects (Projects v2)

---

## 1. OBJETIVO DO MANUAL

Este manual define como o desenvolvimento técnico da Speedpay deve ser organizado,
acompanhado e executado utilizando o **GitHub Projects** como **fonte única da verdade**.

O modelo foi desenhado para:
- eliminar controle de horas
- reduzir reuniões
- aumentar clareza de execução
- dar autonomia ao DEV com responsabilidade

---

## 2. PRINCÍPIOS DE TRABALHO

1. Trabalho invisível não existe  
2. Status indica custo  
3. Done indica valor entregue  
4. WhatsApp não é backlog  
5. Clareza escrita > métricas artificiais  

---

## 3. ESTRUTURA DO PROJECT

### Nome do Project
SPEEDPAY – DEV EXECUTION


### Papel do Project
- Centralizar execução técnica
- Exibir prioridades e status
- Substituir acompanhamento verbal

---

## 4. CAMPOS UTILIZADOS NO PROJECT

### 4.1 Status  
**Tipo:** Single select  
**Obrigatório**

Valores:

| Status | Significado |
|------|------------|
| **Todo** | Decisão tomada, ainda não iniciado |
| **In progress** | Em execução |
| **Done** | Concluído |

Regras:
- Todo → trabalho autorizado
- In progress → tempo sendo investido
- Done → entrega finalizada

---

### 4.2 Priority  
**Tipo:** Single select  
**Definido pelo gestor**

Valores:

| Priority | Significado |
|---------|------------|
| **P0** | Crítico (risco, receita ou compliance) |
| **P1** | Importante |
| **P2** | Normal |

Observações:
- DEV não altera prioridade sem alinhamento
- Nem tudo é P0

---

### 4.3 Type  
**Tipo:** Single select  

Valores:
- Bug
- Feature
- Refactor
- Infra

Uso apenas classificatório.

---

### 4.4 Next step  
**Tipo:** Text  
**Obrigatório**

Deve conter:
- o que está sendo feito agora  
ou
- qual é o próximo avanço objetivo

Exemplos corretos:
- “Implementar regra de conciliação de parcelas”
- “Validar normalização de datas do pipeline”

Exemplos incorretos:
- “Em andamento”
- “Ajustes”
- “Depois vejo”

---

## 5. RESPONSÁVEL (ASSIGNEE)

- NÃO existe campo customizado “Owner”
- O responsável é definido no campo **Assignees** da Issue
- Toda Issue deve ter um responsável claro

---

## 6. ISSUES (UNIDADE DE TRABALHO)

### Regra fundamental
> Se algo está sendo feito, existe uma Issue.

### Como criar uma Issue

1. Acessar o repositório
2. Clicar em **Issues → New issue**
3. Criar um título objetivo
4. Definir **Assignees**
5. Associar ao Project `SPEEDPAY – DEV EXECUTION`

---

### Estrutura recomendada da Issue

```md
### 🎯 Objetivo
Descrever claramente a entrega.

### 🧠 Contexto
Por que isso é importante para a Speedpay.

### ✅ Critério de aceite
- [ ] Condição 1
- [ ] Condição 2

### 🔜 Next step
(Se ainda não concluído)

## 7. VIEWS PADRÃO DO PROJECT

### 7.1 🚀 Execução Atual

**Pergunta que responde:**  
No que o DEV está trabalhando agora?

**Configuração:**
- Layout: **Board**
- Filtro:
Status = In progress

**Uso:**
- View principal de acompanhamento diário
- Não misturar com backlog ou histórico

---

### 7.2 🧭 Próximos Passos

**Pergunta:**  
O que já foi decidido, mas ainda não começou?

**Configuração:**
- Layout: **Table**
- Filtro:
Status = Todo


**Ordenação:**
- Priority (P0 → P2)

---

### 7.3 ✅ Histórico

**Pergunta:**  
O que já foi entregue?

**Configuração:**
- Layout: **Table**
- Filtro: Status = Done


---

## 8. FLUXO OPERACIONAL

### Ao iniciar um trabalho
- Garantir que existe Issue
- Status → **In progress**
- Atualizar **Next step**

---

### Durante o trabalho
- Sempre que houver avanço relevante:
- atualizar **Next step**
- Clareza é mais importante que frequência

---

### Ao concluir
- Verificar critério de aceite
- Status → **Done**

---

## 9. USO DO WHATSAPP

WhatsApp deve ser usado apenas para:
- direcionamento
- dúvidas pontuais
- decisões rápidas
- mudança de prioridade

Execução e acompanhamento ficam no **GitHub Projects**.

---

## 10. IDENTIFICAÇÃO DE GARGALOS

Existe gargalo quando:
- Status = **In progress**
- **Next step** não muda por vários dias

Não usamos:
- horas
- datas artificiais
- relatórios complexos

Usamos:
- sinal de vida real

---

## 11. O QUE NÃO FAZER

- Não criar Backlog separado
- Não criar campo Owner
- Não controlar horas
- Não usar WhatsApp como backlog
- Não deixar Issue sem responsável

---

## 12. BENEFÍCIOS DO MODELO

### Para a empresa
- Visibilidade clara
- Histórico auditável
- Escalável
- Menos reuniões

### Para o DEV
- Autonomia
- Clareza de expectativa
- Menos interrupções
- Critério objetivo de entrega

---

## 13. DISPOSIÇÕES FINAIS

Este manual:
- pode ser ajustado conforme maturidade do time
- não substitui diálogo
- existe para reduzir ruído, não criar burocracia

**GitHub Projects é a fonte única da verdade para execução técnica.**


