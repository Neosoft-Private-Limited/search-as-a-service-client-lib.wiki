# How To Import client lib Jar in Eclipse IDE

* There are two method to import client lib Jar in Eclipse IDE are given below 👎 

### Method:-1

* Right click on your project->Build Path->Configure Build Path.

* Click on  libraries (its generally .jar file).

* Select Add External JARs.

* Select the jar file from the required folder.

* Click and Apply and Ok.

### Method:-2

* Right click on your project->properties->java build path

* select the libraries (its generally .jar file)

* click on the dropdown of the libraries to expand the settings-> select Add External JARs.

* Select the jar file from the required folder.

* Click and Apply and Ok.

# Add dependencies

* After Adding jar File we need to add dependencies in build.gradle file.

* click on your project->build.gradle-> dependencies

* Add dependencies in dependencies section

* For Example:

```

 dependencies {
	// Add local jar
	implementation files('lib/saas-clientlib-fat-0.0.1-SNAPSHOT.jar')
    }

```

# Collections:-

### How to create collection in client lib using Jar

* For creating collection we need to pass collectionName and Capacity plan

For Example:-
* For creating collection we are using usecase . In the usecase there is create method which is taking collection name and capacity planning(sku)return solrCollectionServicePort

```

@Data
@NoArgsConstructor
@EqualsAndHashCode
public class SolrCreateCollectionDTO {

    private String collectionName;
    private String sku;

    public SolrCreateCollectionDTO(String collectionName, String sku) {
        this.collectionName = collectionName;
        this.sku = sku;
    }


}

```

* For Example:

```


ResponseEntity<SolrResponseDTO> create(@RequestBody SolrCreateCollectionDTO solrCreateCollectionDTO) {

		logger.debug("Solr Collection create");

		SolrResponseDTO solrResponseDTO = createSolrCollection.create(solrCreateCollectionDTO.getCollectionName(),
				solrCreateCollectionDTO.getSku());

		if (solrResponseDTO.getStatusCode() == 200) {
			return ResponseEntity.status(HttpStatus.OK).body(solrResponseDTO);
		} else {
			return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(solrResponseDTO);
		}

	}

```

*  usecase 

For Example :-


```

public SolrResponseDTO create(String collectionName, String sku) {
		log.debug("create");
		return solrCollectionServicePort.create(collectionName, sku);
	}

```


### How to Update collection in client lib using Jar

* For Update collection we need to pass collectionName and collectionNewName .

For Example:-

* For Update collection we are use RenameSolrCollection Usecase in that there is a method rename which is taking collectionName and collectionNewName and retrun solrCollectionServicePort

```



	public ResponseEntity<SolrResponseDTO> rename(@RequestBody SolrRenameCollectionDTO solrRenameCollectionDTO) {

		logger.debug("Solr Collection rename");

		SolrResponseDTO solrResponseDTO = renameSolrCollection.rename(solrRenameCollectionDTO.getCollectionName(),
				solrRenameCollectionDTO.getCollectionNewName());

		if (solrResponseDTO.getStatusCode() == 200) {
			return ResponseEntity.status(HttpStatus.OK).body(solrResponseDTO);
		} else {
			return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(solrResponseDTO);
		}
	}

```

*  usecase 

For Example :-

```

	public RenameSolrCollection(SolrCollectionServicePort solrCollectionServicePort) {
		this.solrCollectionServicePort = solrCollectionServicePort;
	}

	public SolrResponseDTO rename(String collectionName, String collectionNewName) {
		log.debug("rename");
		return solrCollectionServicePort.rename(collectionName, collectionNewName);
	}

}

```

### How to Get collection in client lib using Jar

* For Example:


```

public ResponseEntity<SolrGetCollectionsResponseDTO> getAll() {
		logger.info("get-all endpoint just got a hit..");

		SolrGetCollectionsResponseDTO solrGetCollectionsResponseDTO = getSolrCollections.getCollections();
		if (solrGetCollectionsResponseDTO.getStatusCode() == 200) {
			return ResponseEntity.status(HttpStatus.OK).body(solrGetCollectionsResponseDTO);
		} else {
			return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(solrGetCollectionsResponseDTO);
		}
	}

```

```
    public SolrGetCollectionsResponseDTO getCollections() {
        log.debug("getCollections");
        return solrCollectionServicePort.getCollections();
    }
}

```

### How to Delete collection in client lib using Jar

* For Example:

```

public ResponseEntity<SolrResponseDTO> delete(@PathVariable String collectionName) {

		logger.debug("Solr Collection delete");

		SolrResponseDTO solrResponseDTO = deleteSolrCollection.delete(collectionName);

		if (solrResponseDTO.getStatusCode() == 200) {
			return ResponseEntity.status(HttpStatus.OK).body(solrResponseDTO);
		} else {
			return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(solrResponseDTO);
		}

	}

```
```

 public SolrResponseDTO delete(String collectionName) {
        log.debug("delete");
        return solrCollectionServicePort.delete(collectionName );
    }

```
# Schema:-

### How to schema  in client lib using Jar

* For Example:

```

