# K1 LAB — relatório

- Quando: 29/11/2026 21:55 UTC
- APK testado: **teste-77**
- Modo: logado
- Execução: https://github.com/kauanalvesmansano-hub/k1-seguranca/actions/runs/46313451217

**Celulares usados: 1 · testes: 5 · passaram: 2 · falharam: 3 · crashes: 0**

| Celular | Android | Tela | Testes | Falhas | Crashes | Erros no log | Vazamento no log |
|---|---|---|---|---|---|---|---|
| 2-padrao | 13 | Physical size: 1080x2400 · Physical density: 420 | 5 | 3 | 0 | 0 | 0 |

## Por teste

| Teste | Resultado por celular |
|---|---|
| Empresa LAB — entra, abre todas as abas, reabre logado | 2-padrao: ❌ Assertion is false: "Painel" is visible |
| Vigilante LAB — entra e abre as abas (sem tocar no SOS) | 2-padrao: ✅ |
| Vigilante LAB — inicia turno, escreve no livro, encerra turno | 2-padrao: ❌ No visible element found: "Iniciar Turno" |
| Vigilante LAB — portaria: entrada e saída de visitante | 2-padrao: ❌ No visible element found: "Iniciar Turno" |
| Vigilante LAB — registra ocorrência e ela aparece na lista | 2-padrao: ✅ |
