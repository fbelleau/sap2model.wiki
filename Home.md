# CYPHER Queries example for the sap2model Neo4J graph database

## Infoarea analysis

### BW Infoarea graph
`MATCH (n:Infoarea)--(m:Infoarea) RETURN n,m` 

### BW Infoarea graph for a specific system
`MATCH (n:Infoarea)--(m:Infoarea) WHERE n.system = 'FI' RETURN n,m` 

### BW Infoarea system list
`MATCH (n:Infoarea) RETURN n.system, count(*)`

## BW ADSO analysis

### List of ADSO by Infoarea for HR system

`MATCH (i:Infoarea), (i2:Infoarea)--(a:ADSO) WHERE a.system = 'HR' AND i.system = 'HR' RETURN i,i2,a`

### List of columns by ADSO for HR system

`MATCH (a:ADSO)--(c:Column) WHERE a.system = 'HR' RETURN a,c`

### Shared columns between ADSO for HR system

`MATCH  (a1:ADSO)--(c1:Column)--(e:Element)--(c2:Column)--(a2:ADSO) WHERE a1.system = 'HR' AND c2 <> c1 RETURN a1,c1,e,a2,c2`

## Specific column by element name
`MATCH (i:Infoarea)--(a1:ADSO)--(c1:Column)--(e:Element) WHERE c1.label = 'NAS' RETURN a1,c1,e,i `
 
## Transformation diagram 

### Partial workflow diagram for a system

`MATCH (i:Infoarea)--(a:ADSO)--(t:Transformation)-[]-(to:TransObject) WHERE a.system = 'FI' RETURN i,a,t,to`

### Datasource input for ADSO

`MATCH (a:ADSO)--(t:Transformation)--(to:TransObject)--(d:Datasource) RETURN a,t,to,d`




