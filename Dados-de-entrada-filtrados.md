As entradas sao um intermediario entre o dado da preservacao digital e o dado final. 
* Entradas "prontas" sao aquelas que nao sofrem tratamento adicional, exceto pela filtragem.
* Entradas "tratadas"  sao aquelas submetidas a tratamento de conversao 

## Entradas prontas OSM
```sql
select count(*) from osm_point where jtags?'addr:housenumber' and jtags?'addr:street'; -- 261101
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

## Nodes com endereco

n    | n_notnumber |            city             | jurisdiction_osm_id 
--------|-------------|---------------------------|---------------------
105629 |           8 | BR-SC-Joinville             |              296650
  78115 |        2503 | BR-SP-SaoPaulo              |              298285
  66457 |          40 | BR-PE-Recife                |              303585
   2014 |          38 | BR-RS-PortoAlegre           |              242397
   1430 |          82 | BR-MG-BeloHorizonte         |              368782
   1414 |          15 | BR-RS-SantaMaria            |              242595
  953 |           7 | BR-ES-VilaVelha             |             1825815
  697 |          22 | BR-SP-SaoBernardoCampo      |              297968
  597 |          14 | BR-ES-Vitoria               |             1825817
  572 |          11 | BR-SP-Campinas              |              298227
  568 |          10 | BR-MS-CampoGrande           |              334022
  347 |           0 | BR-SC-JaraguaSul            |              296625
  338 |          26 | BR-SP-Sorocaba              |              298424
  306 |          12 | BR-RJ-Niteroi               |             2220789
  234 |           5 | BR-SP-LaranjalPaulista      |              297897
... |...|...|...

## Ways com endereco

```sql
SELECT count(*) as n,
       count(*) FILTER (WHERE p.jtags->>'addr:housenumber' !~ '^\d+$') as n_notnumber,
       count(*) FILTER (WHERE p.jtags?'building') as n_building,
       c.isolabel_ext city, p.jurisdiction_osm_id 
FROM osm_way p INNER JOIN osm_city c
  ON  c.osm_id=p.jurisdiction_osm_id
WHERE  p.jtags?'addr:housenumber' AND p.jtags?'addr:street'
GROUP BY 4,5 
ORDER BY 1 desc
;
```
