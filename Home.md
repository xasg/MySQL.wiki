Welcome to the MySQL wiki!
Sentencias SQL prácticas.

//Extracción de texto e impresión en otro campo de la misma linea
UPDATE cor_expediente SET id_cat_banco=SUBSTRING(`dt_admCLABE`,1,3) where id_cor_expediente="8759"

UPDATE cor_expediente SET id_cat_banco=SUBSTRING(`dt_admCLABE`,1,3) where id_cat_convocatoria="58" 
