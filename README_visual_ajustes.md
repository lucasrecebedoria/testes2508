# Guia de Ajustes Visuais - MoveBuss Caixa

Este guia explica como ajustar o **visual** do sistema (recibo térmico e relatório final) sem alterar a lógica do site.

---

## 📄 Arquivo principal de ajustes
Todos os ajustes visuais estão concentrados em:

```
/app.js
```

---

## 🧾 Ajustes do Recibo Térmico
Função responsável:
```js
function printThermalReceipt(data) { ... }
```

### Alterações possíveis:
- **Fonte**: procurar por `font-family` e `font-weight` no `<style>` da função.
- **Tamanho da fonte**: alterar `font-size: 14px;` (pode aumentar ou diminuir).
- **Alinhamento do texto**: ajustado via `text-align: right;` → pode mudar para `left` ou `center`.
- **Largura/altura do papel**: alterar em `@page { size: 80mm 110mm; }`.

---

## 📊 Ajustes do Relatório Final (PDF)
Função responsável:
```js
function gerarRelatorioPDF(dados) { ... }
```

### Alterações possíveis:
- **Cabeçalho com logo**: ajustado no bloco inicial do relatório. Substituir a logo em `/MOVE_BUSS_LOGO02.png` se quiser trocar.
- **Centralização do título**: controlado via `style="text-align:center"`.
- **Linhas divisórias**: adicionadas com `<hr>` ou bordas CSS.
- **Fonte e espaçamento**: procurar pelas tags `<p>` e `<h1>` dentro do HTML do relatório.

---

## 🖊️ Campo de Assinatura
No final do relatório foi adicionado:
```
____________________________________
Assinatura
```
Pode ser personalizado livremente dentro da função `gerarRelatorioPDF`.

---

## 🔄 Importante
Sempre que alterar o `app.js`:
1. Salvar as mudanças.
2. Recarregar o navegador com **CTRL + SHIFT + R** (ou CTRL + F5) para limpar o cache.
