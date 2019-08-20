# Queries exemple for the sap2model graph database

## Infoarea analysis

### BW Infoarea graph
`MATCH (n:Infoarea)--(m:Infoarea) RETURN n,m` 

### BW Infoarea graph for a specific system
`MATCH (n:Infoarea)--(m:Infoarea) WHERE n.system = 'FI' RETURN n,m` 

### BW Infoarea system list
`MATCH (n:Infoarea) RETURN n.system, count(*)`
