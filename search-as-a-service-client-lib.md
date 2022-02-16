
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

### How to CREATE Table by Importing  JAR

* For CREATE a Table we are using the service layer, In the service layer, there is create a method which is taking two parameter tableName and ManageTableDTO.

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
* For Example:-

* For this API we are creating a table, so for that, we have to write create method and pass ManageTableDTO.


```

	ResponseEntity<ManageTableDTO> create(

		@RequestBody ManageTableDTO newSolrSchemaDTO) {

		ManageTableDTO manageTableDTO= manageServicePort.create(newSolrSchemaDTO.getTableName(),
				newSolrSchemaDTO);
		
		if (solrResponseDTO.getResponseStatusCode() == 200)
			return ResponseEntity.status(HttpStatus.OK).body(solrResponseDTO);
		else
			return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(solrResponseDTO);
	}

```

### How to UPDATE Table by Importing  JAR

* For updating a Table we are using the service layer, In the service layer, there is an update method which is taking two parameter tableName and ManageTableDTO.

```

@Data
@NoArgsConstructor
@EqualsAndHashCode
public class ManageTableResponseDTO {

	private String tableName;
	private String name;
	private List<SchemaFieldDTO> attributes;
	private int statusCode;

}
```

* For Example:-

* For this API we are updating a table, so for that, we have to write an update method and pass ManageTableDTO.

```
	public ResponseEntity<ManageTableResponseDTO> update(@PathVariable String tableName,
			@RequestBody SchemaDTO newSchemaDTO) {
		ManageTableResponseDTO solrSchemaDTO = manageTableServicePort.update(tableName, newSchemaDTO);
		ManageTableResponseDTO solrResponseDTO = new ManageTableResponseDTO(solrSchemaDTO);
		if (solrResponseDTO.getStatusCode() == 200)
			return ResponseEntity.status(HttpStatus.OK).body(solrResponseDTO);
		else
			return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(solrResponseDTO);
	}

```



### How to DELETE Table by Importing  JAR


* For DELETE a Table we are using the service layer, In the service layer, there is an update method which is taking two parameter tableName and ManageTableDTO.



```
@Data
@NoArgsConstructor
@EqualsAndHashCode
@Builder
@AllArgsConstructor
public class ResponseDTO {

    private int statusCode;
    private String name;
    private String message;
}

```




* For Example:-

* For this API we are updating a table, so for that, we have to write an update method and pass ManageTableDTO.

```
	public ResponseEntity<ResponseDTO> delete(

			@PathVariable String tableName) {
		ResponseDTO solrSchemaResponseDTO = manageTableServicePort.delete(tableName);
		if (solrSchemaResponseDTO.getStatusCode() == 200)
			return ResponseEntity.ok().body(solrSchemaResponseDTO);
		else
			return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(solrSchemaResponseDTO);

	}

```




### How to GET Table by Importing  JAR

* For getting a Table we are using the service layer, In the service layer, there is an update method which is taking two parameter tableName and ManageTableDTO.


```
@Data
@NoArgsConstructor
@AllArgsConstructor
@EqualsAndHashCode
public class GetListItemsResponseDTO {
    private int statusCode;
    private String message;
    private List<String> items;
}

```

* For this API we are updating a table, so for that, we have to write an update method and pass ManageTableDTO.

```

    public ResponseEntity<GetListItemsResponseDTO> getTables() {
		

		GetListItemsResponseDTO solrGetCollectionsResponseDTO = manageTableServicePort.getTables();
		

		if (solrGetCollectionsResponseDTO.getStatusCode() == 200) {
			return ResponseEntity.status(HttpStatus.OK).body(solrGetCollectionsResponseDTO);
		} else {
			return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(solrGetCollectionsResponseDTO);
		}


```


### How to GET capacityplans by Importing  JAR 

* For getting a Table we are using the service layer, In the service layer, there is an update method which is taking two parameter tableName and ManageTableDTO.


