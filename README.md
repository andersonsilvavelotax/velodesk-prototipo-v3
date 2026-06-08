# Velodesk — Protótipo V3 (Ecossistema)

Protótipo local do ecossistema Velodesk com Painel 360°, perfis, IA, analytics e portal cliente.

**Não é a versão de produção** (produção: [velodesk-v2.vercel.app](https://velodesk-v2.vercel.app)).

## Executar localmente

```bash
npx serve -l 8765
```

Abra [http://localhost:8765](http://localhost:8765)

## Funcionalidades do protótipo

- Perfis: Agente, Supervisor, Monitoria, Treinamento, Gestão
- Painel 360° por perfil
- Camada IA (revisor de texto, painel ligação, sentimento)
- Registro rápido adaptativo
- Analytics IA e Portal Cliente
- 100 tickets demo (seed automático na primeira carga)

## Regenerar tickets demo

No console do navegador (F12):

```javascript
seedDemoTickets({ count: 100, force: true })
```

## Estrutura

| Arquivo | Descrição |
|---------|-----------|
| `index.html` | Interface principal |
| `styles.css` | Layout global |
| `login-simple-fixed.js` | Lógica core (tickets, kanban, config) |
| `velodesk-ecosystem.js` | Módulos V3 (perfis, IA, workspace) |
| `velodesk-ecosystem.css` | Estilos V3 |
| `seed-demo-tickets.js` | Geração de tickets para testes |
