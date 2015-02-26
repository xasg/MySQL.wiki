Welcome to the MySQL wiki!
Sentencias SQL prácticas.

//Extracción de texto e impresión en otro campo de la misma linea
UPDATE cor_expediente SET id_cat_banco=SUBSTRING(`dt_admCLABE`,1,3) where id_cat_convocatoria="58" 
//ACTUALIZACIÖN NOMBRE DE BANCO
UPDATE cor_expediente SET dt_nmb_banco=(SELECT nmb_banco FROM cat_banco WHERE cat_banco.id_cat_banco=cor_expediente.id_cat_banco) where id_cat_convocatoria="58" 

UPDATE cor_expediente SET dt_admRFC=SUBSTRING((SELECT id_cve_curp FROM cor_candidato WHERE cor_candidato.id_cor_candidato=cor_expediente.id_cor_candidato),1,13) where id_cat_convocatoria="68" 

//QUERY PARA GENERAR RFCs en expedientes
UPDATE cor_expediente SET dt_admRFC=SUBSTRING((SELECT id_cve_curp FROM cor_candidato WHERE cor_candidato.id_cor_candidato=cor_expediente.id_cor_candidato),1,13) where id_cat_convocatoria="68"
