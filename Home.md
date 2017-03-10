The European Variation Archive is an open-access database of all types of genetic variation data from all species. ​All users can download ​data from any​ ​study, or submit their own data to the archive.

Some of the submitted are not only archived, but also processed for future queries by study, gene, chromosomal location or dbSNP identifier, using two different mechanisms: the Variant Browser in our website (http://www.ebi.ac.uk/eva/?Variant%20Browser) or the REST web services API described below. The website also consumes these web services.


## Archive global information

### Species

* http://www.ebi.ac.uk/eva/webservices/rest/v1/meta/species/count

Returns the number of species that have been registered in the archive.

* http://www.ebi.ac.uk/eva/webservices/rest/v1/meta/species/list

List the species registered in the archive that are or will be ready to load in the variant browser. If the argument "loaded=true" is provided, the results will be restricted to the species already loaded in the Variant Browser.

### Studies

* http://www.ebi.ac.uk/eva/webservices/rest/v1/meta/studies/count

Returns the number of studies that have been registered in the archive.

* http://www.ebi.ac.uk/eva/webservices/rest/v1/meta/studies/all

Displays information about all the studies that have been registered in the archive. By default, it searches in the list of short variation studies. The "structural=true" argument must be provided to search in the DGVA repository, containing structural variation studies.

* http://www.ebi.ac.uk/eva/webservices/rest/v1/meta/studies/list?species=hsapiens_grch37

Lists the studies available in the Variant Browser for a given species.

The species argument is mandatory and must be a combination of the fields "taxonomyCode" (hsapiens) and "assemblyCode" (grch37) from the meta/species/list web service results, described above.


### Files

* http://www.ebi.ac.uk/eva/webservices/rest/v1/meta/files/count

Returns the number of files that have been registered in the archive.

## Studies

* http://www.ebi.ac.uk/eva/webservices/rest/v1/studies/PRJEB4019/summary<br/>
* http://www.ebi.ac.uk/eva/webservices/rest/v1/studies/estd219/summary?structural=true

Displays information about a study. By default, it searches in the list of short variation studies. The "structural=true" argument must be provided to search in the DGVA repository, containing structural variation studies.

* http://www.ebi.ac.uk/eva/webservices/rest/v1/studies/PRJEB4019/view?species=hsapiens_grch37

Displays the most basic information about a study available in the Variant Browser: name, unique identifier and number of files.

The species argument is mandatory and must be a combination of the fields "taxonomyCode" (hsapiens) and "assemblyCode" (grch37) from the meta/species/list web service results, described above.

* http://www.ebi.ac.uk/eva/webservices/rest/v1/studies/PRJEB5829/files?species=hsapiens_grch37

Displays information about the files available in the Variant Browser for a given study.

The species argument is mandatory and must be a combination of the fields "taxonomyCode" (hsapiens) and "assemblyCode" (grch37) from the meta/species/list web service results, described above.

## Files

* http://www.ebi.ac.uk/eva/webservices/rest/v1/files/all?species=mmusculus_grcm38

Displays information about all the files available in the Variant Browser for a given species.

The species argument is mandatory and must be a combination of the fields "taxonomyCode" (hsapiens) and "assemblyCode" (grch37) from the meta/species/list web service results, described above.

* http://www.ebi.ac.uk/eva/webservices/rest/v1/files/ALL.chr1.integrated_phase1_v3.20101123.snps_indels_svs.genotypes.vcf.gz/url

Displays the URL where the given file(s) are available for download.

## Variants

* http://www.ebi.ac.uk/eva/webservices/rest/v1/segments/11:128446-128446/variants?species=hsapiens_grch37<br/>
* http://www.ebi.ac.uk/eva/webservices/rest/v1/genes/PAX6/variants?species=hsapiens_grch37&limit=10

Retrieves the variants in a genomic region or a gene. A genomic region must be specified as chromosome:start-end.

The species argument is mandatory and must be a combination of the fields "taxonomyCode" (hsapiens) and "assemblyCode" (grch37) from the meta/species/list web service results, described above.

Other optional arguments allow to filter by different criteria:

**annot-ct**: Consequence type. Must be a SO accession like "SO:0001792" (without quotes).

**polyphen2**: Polyphen2 score. By default, it compares against the exact value, but < and > symbols can be provided like ">0.2" (without quotes).

**sift**: SIFT score. By default, it compares against the exact value, but < and > symbols can be provided like ">0.2" (without quotes).

**studies**: List of studies to restrict the search to.

For big queries (such as those by gene), it is highly recommended to paginate the results, using the following options:

**limit**: Maximum number of variants per page

**skip**: Number of variants to skip (limit * page number)

* http://www.ebi.ac.uk/eva/webservices/rest/v1/variants/rs192640268/info?species=hsapiens_grch37
* http://www.ebi.ac.uk/eva/webservices/rest/v1/variants/2:48000137:A:G/info?species=hsapiens_grch37

Displays information about a single variant, given an identifier (rs, ss or any other) or genomic coordinates, reference and alternate alleles.

The species argument is mandatory and must be a combination of the fields "taxonomyCode" (hsapiens) and "assemblyCode" (grch37) from the meta/species/list web service results, described above.

* http://www.ebi.ac.uk/eva/webservices/rest/v1/variants/10:100000005:G:C/exists?species=hsapiens_grch37

Checks if a given variant is available in the Variant Browser for a given species. The variant must be specified as chromosome:position:reference[:alternate].

The species argument is mandatory and must be a combination of the fields "taxonomyCode" (hsapiens) and "assemblyCode" (grch37) from the meta/species/list web service results, described above.

## GA4GH

EVA implements the GA4GH Beacon and Variants API. Please note that these web services work only for human data.

* http://www.ebi.ac.uk/eva/webservices/rest/v1/ga4gh/beacon?referenceName=10&start=356074&allele=C&datasetIds=PRJEB4019

Checks if a given variant is available in the Variant Browser for a given species. The variant must be specified with a reference name (chromosome), start position and alternate allele.

The optional argument "datasetIds" allows to restrict the query to a list of specific studies.

* http://www.ebi.ac.uk/eva/webservices/rest/v1/ga4gh/variantsets/search?datasetIds=PRJEB4019

Displays information about the files available in the Variant Browser for a given dataset (equivalent to a study). The "datasetIds" argument is mandatory.

* http://www.ebi.ac.uk/eva/webservices/rest/v1/ga4gh/callsets/search?variantSetIds=ERZ015356

Displays information about the callsets (equivalent to samples) for a given variantset (equivalent to a file). The "variantSetIds" argument is mandatory.
