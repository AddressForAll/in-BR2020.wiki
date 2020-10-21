As entradas sao um intermediario entre o dado da preservacao digital e o dado final. 
* Entradas "prontas" sao aquelas que nao sofrem tratamento adicional, exceto pela filtragem.
* Entradas "tratadas"  sao aquelas submetidas a tratamento de conversao 

## Entradas prontas OSM
```sql
select count(*) from osm_point where jtags?'addr:housenumber' and jtags?'addr:street';
-- falta fragmentar por municipio
```

Nota: o percentual de casos sem rua eh da ordem de 0,2% portanto nao vale tentar resgatar a rua do ponto.<br/> Query de contagem: `select count(*) from osm_point where jtags?'addr:housenumber' and not (jtags?'addr:street')`.


