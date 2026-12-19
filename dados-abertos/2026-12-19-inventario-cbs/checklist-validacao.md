# Inventário de abertura de 2027: quatro checagens na exportação do ERP

Guia curto para a pessoa que prepara o arquivo do inventário e para quem vai conferir os documentos com a contabilidade. Use apenas registros internos no seu ambiente. Não envie notas, chaves fiscais ou documentos reais para este repositório.

**Separe três trilhas no arquivo:** a quantidade observada em 31/12/2026, a documentação de compra e a avaliação tributária. Se uma delas estiver incompleta, deixe a linha como pendente; um campo vazio não equivale a zero nem comprova direito a crédito.

```csv
data_posicao;id_exemplo;origem;propriedade;quantidade;custo_unitario_exemplo;classificacao_fiscal;doc_interno;status_revisao
2026-12-31;DEMO-01;nacional;propria;24;25.00;preencher;DOC-DEMO-01;revisar
2026-12-31;DEMO-02;importada;propria;12;80.00;preencher;DOC-DEMO-02;revisar
2026-12-31;DEMO-03;nacional;terceiro;9;;preencher;;separar
```

As linhas são fictícias. O modelo não calcula imposto nem substitui o Livro de Inventário.

1. **Posição:** archive o relatório de 31/12. Compare a contagem com os movimentos ao redor da virada; não acrescente compras do dia seguinte ao arquivo.
2. **Propriedade:** opere com a quantidade real, mas separe linhas de terceiros e mantenha a trilha de quem conferiu essa classificação.
3. **Origem e prova:** exporte totalizadores separados para bens nacionais e importados. Não misture os casos nem replique a mesma forma de cálculo para ambos. Guarde o vínculo com o documento dentro do ERP fiscal.
4. **Rastreabilidade:** mantenha um campo de status para as exceções. Concilie a quantidade com o relatório, o custo com a documentação e encaminhe as linhas pendentes à contabilidade antes da apropriação.

O [dossiê da LCF](https://www.lcfconsulting.com.br/dossies/credito-cbs-simples-nacional-inventario-31-dezembro-2026/?utm_source=github_autor&utm_medium=referral&utm_campaign=cbs_estoque_2027&utm_content=qa_erp) explica a quem se aplica o ato da Receita, as datas e os limites do crédito. Fonte normativa: [Decreto nº 12.955/2026, arts. 605–613, texto atualizado](https://www2.camara.leg.br/legin/fed/decret/2026/decreto-12955-29-abril-2026-799019-normaatualizada-pe.html).
