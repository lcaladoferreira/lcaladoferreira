# Como separar uma proposta de uma data vigente no seu calendário fiscal

Se o parser agrupa "adiamento" e "vencimento" como o mesmo evento, o dashboard pode trocar a regra em vigor por um cenário. Este exemplo usa os seis marcos da LCF em 20/12/2026 e falha se o registro esperado do recorte não tiver o status correto. O arquivo faz parte de uma apuração histórica, não é uma API para saber o que vale hoje.

1. Leia a data de corte junto da observação; guarde o identificador e a fonte oficial.
2. Mantenha cenários em uma coluna ou tabela separada. A próxima decisão precisa de uma nova versão, não de sobrescrever o histórico.
3. Faça o alerta humano distinguir começo da cobrança de prazo para pagar saldo.

```bash
curl -fsSL 'https://www.lcfconsulting.com.br/dossies/reforma-tributaria-adiamento-marco-2027-stf-janeiro/cronologia.json' -o cronologia.json
```

Exemplo de checagem em Python, sem dependências (rode com `python verifica.py < cronologia.json`):

```python
import json, sys

snapshot = json.load(sys.stdin)
rows = snapshot["dados"]
columns = ("id", "status_no_corte", "data_ou_periodo_referencia", "fonte_url")
assert len({r["id"] for r in rows}) == len(rows)
assert all(all(k in r for k in columns) for r in rows)
current = next(r for r in rows if r["id"] == "calendario-vigente")
scenario = next(r for r in rows if r["id"] == "calendario-proposto")
assert current["status_no_corte"] == "vigente_no_corte"
assert scenario["status_no_corte"] == "condicionado"
print("Referência:", current["data_ou_periodo_referencia"])
print("Cenário, sem publicar como vigente:", scenario["data_ou_periodo_referencia"])
```

Naquele corte, a saída indica janeiro como referência e março como cenário. Para entender o contexto, veja [a matriz e a apuração da LCF](https://www.lcfconsulting.com.br/dossies/reforma-tributaria-adiamento-marco-2027-stf-janeiro/?utm_source=github_autor&utm_medium=referral&utm_campaign=reforma_janeiro_marco_2027&utm_content=teste_status). A curadoria dos dados é CC BY 4.0; os links das fontes originais estão em cada linha. Não há dados pessoais neste exemplo.
