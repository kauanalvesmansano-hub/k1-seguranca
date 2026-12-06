# K1 LAB — relatório

- Quando: 06/12/2026 08:08 UTC
- APK testado: **teste-94**
- Modo: completo
- Execução: https://github.com/kauanalvesmansano-hub/k1-seguranca/actions/runs/47624240301

**Celulares usados: 5 · testes: 38 · passaram: 27 · falharam: 11 · crashes: 0**

| Celular | Android | Tela | Testes | Falhas | Crashes | Erros no log | Vazamento no log |
|---|---|---|---|---|---|---|---|
| 1-compacto | 10 | Physical size: 480x800 · Physical density: 240 | 8 | 1 | 0 | 0 | 0 |
| 2-padrao | 13 | Physical size: 1080x2400 · Physical density: 420 | 13 | 6 | 0 | 0 | 0 |
| 3-tela-grande | 14 | Physical size: 2560x1800 · Physical density: 320 | 8 | 1 | 0 | 0 | 0 |
| 4-rede-instavel | 13 | Physical size: 1080x2340 · Physical density: 440 | 4 | 2 | 0 | 0 | 0 |
| 5-falhas | 12 | Physical size: 1080x2280 · Physical density: 440 | 5 | 1 | 0 | 0 | 0 |

## Por teste

| Teste | Resultado por celular |
|---|---|
| Cadastro da empresa — validações (sem criar conta) | 1-compacto: ✅ · 2-padrao: ✅ · 3-tela-grande: ✅ |
| Contato de emergência — código inválido | 1-compacto: ✅ · 2-padrao: ✅ · 3-tela-grande: ✅ |
| Empresa LAB — entra, abre todas as abas, reabre logado | 2-padrao: ❌ Assertion is false: "Painel" is visible |
| Empresa — login vazio e senha errada | 1-compacto: ❌ Assertion is false: ".*(incorretos/cadastrado/internet/instantes).*" is visible · 2-padrao: ❌ Assertion is false: ".*(incorretos/cadastrado/internet/instantes).*" is visible · 3-tela-grande: ❌ Assertion is false: ".*(incorretos/cadastrado/internet/instantes).*" is visible · 4-rede-instavel: ❌ Assertion is false: ".*(incorretos/cadastrado/internet/instantes).*" is visible · 5-falhas: ❌ Assertion is false: ".*(incorretos/cadastrado/internet/instantes).*" is visible |
| Falhas — app sem nenhuma permissão | 5-falhas: ✅ |
| Falhas — minimizar, reabrir, girar, voltar e toques rápidos | 5-falhas: ✅ |
| Família — código de convite inválido | 1-compacto: ✅ · 2-padrao: ✅ · 3-tela-grande: ✅ |
| Funcionário — login vazio e inválido | 1-compacto: ✅ · 2-padrao: ✅ · 3-tela-grande: ✅ · 4-rede-instavel: ✅ · 5-falhas: ✅ |
| Início — 5 opções de acesso | 1-compacto: ✅ · 2-padrao: ✅ · 3-tela-grande: ✅ · 4-rede-instavel: ✅ · 5-falhas: ✅ |
| Rede — login sem internet, depois reconecta | 4-rede-instavel: ❌ Assertion is false: ".*(incorretos/cadastrado).*" is visible |
| Senha nova — abre por link e recusa código errado | 1-compacto: ✅ · 2-padrao: ✅ · 3-tela-grande: ✅ |
| Vigilante LAB — entra e abre as abas (sem tocar no SOS) | 2-padrao: ❌ Assertion is false: "Início" is visible |
| Vigilante LAB — inicia turno, escreve no livro, encerra turno | 2-padrao: ❌ Assertion is false: "Início" is visible |
| Vigilante LAB — portaria: entrada e saída de visitante | 2-padrao: ❌ Assertion is false: "Início" is visible |
| Vigilante LAB — registra ocorrência e ela aparece na lista | 2-padrao: ❌ Assertion is false: "Início" is visible |
| Vigilante individual — validações do cadastro | 1-compacto: ✅ · 2-padrao: ✅ · 3-tela-grande: ✅ |
