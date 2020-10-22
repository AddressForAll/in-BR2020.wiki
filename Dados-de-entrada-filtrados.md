As entradas sao um intermediario entre o dado da preservacao digital e o dado final. 
* Entradas "prontas" sao aquelas que nao sofrem tratamento adicional, exceto pela filtragem.
* Entradas "tratadas"  sao aquelas submetidas a tratamento de conversao 

## Entradas prontas OSM
```sql
select count(*) from osm_point where jtags?'addr:housenumber' and jtags?'addr:street';
-- select count(*) from optim.jurisdiction where isolabel_ext like 'BR-__-%';
-- revisar como foi obtida a tabela osm_city a partir de optim.jurisdiction
-- revisar como foi obtido osm_point ja com jurisdiction_osm_id e jtags
SELECT count(*) as n, count(*) FILTER (WHERE p.jtags->>'addr:housenumber' !~ '^\d+$') as n_notnumber,
       c.isolabel_ext city, p.jurisdiction_osm_id 
FROM osm_point p INNER JOIN osm_city c
  ON  c.osm_id=p.jurisdiction_osm_id
WHERE p.jtags?'addr:housenumber' and p.jtags?'addr:street'
GROUP BY 3,4 
ORDER BY 1 desc
;

-- Analisando apenas uma cadade, por exemplo POA:
select osm_id, jtags from osm_point where jurisdiction_osm_id=242397 AND jtags?'addr:housenumber' AND jtags?'addr:street';
select distinct jtags->>'addr:street' from osm_point where jurisdiction_osm_id=242397 AND jtags?'addr:housenumber' AND jtags?'addr:street';

select distinct  (regexp_split_to_array(jtags->>'addr:street', '(\s+\-\s+)|(\s*,\s*)'))[1] as x from osm_point where jurisdiction_osm_id=242397 AND jtags?'addr:housenumber' AND jtags?'addr:street';
select distinct  substring(jtags->>'addr:housenumber' from '^\d+') as x from osm_point where jurisdiction_osm_id=242397 AND jtags?'addr:housenumber' AND jtags?'addr:street'; -- sistema numerico convencional
```

Nota: o percentual de casos sem rua eh da ordem de 0,2% portanto nao vale tentar resgatar a rua do ponto.<br/> Query de contagem: `select count(*) from osm_point where jtags?'addr:housenumber' and not (jtags?'addr:street')`.