```
@Data
@NoArgsConstructor
@EqualsAndHashCode
public class GetManageCapacityPlanDTO {

	 private List<CapacityPlanDTO> plans;
}

```
* For Example:-

* For this API we are updating a table, so for that, we have to write an update method and pass ManageTableDTO.

```


	@GetMapping("/capacity-plans")
	public ResponseEntity<GetManageCapacityPlanDTO> capacityPlans() {
		GetManageCapacityPlanDTO getCapacityPlanDTO = manageTableServicePort.capacityPlans();
          return ResponseEntity.status(HttpStatus.OK).body(getCapacityPlanDTO);
	}
```

### How to GET Schema by Importing  JAR 


```

@Data
@NoArgsConstructor
@AllArgsConstructor
@EqualsAndHashCode
public class TableSchemaResponseDTO {
	private int statusCode;
	private String message;
	private String tableName;
	private String schemaName;
	private List<SchemaFieldDTO> attributes;
	private String name;
	}

```


* For Example:-

* For this API we are updating a table, so for that, we have to write an update method and pass ManageTableDTO.


```
   public ResponseEntity<TableSchemaResponseDTO> getSchema(@PathVariable String tableName) {
		TableSchemaResponseDTO tableSchemaResponseDTO = manageTableServicePort.getTableSchemaIfPresent(tableName);
		if (tableSchemaResponseDTO.getStatusCode() == 200)
			return ResponseEntity.status(HttpStatus.OK).body(tableSchemaResponseDTO);
		else
			return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(tableSchemaResponseDTO);
	}


```
# DocumentUploads:-

![NRT](https://user-images.githubusercontent.com/87525355/149464476-8850ef9c-16a7-4348-8666-99bc9130633f.png)

### How to Upload NRT Documents By Importing  JAR 

* For this API we are DocumentUploads, so for that, we have to write the Get method and pass SolrSchemaDTO and call the verb layer.

* For Upload Documents we are using the verb layer. In the verb layer there is create method which is taking collection Name and NRT and payload return solrCollectionServicePort.

For Example:-


*  we are creating  Entity class SolrResponseDTO with three parameters statusCode, name , message for  Upload Documents .

![NRT False](https://user-images.githubusercontent.com/87525355/149464632-657fc2a0-edb5-4c55-9ce6-b7fc3a1a2747.png)

```
@Data
@NoArgsConstructor
@EqualsAndHashCode
@Builder
@AllArgsConstructor
public class ResponseDTO {

    private int statusCode;
    private String name;
    private String responseMessage;
}
```

* For this api we are upload documents, so for that we have write documents method and passing payload and isNRT calling  verb layer

```

    public ResponseEntity<ResponseDTO> documents(@PathVariable String tableName, @RequestBody String payload,@PathVariable int clientid){
     ResponseDTO solrResponseDTO= inputDocumentService.addDocuments(tableName, payload, clientid);
        if(solrResponseDTO.getStatusCode()==200){
            return ResponseEntity.status(HttpStatus.OK).body(solrResponseDTO);
        }else{
            return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(solrResponseDTO);
        }

    }

```
 
### How to Upload Documents By Importing  JAR 

```
@Data
@NoArgsConstructor
@EqualsAndHashCode
@Builder
@AllArgsConstructor
public class ResponseDTO {

    private int statusCode;
    private String name;
    private String responseMessage;
}

```


```

    public ResponseEntity<ResponseDTO> documents(@PathVariable String tableName, @RequestBody String payload,@PathVariable int clientid){
     ResponseDTO solrResponseDTO= inputDocumentService.addDocument(tableName, payload, clientid);
        if(solrResponseDTO.getStatusCode()==200){
            return ResponseEntity.status(HttpStatus.OK).body(solrResponseDTO);
        }else{
            return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(solrResponseDTO);
        }

    }

```
