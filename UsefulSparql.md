from [[http://virtuoso.openlinksw.com/dataspace/doc/dav/wiki/Main/VirtTipsAndTricksGuideRenameGraph|virtuoso]] - how to rename a graph

    log_enable(2,1);
    UPDATE DB.DBA.RDF_QUAD TABLE OPTION (index RDF_QUAD_GS) 
    SET g = iri_to_id ('http://rdf.glytoucan.org-20150715') 
    WHERE g = iri_to_id ('http://rdf.glytoucan.org', 0);  
    checkpoint;
    commit WORK;

load a file

    log_enable(2,1);
    DB.DBA.TTLP_MT (file_to_string_output('/virtuoso/WURCS-RDF-0.4.1.ttl'), '', 'http://www.glycoinfo.org/wurcs');
    checkpoint;
    commit WORK;

    log_enable(2,1);
    ld_dir('/virtuoso','Repository-RDF.20150908.ttl.gz','http://rdf.glytoucan.org');
    rdf_loader_run();
    select * from DB.DBA.load_list;
    checkpoint;
    commit WORK;

More [Sample Sparql](http://wiki.glytoucan.org/trac/wiki/SampleSparql)