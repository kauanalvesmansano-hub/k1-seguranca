# K1 LAB — relatório

- Quando: 29/11/2026 21:24 UTC
- APK testado: **teste-77**
- Modo: telas
- Execução: https://github.com/kauanalvesmansano-hub/k1-seguranca/actions/runs/46310523595

**Celulares usados: 5 · testes: 42 · passaram: 40 · falharam: 2 · crashes: 0**

| Celular | Android | Tela | Testes | Falhas | Crashes | Erros no log | Vazamento no log |
|---|---|---|---|---|---|---|---|
| 1-compacto | 10 | Physical size: 480x800 · Physical density: 240 | 8 | 0 | 0 | 0 | 0 |
| 2-padrao | 13 | Physical size: 1080x2400 · Physical density: 420 | 10 | 2 | 0 | 0 | 0 |
| 3-tela-grande | 14 | Physical size: 2560x1800 · Physical density: 320 | 8 | 0 | 0 | 0 | 0 |
| 4-rede-instavel | 13 | Physical size: 1080x2340 · Physical density: 440 | 8 | 0 | 0 | 0 | 0 |
| 5-falhas | 12 | Physical size: 1080x2280 · Physical density: 440 | 8 | 0 | 0 | 0 | 0 |

## Por teste

| Teste | Resultado por celular |
|---|---|
| Cadastro da empresa — validações (sem criar conta) | 1-compacto: ✅ · 2-padrao: ✅ · 3-tela-grande: ✅ · 4-rede-instavel: ✅ · 5-falhas: ✅ |
| Contato de emergência — código inválido | 1-compacto: ✅ · 2-padrao: ✅ · 3-tela-grande: ✅ · 4-rede-instavel: ✅ · 5-falhas: ✅ |
| Empresa LAB — entra, abre todas as abas, reabre logado | 2-padrao: ❌ Assertion is false: "Painel" is visible |
| Empresa — login vazio e senha errada | 1-compacto: ✅ · 2-padrao: ✅ · 3-tela-grande: ✅ · 4-rede-instavel: ✅ · 5-falhas: ✅ |
| Família — código de convite inválido | 1-compacto: ✅ · 2-padrao: ✅ · 3-tela-grande: ✅ · 4-rede-instavel: ✅ · 5-falhas: ✅ |
| Funcionário — login vazio e inválido | 1-compacto: ✅ · 2-padrao: ✅ · 3-tela-grande: ✅ · 4-rede-instavel: ✅ · 5-falhas: ✅ |
| Início — 5 opções de acesso | 1-compacto: ✅ · 2-padrao: ✅ · 3-tela-grande: ✅ · 4-rede-instavel: ✅ · 5-falhas: ✅ |
| Senha nova — abre por link e recusa código errado | 1-compacto: ✅ · 2-padrao: ❌ Element not found: Text matching regex: CÓDIGO DO E-MAIL · 3-tela-grande: ✅ · 4-rede-instavel: ✅ · 5-falhas: ✅ |
| Vigilante LAB — entra e abre as abas (sem tocar no SOS) | 2-padrao: ✅ |
| Vigilante individual — validações do cadastro | 1-compacto: ✅ · 2-padrao: ✅ · 3-tela-grande: ✅ · 4-rede-instavel: ✅ · 5-falhas: ✅ |
