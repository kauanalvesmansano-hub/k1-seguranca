# K1 LAB — relatório

- Quando: 04/12/2026 02:05 UTC
- APK testado: **teste-90**
- Modo: completo
- Execução: https://github.com/kauanalvesmansano-hub/k1-seguranca/actions/runs/47247052650

**Celulares usados: 4 · testes: 25 · passaram: 25 · falharam: 0 · crashes: 0**

| Celular | Android | Tela | Testes | Falhas | Crashes | Erros no log | Vazamento no log |
|---|---|---|---|---|---|---|---|
| 1-compacto | 10 | Physical size: 480x800 · Physical density: 240 | 8 | 0 | 0 | 0 | 0 |
| 3-tela-grande | 14 | Physical size: 2560x1800 · Physical density: 320 | 8 | 0 | 0 | 0 | 0 |
| 4-rede-instavel | 13 | Physical size: 1080x2340 · Physical density: 440 | 4 | 0 | 0 | 0 | 0 |
| 5-falhas | 12 | Physical size: 1080x2280 · Physical density: 440 | 5 | 0 | 0 | 0 | 0 |

## Por teste

| Teste | Resultado por celular |
|---|---|
| Cadastro da empresa — validações (sem criar conta) | 1-compacto: ✅ · 3-tela-grande: ✅ |
| Contato de emergência — código inválido | 1-compacto: ✅ · 3-tela-grande: ✅ |
| Empresa — login vazio e senha errada | 1-compacto: ✅ · 3-tela-grande: ✅ · 4-rede-instavel: ✅ · 5-falhas: ✅ |
| Falhas — app sem nenhuma permissão | 5-falhas: ✅ |
| Falhas — minimizar, reabrir, girar, voltar e toques rápidos | 5-falhas: ✅ |
| Família — código de convite inválido | 1-compacto: ✅ · 3-tela-grande: ✅ |
| Funcionário — login vazio e inválido | 1-compacto: ✅ · 3-tela-grande: ✅ · 4-rede-instavel: ✅ · 5-falhas: ✅ |
| Início — 5 opções de acesso | 1-compacto: ✅ · 3-tela-grande: ✅ · 4-rede-instavel: ✅ · 5-falhas: ✅ |
| Rede — login sem internet, depois reconecta | 4-rede-instavel: ✅ |
| Senha nova — abre por link e recusa código errado | 1-compacto: ✅ · 3-tela-grande: ✅ |
| Vigilante individual — validações do cadastro | 1-compacto: ✅ · 3-tela-grande: ✅ |
