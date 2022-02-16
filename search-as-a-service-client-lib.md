
# How To Import client lib Jar in Eclipse IDE

* There are two methods to import client lib Jar in Eclipse IDE are given below 👎 

### Method:-1

* Right click on your project->Build Path->Configure Build Path.

* Click on libraries (it's generally .jar file).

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

* After Adding the jar File we need to add dependencies in the build.gradle file.

* click on your project->build.gradle-> dependencies

* Add dependencies in the dependencies section

* For Example:-

```

 dependencies {
	// Add local jar
	implementation files('lib/saas-clientlib-fat-0.0.1-SNAPSHOT.jar')
    }


```
# ManageTables 

### How to CREATE a ManageTable in client lib using Jar

* For creating ManageTable we are using the verb layer. In the verb layer, there is create a method which is taking collection Name and capacity planning(SKU)return solrCollectionServicePort.

For Example:-

*  We are creating the class ManageTableDTO with parameters tableName, SKU, schemaName,attributes.

```

@Data
@NoArgsConstructor
@AllArgsConstructor
@EqualsAndHashCode
public class ManageTableDTO {
	private int responseStatusCode;
	private String responseMessage;

	private String tableName;
	private String sku;
	private String schemaName;
	private List<SchemaFieldDTO> attributes;

}

```

# Tables:-

### How to create a table in client lib using Jar


* For creating tables we are using verb layer. In the verb layer, there is create a method which is taking collection Name and capacity planning(sku)return solrCollectionServicePort.


For Example:-

*  We are creating class SolrCreateCollectionDTO with two parameters collection name and SKU for capacity planning.

```

@Data
@NoArgsConstructor
@EqualsAndHashCode
public class SolrCreateCollectionDTO {

    private String collectionName;
    private String sku;
}

```

* For Example:-

* For this api we are creating  table, so for that we have write create method and passing SolrCreateCollectionDTO and calling  verb layer.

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

*  verb layer:-

* In this verb layer  we have a method create  which is taking parameter collectionName and sku Capacity planning and return ServicePort which is calling  service method for create the table.

For Example :-
```

public SolrResponseDTO create(String collectionName, String sku) {
		log.debug("create");
		return solrCollectionServicePort.create(collectionName, sku);
	}

```


### How to Update table in client lib using Jar

For Example:-

* For Update tables we are use RenameSolrCollection verb layer in that there is a method rename which is taking collectionName and collectionNewName which is retrun solrCollectionServicePort.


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

*  verb layer:-

* In this verb layer  we have a method rename which is taking parameter collectionName and collectionNewName  and return ServicePort which is calling  service method for rename the table.

For Example :-

```
	public SolrResponseDTO rename(String collectionName, String collectionNewName) {
		log.debug("rename");
		return solrCollectionServicePort.rename(collectionName, collectionNewName);
	}

}

```

### How to Get table in client lib using Jar

*  For Get tables we are using verb layer. In the verb layer there is getCollections() method which is return all the collection 

* For Example:-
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
*  verb layer:-

* In this verb layer  we have a method getCollections  which  return ServicePort and calling  service method for getCollections of the table.
```
    public SolrGetCollectionsResponseDTO getCollections() {
        log.debug("getCollections");
        return solrCollectionServicePort.getCollections();
    }
}

```

### How to Delete table in client lib using Jar

*   For Delete collection we are using verb layer. In the verb layer there is delete method which can take collectionName. 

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

*  verb layer:-

* In this verb layer  we have a method delete which is taking parameter collectionName and return ServicePort which is calling  service method for delete the table.

```

 public SolrResponseDTO delete(String collectionName) {
        log.debug("delete");
        return solrCollectionServicePort.delete(collectionName );
    }

```
# Schema:-

### How to create schema  in client lib using Jar



* For Example:

*  we are creating  Entity class SolrSchemaResponseDTO with four parameters tableName , name , statusCode and  attributes for schema .
```
@Data
@NoArgsConstructor
@EqualsAndHashCode
public class SolrSchemaResponseDTO {

	private String tableName;
	private String name;
	private SolrFieldDTO[] attributes;
	private int statusCode;
	
	
}
```

* For this api we are creating  schema, so for that we have write create method and passing SolrSchemaDTO and calling  verb layer.


```
public ResponseEntity<SolrSchemaResponseDTO> create(
			@RequestBody SolrSchemaDTO newSolrSchemaDTO) {
		log.debug("Solr Schema Create");
		log.debug("Received Schema as in Request Body: {}", newSolrSchemaDTO);
		SolrSchemaResponseDTO solrResponseDTO = 
				createSolrSchema.create(
						newSolrSchemaDTO.getTableName(), 
						newSolrSchemaDTO.getName(), 
						newSolrSchemaDTO);
		if(solrResponseDTO.getStatusCode() == 200)
			return ResponseEntity.status(HttpStatus.OK).body(solrResponseDTO);
		else
			return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(solrResponseDTO);
	}

```
* verb layer:-

* In this verb layer  we have a method create  which is taking parameter tableName , name,  and SolrSchemaDTO which is return ServicePort and calling  service method for create the schema.


```
public SolrSchemaResponseDTO create(String tableName,String name, SolrSchemaDTO newSolrSchemaDTO) {
		log.debug("create Schema");
		return solrSchemaServicePort.create(tableName, name, newSolrSchemaDTO);
	}
}

```

### How to Update schema  in client lib using Jar

* For this api we are updating schema, so for that we have write update method and passing SolrSchemaDTO and calling  verb layer.

```
public ResponseEntity<SolrSchemaResponseDTO> update(
			@PathVariable String tableName, 
			@PathVariable String name, 
			@RequestBody SolrSchemaDTO newSolrSchemaDTO) {
		log.debug("Solr schema update");
		log.debug("Received Schema as in Request Body: {}", newSolrSchemaDTO);
		SolrSchemaResponseDTO solrSchemaDTO = updateSolrSchema.update(tableName, name, newSolrSchemaDTO);
		SolrSchemaResponseDTO solrResponseDTO = new SolrSchemaResponseDTO(solrSchemaDTO);
		if(solrResponseDTO.getStatusCode() == 200)
			return ResponseEntity.status(HttpStatus.OK).body(solrResponseDTO);
		else
			return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(solrResponseDTO);
	}
```
* verb layer:-

* In this verb layer  we have a method update which is taking parameter tableName , name,  and SolrSchemaDTO which is return ServicePort and calling  service method for update the schema.

```
public SolrSchemaResponseDTO update(String tableName, String name, SolrSchemaDTO solrSchemaDTO) {
		log.debug("update Schema");
		return solrSchemaServicePort.update(tableName, name, solrSchemaDTO);
	}
```


### How to Delete schema  in client lib using Jar

* For this api we are Deleting schema, so for that we have write delete method and passing SolrSchemaDTO and calling  verb layer.

```

public ResponseEntity<SolrSchemaResponseDTO> delete(
			@PathVariable String tableName, 
			@PathVariable String name) {
		log.debug("Schema Delete");
		SolrSchemaResponseDTO solrSchemaResponseDTO = deleteSolrSchema.delete(tableName, name);
		if(solrSchemaResponseDTO.getStatusCode() == 200)
			return ResponseEntity.ok().body(solrSchemaResponseDTO);
		else
			return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(solrSchemaResponseDTO);
		
	}
```
* verb layer:-


* In this verb layer  we have a method delete which is taking parameter tableName and  name which is return ServicePort and calling  service method for delete the schema.


```
public SolrSchemaResponseDTO delete(String tableName, String name) {
		log.debug("Calling delete schema field Port");
		return solrSchemaServicePort.delete(tableName, name);
	}
```

### How to Get schema  in client lib using Jar

* For this api we are Get schema, so for that we have write Get method and passing SolrSchemaDTO and calling  verb layer.

```
public ResponseEntity<SolrSchemaResponseDTO> get(
			@PathVariable String tableName, 
			@PathVariable String name) {
		log.debug("get solar schema");
		SolrSchemaResponseDTO solrResponseDTO = getSolarSchema.get(tableName, name);
		if(solrResponseDTO.getStatusCode() == 200)
			return ResponseEntity.status(HttpStatus.OK).body(solrResponseDTO);
		else
			return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(solrResponseDTO);
	}
```

* verb layer:-

* In this verb layer  we have a method get which is taking parameter tableName and  name which is return ServicePort and calling  service method for get the schema.

```
public SolrSchemaResponseDTO get(String tableName, String name) {
		log.debug("get Schema");
		return solrSchemaServicePort.get(tableName, name);
	}
```

# DocumentUploads:-

![NRT](https://user-images.githubusercontent.com/87525355/149464476-8850ef9c-16a7-4348-8666-99bc9130633f.png)

### How to Upload Documents  in client lib using Jar

* For this api we are DocumentUploads , so for that we have write Get method and passing SolrSchemaDTO and calling  verb layer.

* For Upload Documents  we are using verb layer. In the verb layer there is create method which is taking collection Name and NRT and payload return solrCollectionServicePort.

For Example:-


*  we are creating  Entity class SolrResponseDTO with three parameters statusCode, name , message for  Upload Documents .

![NRT False](https://user-images.githubusercontent.com/87525355/149464632-657fc2a0-edb5-4c55-9ce6-b7fc3a1a2747.png)

```
public class SolrResponseDTO {

    private int statusCode;
    private String name;
    private String message;
}

```

* For this api we are upload documents, so for that we have write documents method and passing payload and isNRT calling  verb layer

```

public ResponseEntity<SolrResponseDTO> documents(@PathVariable String collectionName, @RequestBody String payload, @RequestParam boolean isNRT) {

        log.debug("Solr documents add");

        Instant start = Instant.now();
        SolrResponseDTO solrResponseDTO=createSolrDocument.addDocuments(collectionName, payload, isNRT);
        Instant end = Instant.now();
        Duration timeElapsed = Duration.between(start, end);
        String result="Time taken: "+timeElapsed.toMillis()+" milliseconds";
       log.debug(result);

        if(solrResponseDTO.getStatusCode()==200){
            return ResponseEntity.status(HttpStatus.OK).body(solrResponseDTO);
        }else{
            return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(solrResponseDTO);
        }

```

* verb layer:-

* In this verb layer  we have a method addDocuments which is taking parameter collectionName , payload and  isNRT which is return ServicePort and calling  service method for addDocuments.

```
   public SolrResponseDTO addDocuments(String collectionName, String payload, boolean isNRT) {
        log.debug("create");
        return solrDocumentServicePort.addDocuments(collectionName, payload, isNRT);
    }

```
